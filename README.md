PII Redaction for Word Documents

Author: Sasikumar Nandigam

A document-preserving PII redaction pipeline for Microsoft Word .docx files.
The system detects sensitive information, replaces it with consistent synthetic values, and writes the result back as a Word document while preserving the original document structure, including formatting, tables, images, headers, and page breaks.

Important: The public demo mentioned in the original project description is intentionally not treated as a permanent service. The complete workflow can be reproduced locally.

Project Overview

This project focuses on a practical problem: removing personally identifiable information from complex Word documents without destroying the document itself.

The pipeline combines:

Pattern-based detection for structured identifiers.

Checksum and structural validation to reduce false positives.

GLiNER-PII zero-shot NER for names and organizations.

Microsoft Presidio for orchestration and analysis support.

Document-aware policy rules to distinguish actual private information from ordinary terminology.

OCR/image processing for PII embedded inside identity-card images.

Consistent surrogate generation so repeated PII is replaced consistently.

The system deliberately prioritizes recall: missing a real identity is considered more serious than replacing a non-sensitive phrase.

Quick Start

python -m pii_redaction synthetic_test.docx out.docx \
    --report report.md \
    --ground-truth synthetic_ground_truth.json

The repository includes the synthetic test document and its ground-truth metadata.
The supplied real prospectus is not included because it contains genuine personal information.

Results

Document

Accuracy

Precision

Recall

F1

Supplied prospectus

0.688

0.720

0.939

0.815

Unseen synthetic prospectus

0.917

0.917

1.000

0.957

The evaluation is intentionally recall-oriented. A false negative can expose an identity, while a false positive primarily affects readability.

Highlights

PAN and Aadhaar information embedded inside images is redacted.

Hyperlink field codes are inspected and redacted, including information that exists only inside a link.

The system is evaluated on a synthetic document generated independently of the detection pipeline.

The unseen synthetic document achieves 1.000 recall and 0.957 F1.

Detection Pipeline

1. Structured Identifiers

Simple regular expressions are not sufficient for financial documents because many ordinary numbers can look like identifiers.

The system therefore follows:

candidate pattern → validation → accepted entity

Supported validation approaches include:

PII Type

Validation

Aadhaar

Verhoeff checksum

PAN

Structural format and holder-type character

GSTIN

Base-36 checksum and state-code validation

Credit card

Luhn checksum

IFSC

Structural validation

Passport

Structural validation

Voter ID

Structural validation

The Verhoeff validator rejects roughly 90% of random 12-digit candidates that would otherwise pass the loose Aadhaar pattern.

2. Names and Organizations

Names cannot reliably be detected using regular expressions alone.

The project therefore uses GLiNER-PII as a zero-shot named-entity recognition layer. This allows the detector to work with documents whose names and organizations were not hardcoded beforehand.

Two measured configuration choices are particularly important:

NER threshold: 0.30 instead of the default 0.50.

The label "name" performs better than "person name" for the evaluated document.

ALL-CAPS content is passed through a truecasing stage before NER because capitalization provides an important signal for entity recognition.

3. Document-Aware Policy

Detection is only half of the problem. The system also needs to decide whether a detected span is actually private.

The policy layer therefore uses information already present in the document.

Vocabulary protection

The document's Definitions and Abbreviations section is parsed at runtime. In the evaluated document, this produced approximately 599 vocabulary terms.

This prevents terms such as:

ASBA

QIB

Working Day

from being incorrectly treated as personal entities.

Public institutions

Public regulatory bodies are retained as categories rather than being treated as private identities, including:

SEBI

BSE

NSE

RoC

RBI

Context and casing

The policy considers:

capitalization,

surrounding words,

field captions,

section structure,

glossary membership,

whether a number resolves to a person, party, transaction, or filing.

This prevents ordinary prose and headings from being unnecessarily replaced.

Redaction Rules

Order, Ticket and Transaction Numbers

