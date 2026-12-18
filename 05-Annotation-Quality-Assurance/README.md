# Annotation Quality Assurance

Independent guided AI training portfolio project using 100 synthetic customer reviews.

## Results
- 300 original labels audited; 67 errors identified.
- Original label accuracy: 77.67%; 50 records passed.
- First-submission assessment: 475/500 (95%); label agreement: 294/300 (98%).
- Batch 001 required guided remediation; corrected agreement is not independent.

## Method
Audit sentiment, topic and intent; preserve correct labels, correct errors, assign severity and justify decisions. Google Sheets formulas calculate error counts and completion.

## Files
- `01-Raw-Data/`: original CSV
- `02-Evaluation/`: audited CSV and workbook
- `03-Guidelines/`: evaluation rules
- `05-Final-Report/`: methodology and results
- `06-Screenshots/`: screenshots to be added

## Limitations
Synthetic dataset, project-specific rubric, no external gold standard. This is a guided portfolio project, not client work.
