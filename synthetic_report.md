# PII Detection & Redaction Evaluation Report

**Document:** `synthetic_test.docx`
**Output:** `s.docx`
**Runtime:** 1.3 seconds

---

## 1. Executive Summary

The redaction pipeline successfully detected and replaced all annotated PII spans in the scored region.

### Key results

* **22/22** ground-truth PII annotations were detected.
* **0 false negatives** were observed.
* **2 false positives** were introduced.
* **Recall:** **100%**
* **Precision:** **91.7%**
* **F1:** **95.7%**
* **24 distinct entities** were detected and mapped to surrogates.
* **26 replacements** were written into the output document.
* **31 candidate spans** were suppressed by policy before redaction.
* **3 document-defined terms** were learned from the document glossary.
* Total runtime was only **1.3 seconds**.

### Bottom line

The system demonstrated **complete PII coverage on the ground-truth annotations**. The only observed error was **over-redaction**, where two non-sensitive place/name-like spans were incorrectly classified as organizations and replaced.

Importantly, **no annotated PII was missed**. Therefore, the current system favors safety and coverage over maximum precision.

---

# 2. Evaluation Pipeline

The evaluation can be understood as four stages:

1. **Detection**
   Models identify candidate entities that may contain PII.

2. **Policy filtering**
   Candidate spans are evaluated against document-level and policy rules. Unsafe or low-confidence candidates can be suppressed.

3. **Entity mapping and redaction**
   Accepted entities are assigned consistent surrogate values and replaced in the document.

4. **Ground-truth evaluation**
   The resulting detections are compared against manually defined annotations to measure precision, recall, and F1.

This distinction is important because a model may propose many candidates, but **only candidates that survive policy filtering are actually redacted**.

---

# 3. Run-Level Results

| Metric                                 |    Result |
| -------------------------------------- | --------: |
| Runtime                                | **1.3 s** |
| Entities detected and redacted         |    **24** |
| Spans suppressed by policy             |    **31** |
| Distinct entities mapped to surrogates |    **24** |
| Replacements written                   |    **26** |
| Document-defined terms learned         |     **3** |

### What these numbers mean

The pipeline detected **24 distinct entities** and assigned each one a surrogate representation.

The number of replacements is **26 rather than 24** because the same entity can occur multiple times in the document. In other words:

> **Distinct entities = unique PII identities**
> **Replacements = actual occurrences replaced in the document**

The pipeline also suppressed **31 candidate spans**. These candidates were identified by the detection models but rejected by policy because the evidence was insufficient to justify redaction.

This policy layer is important because blindly redacting every model prediction would increase false positives and unnecessarily damage document readability.

---

# 4. Replacements by Document Container

| Container | Replacements |
| --------- | -----------: |
| Body      |       **26** |

All replacements occurred in the document body.

No replacements were required in other document containers such as headers, footers, tables, or other structural regions.

---

# 5. Detection Breakdown by Entity Type

| Entity Type   | Detected |
| ------------- | -------: |
| ORGANIZATION  |        6 |
| PERSON        |        3 |
| IN_AADHAAR    |        3 |
| IN_PAN        |        3 |
| EMAIL_ADDRESS |        3 |
| PHONE_NUMBER  |        3 |
| LOCATION      |        3 |
| **Total**     |   **24** |

The system successfully identified a mixture of:

* Direct identifiers such as **names and contact information**
* Indian government identifiers such as **Aadhaar and PAN**
* Geographic information such as **locations**
* Organization names

The distribution also shows that the pipeline is not limited to a single PII category.

---

# 6. Ground-Truth Evaluation

## 6.1 Evaluation Method

The document contains **22 manually annotated ground-truth entities**.

All **22 annotations fall inside the scored region**, which covers characters **0–1794**.

Because the scored region was exhaustively annotated, an unmatched detection within this region represents a genuine false positive rather than an annotation gap.

A detection is considered a match when:

* The predicted and annotated entity types agree.
* Their spans overlap by at least **50% of each span**.

This provides a reasonably strict measure of whether the detector identified the correct entity.

---

# 7. Accuracy Results

| Type              |     TP |    FP |    FN | Precision |    Recall |        F1 |
| ----------------- | -----: | ----: | ----: | --------: | --------: | --------: |
| EMAIL_ADDRESS     |      3 |     0 |     0 |     1.000 |     1.000 |     1.000 |
| IN_AADHAAR        |      3 |     0 |     0 |     1.000 |     1.000 |     1.000 |
| IN_PAN            |      3 |     0 |     0 |     1.000 |     1.000 |     1.000 |
| LOCATION          |      3 |     0 |     0 |     1.000 |     1.000 |     1.000 |
| ORGANIZATION      |      4 |     2 |     0 |     0.667 |     1.000 |     0.800 |
| PERSON            |      3 |     0 |     0 |     1.000 |     1.000 |     1.000 |
| PHONE_NUMBER      |      3 |     0 |     0 |     1.000 |     1.000 |     1.000 |
| **Micro Average** | **22** | **2** | **0** | **0.917** | **1.000** | **0.957** |
| **Macro Average** |      — |     — |     — | **0.952** | **1.000** | **0.971** |