The system decides based on what an identifier represents.

What the identifier resolves to

Action

Examples

Person

Redact

Aadhaar, PAN, passport, voter ID, DIN

Redacted organization/party

Redact

CIN, intermediary registration, auditor registration

Transaction or filing

Keep

Order, ticket, invoice, folio, receipt, challan

A CIN is especially important because leaving it beside a fake company name could make the original organization directly searchable.

Addresses

A bare place name is not automatically considered a private address.

For example, a statement such as:

factories in Maharashtra

does not identify a particular person.

An address containing a building or postal number is treated as an address, and the complete address block is replaced with one coherent synthetic address.

Company Information

Company names are treated as PII under the project's scope.

Therefore, information that can directly re-identify a redacted company is also considered for replacement, including:

company domains,

logos,

CINs.

Image and OCR Protection

A major part of this project is handling information that text-only extraction would miss.

The evaluated document contains photographed identity documents including PAN and Aadhaar cards.

These images may contain:

names,

fathers' names,

dates of birth,

Aadhaar numbers,

PAN numbers,

postal addresses,

photographs,

signatures,

QR codes.

OCR of the original images exposes 16 distinct secrets, while OCR of the redacted images returns zero characters for those secrets.

Why QR codes are removed

A QR code can encode the same sensitive information printed on the card. Simply covering the visible text is therefore insufficient.

The project destroys the QR code, covers faces and signatures, and replaces company logos where necessary.

Cross-Run Entity Matching

Word documents frequently split visible text across multiple formatting runs.

For example:

Redwood | Family | Trust

may visually appear as one phrase while internally being stored across several runs.

The implementation therefore:

Concatenates paragraph text.

Performs matching on the combined representation.

Maps the match back to the original runs.

Changes only the affected text.

This preserves formatting outside the actual redacted span.

Evaluation

Ground truth is constructed independently from the detection results so that recall is not artificially forced to 1.0.

The evaluated region contains 148 annotations.

Error categories

Error type

Count

Bare place name intentionally kept

34

Unclassified

26

Address fragment

19

Type mismatch

19

Truncated span

1

Heading fragment

1

These errors represent over-redaction or classification differences rather than confirmed PII leakage.

Ablation Study

The contribution of the transformer layer was measured by comparing the full pipeline with a patterns-and-validators-only configuration.

Configuration

Coverage Precision

Coverage Recall

F1

Validators + patterns (--no-gliner)

0.652

0.872

0.746

+ GLiNER zero-shot NER

0.720

0.939

0.815

GLiNER provides a 6.7 percentage-point recall improvement in the evaluated document.

The checksum validators, glossary-derived vocabulary, and context rules handle much of the structured-document work, while GLiNER is particularly useful for names and organizations that cannot be captured reliably with patterns.

Generalization Test

make_test_document.py creates a new prospectus-style document containing different:

people,

organizations,

addresses,

valid-checksum identifiers.

Ground truth is recorded during generation.

On this unseen document:

Recall: 1.000

Precision: 0.917

F1: 0.957

Per-type performance is perfect for the evaluated email, phone, Aadhaar, PAN, person, and address categories.

Adding a New PII Type

Adding a new identifier follows three main steps.

1. Add the validator

Example for an Indian passport:

def is_valid_indian_passport(text: str) -> bool:
    return bool(re.match(r"^[A-PR-WY][0-9]{7}$", text.strip().upper()))

2. Register the detector

IdentifierSpec(
    entity="IN_PASSPORT",
    patterns=[("passport_8_char", r"\b[A-PR-WY]\d{7}\b", 0.20)],
    context=["passport", "travel document", "issued at"],
    validator=validators.is_valid_indian_passport,
)

3. Create a surrogate

"IN_PASSPORT": lambda r, o:
    f"{r.choice('ABCDEFGHJ')}{r.randint(1000000, 9999999)}",

The new entity should then be added to SUPPORTED_ENTITIES and, where appropriate, always_redact.

