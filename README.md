🏥 Hospital Bill Structured Data Extraction
LayoutLMv3-based QA Approach
📌 Overview

This project presents a structured data extraction system for heterogeneous hospital billing documents, including:

IPD Bills

Final Bills

Detailed Hospital Bills

Interim Bills

Summary Bills

Pharmacy Bills

Diagnostic Bills

OPD Bills

Discharge Bills

The objective is to digitize unstructured hospital billing documents and extract structured fields in a layout-aware manner.

🎯 Problem Challenges

During development, several real-world challenges were encountered:

No pre-annotated ground truth provided

Dataset access delay due to NDA approval

Multiple hospital templates with varying layouts

Sparse entity supervision

Severe class imbalance in token classification setup

OCR inconsistencies across documents

To address these, the extraction pipeline was reformulated.

🧠 Approach
Initial Attempt

Token-level BIO classification using LayoutLMv3.

Issue:
Due to limited annotated data and heavy class imbalance (majority "O" tokens), the model collapsed to predicting only background labels.

Final Solution (Adopted)

Reformulated the task as Document Question Answering (QA):

Instead of predicting token labels, the model is trained to answer structured questions such as:

"What is the hospital name?"

"What is the bill date?"

"What is the discharge date?"

"What is the MRN number?"

Each field is treated as a span prediction problem.

This significantly improved learning stability and supervision density.

🏗 Model Architecture

Backbone: LayoutLMv3

Task: Question Answering (Span Prediction)

OCR Engine: pytesseract

Framework: PyTorch + HuggingFace Transformers

📊 Dataset

~29 hospital documents

76 supervised QA training samples

Multi-template hospital formats

Non-PII sanitized documents

📈 Training Details

Epochs: 3

Batch size: Small (limited by GPU constraints)

Optimization: AdamW

Loss: QA span start + end loss

Loss progression:

Epoch 1 Avg Loss: 5.14
Epoch 2 Avg Loss: 3.42
Epoch 3 Avg Loss: 2.78

Demonstrates stable convergence.

📊 Evaluation Metrics

Evaluation performed on annotated QA samples.

Metric	Score
Exact Match (EM)	21%
Average F1 Score	33%

Note: Performance is expected to improve with additional annotated documents and longer training.

🧾 Extracted Schema

The system extracts:

hospital_name

bill_number

bill_date

admit_date

discharge_date

mrn

total_amount

Output format:

{
  "hospital_name": "...",
  "bill_number": "...",
  "bill_date": "...",
  "admit_date": "...",
  "discharge_date": "...",
  "mrn": "...",
  "total_amount": "..."
}
🚀 Demo Usage

Load trained model

Run OCR on input image

Ask structured QA prompts
🔬 Key Insights

Token classification fails under extreme class imbalance with limited supervision.

Span-based QA formulation stabilizes learning in low-data document AI tasks.

Layout-aware transformers significantly outperform regex-based extraction.

Clean OCR-token alignment is critical.

🛠 Future Improvements

Increase annotated dataset size

Add domain-specific pretraining

Improve OCR quality with PaddleOCR

Add post-processing normalization

Implement confidence scoring per field

Evaluate on unseen held-out test set
Extract predicted span

Return structured JSON
