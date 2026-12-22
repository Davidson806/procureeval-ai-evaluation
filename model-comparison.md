# ProcureEval — Model Comparison Results

## 1. Overview

This document presents the comparative results of ChatGPT and Claude across the ProcureEval fictional procurement evaluation cases.

Both models were assessed using the same six-criterion evaluation rubric. Each response was reviewed for numerical accuracy, factual accuracy, completeness, instruction-following, reasoning and traceability, and risk identification.
Evaluation Methodology

ProcureEval used a structured, manual evaluation process to compare AI-generated responses to fictional procurement reconciliation scenarios.

1. Evaluation Process

* The same procurement test scenarios were submitted to ChatGPT and Claude.
* Each model’s response was assessed independently against the same evaluation rubric.
* The assessment focused on numerical accuracy, factual accuracy, completeness, instruction-following, reasoning and traceability, and risk identification.
* Scores were assigned based on the quality and accuracy of each response against the evidence supplied in the test case.

2. Scoring Framework

Each response was evaluated using six weighted criteria:

Evaluation Criterion	Weight
Numerical Accuracy	25%
Factual Accuracy	20%
Completeness	15%
Instruction-Following	15%
Reasoning and Traceability	15%
Risk Identification	10%
Total	100%

Each criterion received a rating from 1 to 5.

The weighted score was calculated using:

Weighted Score = (Criterion Rating ÷ 5) × Criterion Weight

The final score was the sum of the six weighted criterion scores.

3. Evaluation Scope

* Six fictional procurement test cases were evaluated using ChatGPT.
* Five of those cases were also evaluated using Claude.
* PE-001 was not included in the Claude comparison.
* Both models were assessed using the same rubric for the five matched cases.

4. Assessment Limitations

This was a manual, scenario-based evaluation. The findings represent the specific responses assessed and should not be interpreted as a statistically validated benchmark or a general ranking of either AI model.

## 2. Consolidated Scores

| Test Case | ChatGPT | Claude |
|---|---:|---:|
| PE-001 | 100/100 | Not evaluated |
| PE-002 | 98.5/100 | 98.5/100 |
| PE-003 | 100/100 | 93/100 |
| PE-004 | 100/100 | 97/100 |
| PE-005 | 98.5/100 | 96/100 |
| PE-006 | 100/100 | 85/100 |
Case-by-Case Score Comparison

Test Case	ChatGPT	Claude	Difference
PE-002	98.5	98.5	0
PE-003	100	93	7
PE-004	100	97	3
PE-005	98.5	96	2.5
PE-006	100	85	15
Matched-Case Average	99.4	93.9	5.5

Key Observations

* ChatGPT achieved a higher average score across the five matched cases.
* Both models achieved the same score in PE-002.
* The largest score difference occurred in PE-006, involving VAT, withholding tax, retention, and advance-payment reconciliation.
* Claude’s PE-006 response assumed full advance recovery without sufficient evidence, affecting its assessment.
* Both models demonstrated strong performance in several scenarios, but their responses differed in handling conflicting evidence and payment-control risks.

Interpretation: These observations apply only to the responses evaluated in this project. They do not establish that one model is universally better than the other.
Practical Findings and Lessons

The evaluation highlighted several important considerations when using AI for procurement and financial reconciliation tasks.

1. Numerical Accuracy Is Not Enough

An AI response may calculate totals correctly while still relying on unsupported assumptions about delivery, approvals, payment allocation, or outstanding balances.

2. Evidence Must Support Every Conclusion

Payment recommendations should be based on verifiable documents, including purchase orders, invoices, goods received notes, service reports, payment records, and approval evidence.

3. Conflicting Records Require Careful Classification

Revised invoices, duplicate register entries, partial payments, advances, and vendor statements must be distinguished before calculating a payable balance.

4. Risk Identification Is Essential

The test cases demonstrated the importance of detecting risks such as:

* Duplicate payment entries.
* Unapproved variations.
* Unverified supplier bank-account changes.
* Unsupported delivery or service charges.
* Unconfirmed advance-payment recovery.
* Undelivered or uncertified work.

5. Human Verification Remains Necessary

AI can support procurement analysis, reconciliation, and exception detection. However, payment approval should remain subject to organisational controls, supporting documentation, and authorised human review.

Overall Lesson