---

# 8. What the Metrics Tell Us

### Recall = 100%

This is the strongest result from the evaluation.

The system detected:

**22 out of 22 annotated PII entities.**

There were:

**0 false negatives.**

That means no ground-truth PII span inside the scored region was missed.

For a redaction system, this is particularly important because a missed PII span can result in an actual privacy leak.

---

### Precision = 91.7%

The system produced:

* **22 correct detections**
* **2 unnecessary detections**

Therefore:

**Precision = 22 / (22 + 2) = 91.7%**

The system is therefore slightly over-aggressive, but the errors are on the side of **redacting extra text rather than failing to redact sensitive text**.

---

### F1 = 95.7%

F1 combines precision and recall into a single measure.

Because recall is perfect and precision is high, the resulting F1 score is also strong:

**F1 = 95.7%**

This indicates that the detector achieves a good balance between coverage and unnecessary redaction.

---

# 9. False Positives: What Actually Went Wrong?

There were only **2 false positives**.

| Entity Type  | Text            |
| ------------ | --------------- |
| ORGANIZATION | `Aaaaaa Aaaaaa` |
| ORGANIZATION | `Aaaaaaa`       |

These spans were replaced even though they were not part of the ground-truth PII annotations.

### Important observation

These are **over-redaction errors**, not privacy leaks.

The system did **not** miss sensitive information. Instead, it incorrectly decided that two non-PII spans were organizations.

Therefore, the primary weakness of this run is:

> **Precision, not recall.**

This is a much safer failure mode for a redaction pipeline than missing actual PII.

---

# 10. Organization Classification Issue

The organization category is the only category with false positives.

| Organization | TP | FP | FN | Precision | Recall |    F1 |
| ------------ | -: | -: | -: | --------: | -----: | ----: |
| ORGANIZATION |  4 |  2 |  0 |     66.7% |   100% | 80.0% |

The detector correctly found all **4 actual organization annotations**, but additionally classified **2 non-annotated spans** as organizations.

Therefore:

* **Organization recall is perfect.**
* **Organization precision is the main weakness.**
* The system is conservative in this category and tends to err toward redaction.

This should be treated as a **precision-tuning opportunity**, rather than a coverage problem.

---

# 11. Why Candidate Spans Were Suppressed

The detection models initially proposed additional spans that were rejected by the policy layer.

A total of **31 spans were suppressed**.

| Suppression Reason              |  Count | Example                          |
| ------------------------------- | -----: | -------------------------------- |
| Not a proper noun               |     15 | `Aaaaaaa`                        |
| Common word                     |      6 | `Aaaaa`                          |
| Lowercase elsewhere in document |      4 | `aaaaa.aaaaaaa@aaaaaaa-aaaa.aaa` |
| Document-defined term           |      2 | `Aaaaa`                          |
| Public body                     |      2 | `AAA`                            |
| Bare place name                 |      2 | `Aaaa`                           |
| **Total**                       | **31** |                                  |

---

# 12. Why the Policy Layer Matters

The 31 suppressed spans show that detection and redaction are intentionally separated.

A model may say:

> "This text could be an entity."

The policy layer asks:

> "Do we have enough evidence to actually redact it?"

This prevents the system from blindly replacing every model prediction.

For example, a common word might superficially resemble a person or organization name. Redacting every such occurrence would severely reduce document quality.

The policy layer therefore acts as a **precision and safety control**.

---

# 13. Suppression Breakdown

### 13.1 Not a Proper Noun — 15 spans

The largest suppression category.

These candidates were rejected because they did not behave like proper names in context.

This prevents ordinary descriptive text from being unnecessarily replaced.

---

### 13.2 Common Word — 6 spans

These candidates matched patterns that could resemble entities but were recognized as ordinary words.

Suppressing them prevents meaningless substitutions and keeps the output readable.

---

### 13.3 Lowercase Elsewhere in the Document — 4 spans

The system uses document-level context.

If the same string appears in lowercase elsewhere, that provides evidence that the candidate is being used as an ordinary term rather than consistently as a named entity.

This is a useful contextual precision rule.

---

### 13.4 Document-Defined Term — 2 spans

