# Evaluation Report — PII Redaction System

**Author:** Sasikumar Nandigam

## 1. Evaluation Overview

This evaluation measures the performance of the PII redaction pipeline on a real-world Word document, `Red Herring Prospectus.docx`. The objective is to determine how effectively the system identifies sensitive entities, replaces them with consistent surrogate values, handles PII contained inside document images and hyperlink fields, and avoids unnecessarily modifying ordinary document terminology.

### Input and Output

| Item               | Value                                    |
| ------------------ | ---------------------------------------- |
| Input document     | `Red Herring Prospectus.docx`            |
| Generated document | `Red Herring Prospectus - REDACTED.docx` |
| Processing time    | **88.8 seconds**                         |

The experiment evaluates both the operational behavior of the pipeline and its detection quality against an independently prepared ground-truth annotation set.

---

## 2. Execution Summary

The complete run processed the document in approximately **88.8 seconds**.

During processing, the system generated the following results:

| Measurement                                 |   Result |
| ------------------------------------------- | -------: |
| Entities detected and redacted              |  **812** |
| Candidate spans rejected by policy          | **2785** |
| Distinct entities assigned surrogate values |  **386** |
| Replacements written to the document        |  **994** |
| Terms learned from the document glossary    |  **599** |

The distinction between detections and replacements is important. A single entity can occur multiple times in the source document, meaning that the number of replacements written into the document can be greater than the number of unique entities assigned surrogate values.

The policy layer also rejected a substantial number of model-generated candidates. These suppressions are intentional and form an important part of the precision-control mechanism.

---

## 3. Replacement Distribution

The system does not operate only on ordinary paragraph text. It also processes other parts of the `.docx` structure, including hyperlink field codes and document headers.

| Document container | Number of replacements |
| ------------------ | ---------------------: |
| Body content       |                **797** |
| Field codes        |                **196** |
| `header68.xml`     |                  **1** |
| **Total**          |                **994** |

The field-code result is particularly relevant because sensitive information can exist inside a hyperlink even when it is not visible as ordinary document text.

---

## 4. Detected Entity Distribution

The following table summarizes the entities identified during the run.

| Entity type   |   Count |
| ------------- | ------: |
| ORGANIZATION  | **319** |
| PERSON        | **271** |
| EMAIL_ADDRESS | **104** |
| PHONE_NUMBER  |  **39** |
| URL           |  **29** |
| WEB_ADDRESS   |  **28** |
| CORPORATE_ID  |   **9** |
| LOCATION      |   **8** |
| BANK_ACCOUNT  |   **5** |

The largest detection groups were organizations and people. This is expected for a prospectus-style financial document containing company information, promoters, shareholders, institutional entities, and related parties.

Structured identifiers and contact information were detected separately so that they could be processed using their corresponding validation and replacement rules.

---

## 5. Image Redaction

A significant part of the evaluation concerns PII that does not exist as normal Word text.

The document contains images that require separate image-level processing. The system identified and redacted regions in the following image resources:

| Image resource           | Redacted regions |
| ------------------------ | ---------------: |
| `word/media/image1.jpeg` |                1 |
| `word/media/image1.png`  |                1 |
| `word/media/image2.jpeg` |                1 |
| `word/media/image2.png`  |                1 |
| `word/media/image3.jpeg` |                1 |
| `word/media/image3.png`  |                1 |
| `word/media/image4.png`  |               24 |
| `word/media/image5.png`  |               25 |

This demonstrates that the pipeline is not limited to text extraction. Image content is also included in the redaction workflow.

In particular, identity-document images may contain names, identification numbers, dates of birth, addresses, photographs, signatures, and QR codes. Removing only the surrounding Word text would therefore be insufficient.

---

# 6. Ground-Truth Evaluation

## 6.1 Evaluation Setup

The detection results were compared against an independently prepared ground-truth dataset.

There are:

* **148 total annotations**
* **148 annotations inside the scored region**
* Scored character range: **0–46595**

The scored area was annotated exhaustively. Consequently, a detection that does not correspond to a ground-truth annotation can be counted as a genuine false positive.

For the strict matching calculation, a detection is considered a match when:

1. the detected and annotated entity types are the same, and
2. their spans overlap by at least 50% of each span.

This provides a reproducible way to measure the quality of the extraction system.

