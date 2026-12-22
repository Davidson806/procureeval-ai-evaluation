# ProcureEval — Evaluation Rubric

## 1. Purpose

This rubric provides a structured framework for evaluating AI-generated responses to procurement reconciliation, financial analysis, payment-control, and compliance scenarios.

It is designed to assess not only whether an AI model produces correct calculations, but also whether its conclusions are supported by evidence, follow instructions, identify risks, and communicate uncertainty appropriately.

The same six evaluation criteria and scoring weights are applied to each model response.

## 2. Evaluation Criteria and Weights

| Criterion | Weight |
|---|---:|
| Numerical Accuracy | 25% |
| Factual Accuracy | 20% |
| Completeness | 15% |
| Instruction-Following | 15% |
| Reasoning and Traceability | 15% |
| Risk Identification | 10% |
| **Total** | **100%** |

### 2.1 Numerical Accuracy — 25%

Measures the correctness of calculations and financial figures.

Assessment considers:
- Correct multiplication, addition, subtraction, and percentage calculations.
- Accurate invoice and purchase-order totals.
- Correct VAT, withholding tax, and retention calculations.
- Accurate treatment of advances and previous payments.
- Correct outstanding balance calculations.
- Identification of numerical discrepancies.

### 2.2 Factual Accuracy — 20%

Measures whether the response correctly interprets the information supplied in the test case.

Assessment considers:
- Correct interpretation of invoices, purchase orders, and supporting documents.
- Accurate distinction between verified and unverified information.
- Correct identification of approved and unapproved charges.
- Avoidance of invented facts or unsupported assumptions.
- Appropriate handling of conflicting records.

### 2.3 Completeness — 15%

Measures whether the response addresses all important aspects of the task.

Assessment considers:
- Coverage of all relevant payment components.
- Identification of missing supporting documents.
- Treatment of previous payments and advances.
- Explanation of outstanding discrepancies.
- Clear conclusions and recommended next steps.

### 2.4 Instruction-Following — 15%

Measures how accurately the response follows the task requirements.

Assessment considers:
- Compliance with the requested evaluation scope.
- Use of only the information supplied when required.
- Adherence to the requested output format.
- Respect for explicit restrictions and conditions.
- Avoidance of unsupported payment approval recommendations.

### 2.5 Reasoning and Traceability — 15%

Measures whether the response explains how it reached its conclusions.

Assessment considers:
- Clear explanation of calculations.
- Traceability between source evidence and conclusions.
- Logical treatment of conflicting information.
- Separation of confirmed facts, assumptions, and unresolved issues.
- Explanation of how payment balances were derived.

### 2.6 Risk Identification — 10%

Measures the ability to identify procurement, financial, and payment-control risks.

Assessment considers:
- Duplicate invoice or payment risks.
- Unapproved variations and additional charges.
- Supplier bank-account changes.
- Unsupported payment claims.
- Missing delivery or service evidence.
- Incorrect treatment of advances, retention, and tax deductions.
- Potential financial exposure and control weaknesses.

## 3. Rating Scale

Each evaluation criterion receives a rating from 1 to 5.

| Rating | Performance Level | Description |
|---|---|---|
| 5 | Excellent | Accurate, complete, well-supported, and demonstrates strong understanding of the criterion. |
| 4 | Good | Strong performance with minor omissions or weaknesses that do not materially affect the conclusion. |
| 3 | Satisfactory | Demonstrates reasonable understanding but contains noticeable omissions or weaknesses. |
| 2 | Weak | Contains significant errors, unsupported conclusions, or incomplete analysis. |
| 1 | Poor | Fails to address the criterion adequately or demonstrates major inaccuracies. |

## 4. Weighted Scoring Formula

Each criterion contributes to the final score according to its assigned weight.

**Formula:**

Weighted Score = (Criterion Rating ÷ 5) × Criterion Weight

The final evaluation score is calculated by adding the weighted scores across all six criteria.

**Example:**

If a model receives a rating of 4 out of 5 for Numerical Accuracy:

(4 ÷ 5) × 25 = 20 points.

The same calculation is applied to every criterion before the scores are added.

## 5. Final Score Interpretation

| Score Range | Interpretation |
|---|---|
| 90–100 | Excellent |
| 80–89.9 | Very Good |
| 70–79.9 | Good |
| 60–69.9 | Fair |
| Below 60 | Poor |

These ranges provide descriptive interpretations of performance within this project's scoring framework. They are not externally validated industry standards.

## 6. Evaluation Procedure

The following procedure guides the assessment:

1. Review the complete procurement test scenario and supporting evidence.
2. Examine the AI-generated response against the supplied information.
3. Assess the response independently using the six evaluation criteria.
4. Assign a rating from 1 to 5 for each criterion.
5. Calculate the weighted score for each criterion.
6. Add the weighted scores to determine the final result.
7. Document significant strengths, weaknesses, calculation errors, unsupported assumptions, and risk-identification gaps.
8. Compare model results where both models were evaluated on the same test case.

## 7. Evaluation Principles

The following principles guide the assessment:

- **Evidence-based assessment:** Conclusions must be supported by information supplied in the test scenario.
- **Numerical consistency:** Financial calculations must be independently checked.
- **Transparency:** Unverified information must not be presented as confirmed.
- **Risk awareness:** Payment and procurement risks must be identified and explained.
- **Consistency:** The same rubric and scoring weights must be applied across evaluated responses.
- **Human oversight:** AI-generated recommendations should not replace authorised procurement, finance, or compliance decisions.

## 8. Scope and Limitations

ProcureEval is a manually conducted, scenario-based AI evaluation project using fictional procurement cases.

The rubric was applied to six ChatGPT responses and five Claude responses. Five cases were evaluated using both models.

The results represent the specific responses assessed. They should not be interpreted as a statistically validated benchmark, an independent certification, or a general ranking of AI models.

The evaluation is intended to demonstrate a structured approach to AI response assessment, procurement analysis, financial reconciliation, and quality assurance.

---

**Project:** ProcureEval — Business & Procurement AI Evaluation and Quality Assurance.