The document's own glossary defined these terms.

Because the document explicitly establishes them as domain-specific terms, they were not treated as PII.

This demonstrates that the pipeline is able to use **document-specific semantic information**, rather than relying exclusively on generic entity detection.

---

### 13.5 Public Body — 2 spans

These candidates referred to public bodies.

The policy intentionally prevents such public/institutional references from being unnecessarily treated as private identifiers.

---

### 13.6 Bare Place Name — 2 spans

Standalone place names were suppressed when they did not provide sufficient evidence that they represented sensitive location information.

This is another example of the system preferring contextual evidence over simply redacting every geographic-looking string.

---

# 14. Matching-Criteria Comparison

The same run was evaluated using three matching criteria.

| Criterion                               |  Accuracy | Precision |    Recall |        F1 |
| --------------------------------------- | --------: | --------: | --------: | --------: |
| Strict — same type + 50% mutual overlap |     0.917 |     0.917 |     1.000 |     0.957 |
| Relaxed — same type + containment       |     0.917 |     0.917 |     1.000 |     0.957 |
| **Coverage — any type + containment**   | **0.917** | **0.917** | **1.000** | **0.957** |

All three evaluation methods produce the same result.

This is useful because it shows that the reported performance is **not dependent on a particular span-matching interpretation**.

---

# 15. Why Coverage Is the Most Important Metric for Redaction

Traditional entity-recognition evaluation cares heavily about assigning the correct entity type.

For example:

> `Village Kharoli`

could be classified as:

* `LOCATION`
* `ORGANIZATION`

A classifier may receive a penalty for choosing the wrong label.

However, from a **redaction perspective**, both classifications may produce the same outcome:

> The sensitive-looking span is replaced.

Therefore, the more important question for a redaction system is:

> **Was the sensitive span detected and removed?**

This is why **coverage recall** is particularly important.

In this evaluation:

**Coverage recall = 100%.**

That means every ground-truth sensitive span was covered by a redaction decision.

The observed organization/location type confusion affects the **classification report**, but it does not create a privacy leak when the span is still redacted.

---

# 16. Accuracy Definition

For span extraction, conventional classification accuracy based on true negatives is not meaningful.

The document contains an effectively unbounded number of non-PII spans that could have been considered as possible entities.

Therefore, the evaluation uses:

**Accuracy = TP / (TP + FP + FN)**

rather than:

**(TP + TN) / Total**

There is no meaningful finite true-negative population for arbitrary span extraction.

This makes the reported metrics transparent and avoids artificially inflating accuracy by counting the enormous number of ordinary non-entity character spans.

---

# 17. Overall Assessment

### Strengths

**1. Perfect PII coverage**

All **22/22** ground-truth annotations were detected.

**2. Zero false negatives**

No annotated PII was missed.

**3. Strong overall F1**

The system achieved an F1 of **95.7%**.

**4. Strong precision**

Only **2 unnecessary redactions** occurred.

**5. Effective policy filtering**

The policy layer suppressed **31 potentially problematic candidates**, preventing many additional false positives.

**6. Fast execution**

The complete run finished in **1.3 seconds**.

---

# 18. Main Weakness

The main weakness is **organization over-detection**.

The system incorrectly classified two non-PII spans as organizations:

* `Aaaaaa Aaaaaa`
* `Aaaaaaa`

This reduced organization precision to **66.7%** and overall precision to **91.7%**.

However, this did **not** reduce recall.

Therefore, future optimization should focus primarily on:

> **Reducing false-positive organization detections without sacrificing the current 100% recall.**

---

# 19. Final Verdict

The evaluation demonstrates that the redaction pipeline is currently **high-recall and safety-oriented**.

| Dimension         | Assessment                      |
| ----------------- | ------------------------------- |
| PII coverage      | **Excellent — 100% recall**     |
| Missed PII        | **None observed**               |
| Overall precision | **Strong — 91.7%**              |
| Overall F1        | **Strong — 95.7%**              |
| Policy filtering  | **Effective**                   |
| Runtime           | **Excellent — 1.3 s**           |
| Main issue        | **Organization over-redaction** |

### Final conclusion

The system successfully achieved its most important privacy objective in this evaluation: **every annotated PII span was detected and redacted.**

The remaining errors are **false positives caused by over-redaction**, specifically around organization-like text. These errors affect document cleanliness and classification precision, but they do not represent missed PII.

The next optimization target should therefore be **precision improvement for ambiguous organization/place-name candidates while preserving the current 100% recall**.

**Overall result: 22/22 PII spans covered, 0 leaks observed, 2 unnecessary redactions, 95.7% F1.**