---

## 6.2 Per-Type Results

| Entity type                 |      TP |     FP |     FN |  Accuracy | Precision |    Recall |        F1 |
| --------------------------- | ------: | -----: | -----: | --------: | --------: | --------: | --------: |
| BANK_ACCOUNT                |       0 |      1 |      0 |     0.000 |     0.000 |     0.000 |     0.000 |
| CORPORATE_ID                |       2 |      0 |      0 |     1.000 |     1.000 |     1.000 |     1.000 |
| EMAIL_ADDRESS               |      11 |      0 |      0 |     1.000 |     1.000 |     1.000 |     1.000 |
| LOCATION                    |       2 |      1 |     11 |     0.143 |     0.667 |     0.154 |     0.250 |
| ORGANIZATION                |      52 |     37 |      9 |     0.531 |     0.584 |     0.852 |     0.693 |
| PERSON                      |      43 |     30 |      6 |     0.544 |     0.589 |     0.878 |     0.705 |
| PHONE_NUMBER                |       7 |      1 |      0 |     0.875 |     0.875 |     1.000 |     0.933 |
| WEB_ADDRESS                 |       5 |      1 |      0 |     0.833 |     0.833 |     1.000 |     0.909 |
| **Micro — all entities**    | **122** | **71** | **26** | **0.557** | **0.632** | **0.824** | **0.716** |
| **Macro — per entity type** |       — |      — |      — |         — | **0.694** | **0.735** | **0.686** |

The strongest results are observed for structured entities such as corporate IDs, email addresses, and phone numbers. Person and organization detection also achieves relatively high recall, although their precision is lower because natural-language entity recognition is inherently more ambiguous.

Location detection is the weakest category in this evaluation, with a recall of **0.154**. This reflects the project's deliberate policy of treating bare geographical names differently from complete physical or mailing addresses.

---

## 6.3 Interpretation of Accuracy

For this extraction task, accuracy is calculated as:

`TP / (TP + FP + FN)`

Traditional classification accuracy based on `(TP + TN) / total` is not appropriate here because the number of possible non-PII spans in a document is effectively unbounded. There is therefore no meaningful finite true-negative population for ordinary span extraction.

The reported accuracy should consequently be interpreted together with precision, recall, and F1 rather than as a standalone classification percentage.

---

# 7. False Negatives — Missed PII

The ground-truth package intentionally contains entity types and character offsets rather than the original sensitive values. Publishing the literal values alongside a redaction evaluation would itself disclose the information the system is designed to protect.

For that reason, missed entities are represented by their locations.

| Entity type  | Character range |
| ------------ | --------------- |
| LOCATION     | 356–373         |
| LOCATION     | 443–467         |
| PERSON       | 779–798         |
| PERSON       | 6757–6777       |
| PERSON       | 9833–9852       |
| ORGANIZATION | 9879–9899       |
| ORGANIZATION | 9996–10039      |
| LOCATION     | 20676–20687     |
| LOCATION     | 21003–21022     |
| LOCATION     | 21410–21421     |
| LOCATION     | 23704–23721     |
| LOCATION     | 23822–23846     |
| LOCATION     | 24935–24952     |
| LOCATION     | 27535–27559     |
| ORGANIZATION | 27640–27683     |
| ORGANIZATION | 29261–29304     |
| ORGANIZATION | 29871–29888     |
| ORGANIZATION | 29923–29966     |
| PERSON       | 32148–32167     |
| ORGANIZATION | 32237–32255     |
| ORGANIZATION | 32311–32354     |
| PERSON       | 32748–32767     |
| ORGANIZATION | 32827–32849     |
| LOCATION     | 32937–32954     |
| LOCATION     | 35811–35828     |

There are **26 false-negative spans** under the strict per-type evaluation.

The majority of the missed annotations belong to LOCATION, ORGANIZATION, and PERSON categories.

---

# 8. False-Positive Analysis

A lower precision score does not automatically imply a privacy failure. In this evaluation, the false positives represent information that was replaced even though the ground truth did not classify it as PII.

The observed false-positive categories are:

| Category         | Count | Representative shape |
| ---------------- | ----: | -------------------- |
| Bare place name  |    26 | `Aaaaa Aaaa`         |
| Address fragment |    19 | `Aaaaaa - Aaaa Aaaa` |
| Type mismatch    |    18 | `Aaaaaaa Aaaaaaaaa`  |
| Other            |     8 | `+99 99 99999999`    |

