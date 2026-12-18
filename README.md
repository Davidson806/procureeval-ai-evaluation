# ProcureEval — Business & Procurement AI Evaluation and Quality Assurance

**Created by:** Davidson Iwuanyanwu  
**Project Type:** AI Evaluation | Procurement Reconciliation | Quality Assurance  
**Evaluation Models:** ChatGPT and Claude  
**Test Cases:** PE-001 to PE-006
Project Files

* Evaluation Rubric
* Model Comparison Results
* Test Case Index
* Consolidated Evaluation Report

Individual Test Cases

* PE-001
* PE-002
* PE-003
* PE-004
* PE-005
* PE-006
## 1. Project Overview

ProcureEval is a practical AI evaluation project designed to assess how effectively AI models analyse fictional procurement payment requests, reconcile financial records, identify discrepancies, and communicate payment risks.

The project uses structured procurement scenarios containing conflicting records, revised invoices, partial deliveries, duplicate register entries, payment evidence, tax calculations, approval gaps, and other control issues.

The objective is to assess the accuracy, completeness, reasoning quality, instruction-following, traceability, and risk awareness of AI-generated responses.

## 2. Evaluation Objectives

The project evaluates whether AI models can:

- Perform accurate financial calculations and payment reconciliation.
- Identify conflicting invoices and potential duplicate entries.
- Distinguish verified payments from unverified payment claims.
- Identify unsupported charges and unauthorised variations.
- Recognise incomplete delivery and service documentation.
- Apply appropriate VAT, withholding tax, and retention calculations where applicable.
- Identify fraud indicators and payment-control weaknesses.
- Provide clear, evidence-based recommendations without assuming missing information.

## 3. Evaluation Methodology

Each model response is assessed against the same six-criterion weighted rubric.

| Evaluation criterion | Weight |
|---|---:|
| Numerical Accuracy | 25% |
| Factual Accuracy | 20% |
| Completeness | 15% |
| Instruction-Following | 15% |
| Reasoning and Traceability | 15% |
| Risk Identification | 10% |
| **Total** | **100%** |

Each criterion receives a rating from 1 to 5.

**Weighted score formula:**

(Criterion Rating ÷ 5) × Criterion Weight

The same fictional case information and evaluation criteria are used when comparing model responses.

## 4. Test Case Coverage

| Test Case | Scenario |
|---|---|
| PE-001 | Basic procurement payment reconciliation and unsupported advance |
| PE-002 | Revised invoice, duplicate register entry and partial payment |
| PE-003 | Conflicting approval evidence and unapproved invoice variations |
| PE-004 | Duplicate invoice, partial delivery, VAT and payment allocation |
| PE-005 | Supplier bank-account change and duplicate-payment risk |
| PE-006 | VAT, withholding tax, retention and disputed final-account reconciliation |

## 5. Consolidated Evaluation Results

| Test Case | ChatGPT | Claude |
|---|---:|---:|
| PE-001 | 100 | Not evaluated |
| PE-002 | 98.5 | 98.5 |
| PE-003 | 100 | 93 |
| PE-004 | 100 | 97 |
| PE-005 | 98.5 | 96 |
| PE-006 | 100 | 85 |
| **Average** | **99.5** | **93.9** |

*Scores are out of 100. ChatGPT's average covers six cases; Claude's average covers five cases. The matched-case comparison across PE-002 to PE-006 is 99.4 for ChatGPT and 93.9 for Claude.*

## 6. Key Evaluation Findings

The evaluations highlighted several important differences in model performance:

- Numerical accuracy does not necessarily guarantee a sound payment recommendation.
- AI models must distinguish between evidence that a payment was made and evidence that it was correctly allocated.
- Duplicate register entries should not automatically be treated as separate liabilities.
- Unapproved variations and unsupported charges should be clearly identified.
- Missing documentation should remain an unresolved issue rather than being filled with assumptions.
- Tax deductions, retention and advance recovery require careful treatment and appropriate contractual or Finance confirmation.

A notable finding in PE-006 was that one model recommended a partial payment based on an assumed full mobilisation advance recovery, while the available evidence did not establish that the full recovery was due at that stage.

## 7. Project Deliverables

This repository is intended to contain:

- The six fictional procurement evaluation test cases.
- The weighted evaluation rubric.
- Model-generated responses and assessment records.
- Comparative score summaries.
- Error analysis and key findings.
- The consolidated evaluation report.

## 8. Project Limitations

ProcureEval is a manually conducted, rubric-based portfolio evaluation using fictional scenarios.

The results represent assessments of the specific model responses reviewed. They are not an independent scientific benchmark, statistical validation, certification, or proof of general model performance.

No real supplier payments, confidential company records, or live procurement systems were used.

The project does not automate payment approval or replace professional procurement, accounting, tax, or compliance review.

## 9. Skills Demonstrated

- AI Response Evaluation
- AI Output Quality Assurance
- Financial and Procurement Reconciliation
- Numerical and Factual Accuracy Assessment
- Risk Identification
- Evidence-Based Reasoning
- Structured Documentation
- Comparative Model Assessment
- Quality-Control Analysis

## 10. Author

**Davidson Iwuanyanwu**

AI Evaluation | Procurement Operations | Quality Assurance | Technology

[LinkedIn Profile](https://www.linkedin.com/in/iwuanyanwu-davidson-329130289/)

[Personal Portfolio](https://davidson806.github.io/)

---

**ProcureEval — Evaluating AI reliability through practical business and procurement scenarios.**
