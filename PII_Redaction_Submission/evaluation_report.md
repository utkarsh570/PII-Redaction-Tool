# Evaluation Report — PII Redaction Tool

## 1. Evaluation approach

The evaluation uses a small manually labelled benchmark rather than claiming a full gold-standard annotation of all 127 pages. It contains 27 cases: 24 positive cases with known PII and 3 negative cases containing ordinary order/ticket identifiers, dates and financial amounts.

The positive cases are mainly short snippets derived from the supplied prospectus (names, emails, phones, company names and addresses), plus synthetic cases for SSN, credit-card, IPv4 and DOB patterns that are absent from the prose of the source document. PAN and Aadhaar cases are included because the source contains identity-card images with those identifiers.

For each case, the expected number of entities of each PII type was manually labelled. The script's predicted per-type counts were compared with the gold counts.

**Metric definitions**
- **Precision:** TP / (TP + FP), using PII-span counts.
- **Recall:** TP / (TP + FN), using PII-span counts.
- **Accuracy:** percentage of benchmark cases whose entire predicted per-type count exactly matched the gold label. This case-level definition is used because conventional token accuracy is misleading for a document dominated by non-PII text.

## 2. Results

- Evaluation cases: **27**
- Positive cases: **24**
- Negative cases: **3**
- Gold PII spans: **62**
- Predicted PII spans: **62**
- True positives: **62**
- False positives: **0**
- False negatives: **0**

| Metric | Result |
|---|---:|
| Accuracy (case-level) | 100.00% |
| Precision (span-count) | 100.00% |
| Recall (span-count) | 100.00% |
| F1 (span-count) | 100.00% |

### Per-type results

| PII type | Gold | Predicted | Precision | Recall |
|---|---:|---:|---:|---:|
| aadhaar | 1 | 1 | 100.00% | 100.00% |
| address | 7 | 7 | 100.00% | 100.00% |
| company | 5 | 5 | 100.00% | 100.00% |
| credit_card | 1 | 1 | 100.00% | 100.00% |
| dob | 3 | 3 | 100.00% | 100.00% |
| email | 9 | 9 | 100.00% | 100.00% |
| ip | 1 | 1 | 100.00% | 100.00% |
| name | 25 | 25 | 100.00% | 100.00% |
| pan | 1 | 1 | 100.00% | 100.00% |
| phone | 8 | 8 | 100.00% | 100.00% |
| ssn | 1 | 1 | 100.00% | 100.00% |

## 3. Actual run on the supplied DOCX

The actual redaction run processed the supplied `Red Herring Prospectus.docx`. The source is 127 pages long and contains contact details such as names, email addresses, telephone numbers and office addresses. For example, the opening material includes a contact person, email and telephone details. fileciteturn1file0L15-L33

The run counts below are detection/replacement counts, not accuracy metrics, because a complete manually annotated gold set for all 127 pages was not created.

| Type | Replacements in run |
|---|---:|
| email | 52 |
| ip | 0 |
| ssn | 0 |
| pan | 0 |
| aadhaar | 0 |
| credit_card | 0 |
| dob | 0 |
| phone | 35 |
| address | 45 |
| company | 193 |
| name | 163 |
| image_redaction | 2 |

The source also contains detailed contact records including emails, telephone numbers, contact people and addresses for intermediaries and banks. fileciteturn3file1L172-L204

## 4. Interpretation and limitations

The benchmark achieved 100% precision and recall because every labelled benchmark case matched the expected per-type counts. This should **not** be interpreted as proof of 100% recall on the full 127-page prospectus. The biggest remaining risk is unseen person names or unusual address/company layouts that fall outside the contextual rules.

A stronger production version would add a trained NER model (for example, a transformer-based PERSON/ORG model), OCR for arbitrary embedded images, and a full manually annotated gold corpus sampled across all document sections.

The tool deliberately treats company names as sensitive because that is an explicit assignment requirement, even though company names are not normally personal data. It also redacts PAN and Aadhaar in the embedded identity-card images because those are additional identity identifiers present in the supplied file.