Repository Structure

pii_redaction/
├── detection/
│   ├── validators
│   ├── identifiers
│   ├── gliner_backend
│   ├── policy
│   └── registry
├── surrogates/
│   ├── cache
│   ├── generators
│   └── matcher
├── documents/
│   ├── docx_reader
│   ├── docx_writer
│   └── images
├── evaluation/
│   └── report
├── pipeline.py
└── cli.py

tests/
├── ...
└── approximately 100 tests

build_ground_truth.py
make_test_document.py
verify_redaction.py
app.py

Installation

python -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
python -m spacy download en_core_web_sm

For Tesseract OCR:

# macOS
brew install tesseract tesseract-lang

# Linux
# install the equivalent packages listed in packages.txt

Running the Project

Redact a document

python -m pii_redaction input.docx output.docx --report report.md

Run the test suite

pytest tests/ -q

Verify the output for leaks

python verify_redaction.py

Start the web interface

python app.py

The web UI runs on port 7860.

Disable GLiNER

python -m pii_redaction input.docx output.docx \
    --report report.md \
    --no-gliner

Save the mapping

python -m pii_redaction input.docx output.docx \
    --mapping out.json

Security note: the mapping is a re-identification key. It should remain private and must never be distributed together with the redacted document.

Docker

Build and run locally:

docker build -t pii-redactor .
docker run --rm -p 7860:7860 pii-redactor

The included serve.sh can also be used:

./serve.sh

A public tunnel can be configured when required:

./serve.sh --public my-demo

The application uses one worker with multiple threads because each worker loads its own copy of the approximately 500 MB zero-shot model.

Long-running redaction jobs are handled asynchronously:

POST /redact
      ↓
job id returned
      ↓
GET /status/<id>
      ↓
completed document

This avoids holding a browser or proxy connection open while a large document is processed.

Known Limitations

Current limitations include:

Precision on the supplied prospectus is 0.72.

Undefined domain vocabulary can be over-redacted.

Newspaper names can be incorrectly classified as entities.

ALL-CAPS text remains harder for NER even after truecasing.

PAN validation is structural because the final PAN character uses an internal check mechanism without a publicly documented algorithm.

ID-card images are redacted line-by-line rather than field-by-field.

The current document writer supports .docx; PDFs are not edited in place and returned as Word files.

A promising next improvement is a document-frequency vocabulary model that reduces dependence on glossary-based protection.

Security and Privacy Notes

This project is designed around a simple principle:

The redacted document should not provide an easy route back to the original identity.

For that reason:

real source documents should remain outside Git,

surrogate mappings must remain private,

ground-truth literal PII should not be committed,

QR codes should be destroyed,

company re-identification signals should be considered,

output documents should be independently checked for residual PII.

The repository intentionally separates reproducible evaluation metadata from the actual sensitive values.

Research References

The implementation and evaluation draw on:

GLiNER-PII

GLiNER2

Microsoft Presidio

Verhoeff checksum for Aadhaar

Aadhaar false-positive reduction

Robust NER with Truecasing Pretraining

Hybrid methods for multilingual PII detection

Before and After Example

The synthetic evaluation document can safely demonstrate replacement behavior.

Before:
Mrinalini Fernandes holds an Aadhaar number 5283 7698 9084
and PAN LISPE2120L.
Contact: mrinalini.fernandes@example-corp.com
Telephone: +91 84084 21826.

After:
Ruth Doe holds an Aadhaar number 2855 1836 4405
and PAN KYSPH1973O.
Contact: manish.kaul@example.com
Telephone: +91 91906 26465.

The replacement values preserve the expected formats, including a valid Verhoeff checksum for the Aadhaar surrogate and a structurally valid PAN surrogate.

Author

Sasikumar Nandigam

This README has been reorganized and reworded for the project while retaining the technical architecture, evaluation methodology, commands, results, and limitations described in the supplied source.