# Customer Review Data Annotation

## Project 01 | AI Training and Data Annotation Portfolio

## Project Overview

This project demonstrates practical competency in human data annotation, text classification, AI training workflows and data quality assurance.

The project involved manually annotating 100 synthetic customer reviews across three classification dimensions: sentiment, topic and customer intent.

Google Sheets was used for production annotation, while Label Studio was used for professional annotation interface configuration, annotation management and structured dataset exporting.

The project incorporated guided competency assessments, batch-based annotation, error correction, consistency audits and technical documentation.

## Project Objectives

- Produce a structured, labelled customer review dataset.
- Apply standardised annotation guidelines.
- Classify sentiment, topic and customer intent.
- Resolve ambiguous classification cases.
- Perform annotation quality assurance.
- Measure annotation consistency.
- Configure and operate Label Studio.
- Validate CSV and JSON annotation exports.
- Document annotation methodology and results.

## Tools and Technologies

- Google Sheets
- Label Studio
- Google Docs
- Google Drive
- XML
- CSV
- JSON
- GitHub

## Dataset Overview

| Attribute | Description |
|---|---|
| Dataset size | 100 unique reviews |
| Data source | Synthetic customer reviews |
| Language | English |
| Annotation method | Manual human annotation |
| Classification dimensions | 3 |
| Available label categories | 19 |
| Production classifications | 300 |
| Production batches | 5 |
| Label Studio practical subset | 20 reviews |
| Consistency audits | 2 |

## Annotation Schema

### Sentiment

- Positive
- Negative
- Neutral
- Mixed

### Topic

- Product Quality
- Delivery
- Pricing
- Refund
- Customer Service
- Payment
- Packaging
- Other

### Intent

- Praise
- Complaint
- Inquiry
- Refund Request
- Support Request
- Feedback
- Other

Each review receives exactly one label from each classification dimension.

## Annotation Example

| Field | Value |
|---|---|
| Review ID | R011 |
| Review | The checkout keeps rejecting my card. Can someone help? |
| Sentiment | Negative |
| Topic | Payment |
| Intent | Support Request |

The customer reports a payment problem and explicitly requests assistance. The request for assistance takes priority over the complaint.

## Project Workflow

1. Annotation fundamentals and competency assessments.
2. Annotation guideline development and application.
3. Raw dataset preparation.
4. Google Sheets production annotation.
5. Batch-based quality review.
6. Error identification and correction.
7. Final dataset preparation.
8. Annotation consistency audits.
9. Label Studio configuration.
10. Practical annotation and annotation editing.
11. CSV and JSON export validation.
12. Technical documentation.

## Production Annotation Results

| Batch | Selected Pre-Correction Agreement | Corrected Reference Agreement |
|---|---:|---:|
| Batch 001 | 86.67% | 100% |
| Batch 002 | 90.00% | 100% |
| Batch 003 | 93.33% | 100% |
| Batch 004 | 88.33% | 100% |
| Batch 005 | 90.00% | 100% |
| Overall | 89.67% | 100% |

The selected intermediate submissions achieved 269 matching classification decisions out of 300.

Following guided correction, the final dataset contained 300 approved classification decisions.

The combined pre-correction score includes a revised Batch 001 submission and is not strictly first-attempt accuracy.

## Consistency Audit Results

| Audit | Matching Decisions | Strict Agreement |
|---|---:|---:|
| Audit 001 | 53/60 | 88.33% |
| Audit 002 | 57/60 | 95.00% |

The second consistency audit achieved the preferred project target of 95%.

These are recorded internal training assessment results.

## Label Studio Practical Results

| Metric | Result |
|---|---:|
| Reviews annotated | 20 |
| Classification decisions | 60 |
| Reference agreement | 100% |
| Annotation notes improved | 5 |
| Final competency assessment | 20/20 |
| Competency assessment score | 100% |

A custom XML annotation interface was configured with three compulsory single-choice classification controls and an optional annotation notes field.

Practical activities included importing raw datasets, submitting annotations, updating existing annotations and exporting structured CSV and JSON results.

## Total Practical Annotation Activity

| Activity | Classification Decisions |
|---|---:|
| Google Sheets production annotation | 300 |
| Consistency Audit 001 | 60 |
| Consistency Audit 002 | 60 |
| Label Studio practical annotation | 60 |
| Total | 480 |

The total includes repeated annotation of selected reviews for quality assurance and practical training.

## Quality Assurance Methodology

Quality assurance activities included:

- Annotation completeness checks.
- Classification label validity checks.
- Review identifier preservation.
- Original text preservation.
- Error identification and correction.
- Ambiguity documentation.
- Reference agreement measurement.
- Annotation consistency assessment.
- Annotation note improvement.
- CSV and JSON comparison.
- Duplicate annotation detection.

## Repository Structure

The following is the planned repository structure.
Documentation and supporting files will be added
as portfolio packaging is completed.

    customer-review-data-annotation/
    ├── README.md
    ├── data/
    │   ├── raw/
    │   └── annotated/
    ├── documentation/
    ├── quality-assurance/
    ├── label-studio/
    └── screenshots/

## Project Documentation

Planned supporting documents:

- Professional Annotation Guidelines
- Quality Assurance Report
- Final Project Report
- Label Studio XML configuration
- Practical annotation screenshots
- Original and corrected annotation exports

## Skills Demonstrated

- Text data annotation
- Sentiment classification
- Topic classification
- Intent classification
- Annotation guideline interpretation
- Annotation quality assurance
- Human-in-the-loop data preparation
- Ambiguity resolution
- Annotation consistency assessment
- Error analysis and correction
- Dataset validation
- Label Studio
- Google Sheets
- XML configuration
- CSV and JSON data handling
- Technical documentation

## Project Limitations

This project uses a small synthetic dataset and was conducted within a guided educational environment.

The annotation process primarily involved a single annotator.

Final corrected reference agreement does not represent independently measured first-pass accuracy.

The consistency audits measure intra-annotator consistency and reference agreement rather than independent inter-annotator reliability.

No downstream machine learning model was trained or evaluated.

The competency assessments are internal training assessments and do not constitute official external certification.

## Author

Obikwelu Anthony Chukwuemeka

AI Training | Data Annotation | Data Quality Assurance

## Acknowledgements

ChatGPT was used for guided learning, synthetic dataset preparation, annotation review, competency assessments and documentation assistance.

Manual annotation, Label Studio practical exercises and implementation of corrections were performed by the project author.