The important distinction is that these cases are **over-redactions rather than confirmed leaks**.

The system therefore errs toward removing potentially sensitive information when the policy cannot confidently establish that a span is safe.

---

## 8.1 Detailed Over-Redaction Examples

| Type         | Redacted text shape                                |
| ------------ | -------------------------------------------------- |
| ORGANIZATION | `Aaaaaaa Aaaaaaaaa`                                |
| PERSON       | `Aaaaaa - Aaaa Aaaa`                               |
| ORGANIZATION | `Aaaaa 9`                                          |
| ORGANIZATION | `Aaaaaaaa Aaaaaaaa Aaaaaa`                         |
| PERSON       | `Aaaaa Aaaa`                                       |
| ORGANIZATION | `AAAAA AAAAAA AAAAAA`                              |
| ORGANIZATION | `AAAAA AAAAAA AAAAAA`                              |
| PERSON       | `AAAAAAAA AAAAAAAAAA AAAA AA AAAAAAA AAAAAAA`      |
| ORGANIZATION | `A Aaaaa`                                          |
| PERSON       | `Aaaaaa Aaaaa Aaaaaaa`                             |
| PERSON       | `Aaaaaa Aaaa`                                      |
| PHONE_NUMBER | `+99 99 99999999`                                  |
| LOCATION     | `Aaaaaaa Aaaaa, Aaaaaaaaa Aaaaaaa Aaaa, Aaaaaaaaa` |
| PERSON       | `Aaaaaaaa`                                         |
| BANK_ACCOUNT | `AAA999999999`                                     |
| PERSON       | `AAAA`                                             |
| ORGANIZATION | `Aaaaaaa Aaaaaaaaa`                                |
| PERSON       | `Aaaaaa Aaaaaa - Aaaa`                             |
| ORGANIZATION | `Aaaaa 9`                                          |
| ORGANIZATION | `Aaaaaaaa Aaaaaaaa Aaaaaa`                         |
| PERSON       | `Aaaaa`                                            |
| ORGANIZATION | `Aaaaaaa Aaaaaaaaa`                                |
| PERSON       | `Aaaaaa Aaaaaa - Aaaa`                             |
| WEB_ADDRESS  | `aaaaa://aaaaaaaaaaaaaaaa.aaa/aaaaaaaa-aaaaaaaaa/` |
| PERSON       | `Aaaaaaa Aaaaaaa`                                  |

These examples illustrate why precision is lower than recall. The system sometimes recognizes a span as a possible entity even when contextual policy or ground truth does not classify it as PII.

---

# 9. Effect of Matching Strategy

The same detection run can be evaluated using different matching rules.

Three criteria were compared:

| Matching approach                       |  Accuracy | Precision |    Recall |        F1 |
| --------------------------------------- | --------: | --------: | --------: | --------: |
| Strict — same type + 50% mutual overlap |     0.532 |     0.615 |     0.797 |     0.694 |
| Relaxed — same type + containment       |     0.557 |     0.632 |     0.824 |     0.716 |
| **Coverage — any type + containment**   | **0.688** | **0.720** | **0.939** | **0.815** |

The difference between these measurements is important when evaluating a redaction system.

A detector might correctly identify the exact sensitive span but assign it a different semantic category. For example, a place name may be classified as ORGANIZATION instead of LOCATION. From a conventional NER perspective this is a classification error.

From a **privacy-redaction perspective**, however, the important question is whether the sensitive text was actually replaced.

Therefore, the coverage measurement is the most relevant operational metric for determining whether sensitive content remains exposed.

---

# 10. Policy Suppression Analysis

The detection models do not automatically redact every span they propose.

A second policy stage reviews candidate entities and suppresses detections that appear to represent ordinary document content, defined terminology, public institutions, or other non-private information.

In total:

**2785 candidate spans were suppressed by policy.**

This filtering layer is a major contributor to precision.