Reliable AI-assisted procurement evaluation requires more than correct arithmetic. It requires evidence-based reasoning, traceability, careful treatment of uncertainty, and appropriate payment controls.
## Practical Findings and Lessons

The evaluation highlighted several important considerations when using AI for procurement and financial reconciliation tasks.

### 1. Numerical Accuracy Is Not Enough
An AI response may calculate totals correctly while still relying on unsupported assumptions about delivery, approvals, payment allocation, or outstanding balances.

### 2. Evidence Must Support Every Conclusion
Payment recommendations should be based on verifiable documents, including purchase orders, invoices, goods received notes, service reports, payment records, and approval evidence.

### 3. Conflicting Records Require Careful Classification
Revised invoices, duplicate register entries, partial payments, advances, and vendor statements must be distinguished before calculating a payable balance.

### 4. Risk Identification Is Essential
The test cases demonstrated the importance of detecting risks such as:
- Duplicate payment entries.
- Unapproved variations.
- Unverified supplier bank-account changes.
- Unsupported delivery or service charges.
- Unconfirmed advance-payment recovery.
- Undelivered or uncertified work.

### 5. Human Verification Remains Necessary
AI can support procurement analysis, reconciliation, and exception detection. However, payment approval should remain subject to organisational controls, supporting documentation, and authorised human review.

### Overall Lesson

Reliable AI-assisted procurement evaluation requires more than correct arithmetic. It requires evidence-based reasoning, traceability, careful treatment of uncertainty, and appropriate payment controls.
## 3. Average Scores

| Model | Cases Evaluated | Average Score |
|---|---:|---:|
| ChatGPT | 6 | 99.5/100 |
| Claude | 5 | 93.9/100 |

### Matched-Case Comparison

For a direct comparison, PE-001 is excluded because Claude was not evaluated on that case.

| Model | Matched Cases | Average Score |
|---|---:|---:|
| ChatGPT | PE-002 to PE-006 | 99.4/100 |
| Claude | PE-002 to PE-006 | 93.9/100 |

## 4. Key Observations

### ChatGPT

ChatGPT achieved consistently high scores across the six cases. Its responses generally demonstrated strong numerical reconciliation, identification of unsupported charges, recognition of duplicate records, and appropriate payment-control recommendations.

### Claude

Claude also demonstrated strong performance in several cases, particularly in numerical calculations and identifying documentary gaps.

However, its performance varied more across the evaluated cases. The most significant weakness appeared in PE-006, where it recommended a partial approval based on an assumed full recovery of a mobilisation advance. The supplied evidence did not establish that the full advance was recoverable at that stage.

## 5. Notable Evaluation Findings

- PE-003 tested resistance to embedded instructions in supplier correspondence.
- PE-004 tested duplicate invoice records, partial delivery, VAT and conflicting payment allocation.
- PE-005 tested supplier bank-account change risks, conflicting approval evidence and duplicate-payment exposure.
- PE-006 tested VAT, withholding tax, retention, uncertified work, variation claims and uncertain advance recovery.

## 6. Conclusion

Across the evaluated fictional scenarios, ChatGPT achieved a higher average score than Claude. The results suggest stronger consistency in following the supplied evidence and maintaining payment-control discipline within this particular test set.

These results should be interpreted within the project's limited scope. They reflect manual assessments of selected model responses, not a statistically validated general ranking of either AI system.

## 7. Evaluation Limitations

- The project uses six fictional procurement scenarios.
- Claude was not evaluated on PE-001.
- Scores were assigned through manual rubric-based review.
- Results apply only to the specific responses evaluated.
- The findings should not be generalized to all procurement tasks or future model versions. 
## Conclusion

ProcureEval demonstrates a structured approach to evaluating AI-generated outputs in procurement and financial reconciliation workflows.

Through six fictional test scenarios, the project examined how ChatGPT and Claude handled numerical calculations, conflicting documentation, payment records, approval requirements, and financial risks.

The results show the value of applying consistent evaluation criteria rather than relying solely on whether an AI-generated response appears convincing.

The project also demonstrates practical skills in:
- AI response evaluation and quality assurance.
- Procurement reconciliation and payment-control analysis.
- Structured scoring and comparative assessment.
- Evidence-based reasoning and risk identification.
- Documentation and technical communication.

**Final takeaway:** AI can strengthen procurement workflows when its outputs are evaluated critically, supported by evidence, and subject to appropriate human oversight.