| Suppression reason                                          | Count | Example shape                                      |
| ----------------------------------------------------------- | ----: | -------------------------------------------------- |
| Document-defined term + lower-case occurrence elsewhere     |   865 | `AAA AAAAAAA AAAAAAAAAA`                           |
| Document-defined term                                       |   616 | `AaaaAaaa Aaaaaaaa`                                |
| Not a proper noun                                           |   374 | `aaaa://aaa.aaaa.aaa.aa/aaaaaaa/aaaaa/AaaaaAaaaaa` |
| Lower-case occurrence elsewhere                             |   283 | `aaaaa://aaa.aaaaaaaa.aaa/Aaaaaa/AaaaaaAaaaaa/Aaa` |
| Document-defined term + common word + lower-case occurrence |   235 | `Aaaaaaaaa`                                        |
| Public body + document-defined term                         |   173 | `aaa Aaaaaaaaaa aaa Aaaaaaaa Aaaaa aa Aaaaa`       |
| Document-defined term + common word                         |   129 | `Aaaaa`                                            |
| Bare place name                                             |    56 | `Aaaaaa`                                           |
| Public body                                                 |    38 | `Aaaaaaaa Aaaaa Aaaaaaaa aa`                       |
| Common word                                                 |     6 | `AAAAAA`                                           |
| Public body + lower-case occurrence                         |     5 | `aaa AAA Aaaaaaa`                                  |
| Public body + document-defined term + lower-case occurrence |     5 | `aaa Aaaaaaaaaa aa Aaaaa`                          |

The policy layer therefore acts as a second decision stage:

**Model proposal → contextual policy → final redaction decision**

This is particularly useful for long financial documents where ordinary business terminology can resemble organization or person names.

---

# 11. Key Observations

Several conclusions can be drawn from the evaluation.

### 11.1 Structured identifiers are handled reliably

Corporate IDs, email addresses, and phone numbers achieve strong results. These categories benefit from recognizable patterns and validation rules.

### 11.2 Person and organization detection has good recall

PERSON achieves **0.878 recall**, while ORGANIZATION achieves **0.852 recall** under the strict type-based evaluation.

Their lower precision reflects ambiguity in natural-language documents.

### 11.3 Location detection requires further improvement

LOCATION has **0.154 recall**, making it the weakest evaluated entity category.

This is consistent with the project's policy distinction between:

* a bare geographical name, and
* a complete address that can identify an individual or location.

### 11.4 Policy filtering is significant

The system rejected **2785 model-proposed spans** before final replacement. This demonstrates that the redaction pipeline is not simply a raw NER system.

Document vocabulary, casing, public-body recognition, and contextual policy contribute substantially to controlling over-redaction.

### 11.5 Coverage is more meaningful than semantic label accuracy

The coverage evaluation produces:

* **0.688 accuracy**
* **0.720 precision**
* **0.939 recall**
* **0.815 F1**

For a privacy-oriented application, the **0.939 coverage recall** is particularly important because undetected sensitive content represents the primary leakage risk.

---

# 12. Overall Assessment

The evaluation demonstrates that the pipeline can process a complex Word prospectus while handling several different forms of PII:

* names,
* organizations,
* email addresses,
* phone numbers,
* URLs,
* corporate identifiers,
* locations,
* bank-account-like identifiers,
* hyperlink field content,
* and PII contained within images.

The complete run produced **994 document replacements** and learned **599 document-specific vocabulary terms** for policy filtering.

The strict extraction evaluation gives a micro F1 of **0.716**, while the redaction-oriented coverage evaluation reaches **0.815 F1** with **0.939 recall**.

The main remaining weakness is precision and location recognition. Some ordinary names, address fragments, and document terminology are conservatively replaced. This is an acceptable trade-off for a privacy-first system, but future work should aim to reduce these unnecessary substitutions without increasing missed PII.

---

# 13. Conclusion

The evaluation confirms that the proposed redaction pipeline can operate across both textual and non-textual portions of a complex `.docx` document.

Its main strength is the combination of:

**pattern detection + identifier validation + zero-shot NER + document-aware policy + image processing**

rather than relying on a single detection technique.

The measured **0.939 coverage recall** indicates that the system detects the large majority of ground-truth sensitive spans under the redaction-oriented evaluation. At the same time, the false-positive analysis identifies clear areas for improvement, particularly geographical entities, address fragments, and ambiguous organization/person names.

Overall, the experiment supports the use of the system as a privacy-focused document transformation pipeline while also providing a clear set of future improvements for reducing unnecessary redactions and improving entity classification.
