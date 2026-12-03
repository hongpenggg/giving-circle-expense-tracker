# Business Rules and Financial Validation Specification

## 1. Purpose

This document defines the deterministic business rules for the Giving Circles Expense Tracker.

All financial and eligibility decisions must be implemented through this rules framework.

An LLM may provide suggestions or explanations, but it must not override these rules.

## 2. Rule Configuration

Every business rule should have:

- Unique rule identifier.
- Rule name.
- Description.
- Rule category.
- Effective date.
- Expiry date, if applicable.
- Version.
- Status.
- Owner or approving authority.
- Configuration values.
- Decision outcome.

Rule statuses:

- `DRAFT`
- `APPROVED`
- `ACTIVE`
- `SUPERSEDED`
- `RETIRED`

Only approved and active rules may be used in production validation.

Historical validation must remain reproducible using the original rule version.

## 3. Document Date Validation

**Rule ID:** `DOC-001`

Purpose: Verify that the expenditure document date falls within the permitted reporting period.

Inputs:
- Document date.
- Reporting period start.
- Reporting period end.

Expected logic:

`reporting_period_start <= document_date <= reporting_period_end`

Outcomes:
- `PASS`
- `FAIL`
- `REVIEW_REQUIRED`

Missing or ambiguous dates must not be treated as a pass.

The applicable date field may differ by document type. For example, an invoice may contain an invoice date and a billing period.

The exact date-selection policy must be approved.

## 4. Allowable Expense Validation

**Rule ID:** `EXP-001`

Purpose: Verify that expenditure is consistent with the approved allowable-expense catalogue.

Each category should contain:
- Category identifier.
- Category name.
- Description.
- Inclusion criteria.
- Exclusion criteria.
- Examples.
- Required evidence.
- Effective dates.

Illustrative categories currently mentioned in project documentation include:
- Utilities.
- Telecommunications.
- Groceries.
- Education.
- Medical expenses.

Illustrative non-allowable examples include:
- Alcohol.
- Tobacco.
- Gambling.
- Luxury goods.
- Discretionary entertainment.

These examples must not be treated as the complete or approved policy catalogue.

The authoritative catalogue must be supplied and approved by the programme owner.

Outcomes:
- `PASS`
- `FAIL`
- `REVIEW_REQUIRED`

Unknown items must be routed for review.

## 5. Family Identity Validation

**Rule ID:** `ID-001`

Purpose: Check whether names appearing on documents correspond to registered family members where the document contains a name.

Inputs:
- Extracted document name.
- Registered family member names.
- Document type.
- Matching confidence.

Expected outcomes:
- `PASS`
- `REVIEW_REQUIRED`
- `FAIL`

Rules:
- Documents without a name must not fail solely because no name can be extracted.
- Strong name matches may pass according to an approved matching policy.
- OCR uncertainty must route to review.
- Partial or ambiguous matches must not result in automatic rejection.
- Bank statements require careful handling because account-holder names may differ from the person submitting the document.

The exact permitted name-matching exceptions require programme approval.

## 6. Supporting Evidence Validation

**Rule ID:** `DOC-002`

Purpose: Ensure that appropriate evidence is available for the expenditure being claimed.

Examples:

| Expense / Evidence Type | Supporting Evidence |
|---|---|
| Recurring bill onboarding | Initial invoice |
| Recurring bill payment | Receipt or statement showing payment |
| Organisation payment | Transfer or PayNow proof |
| Invoice requiring payment confirmation | Invoice plus proof of payment |
| Grocery voucher purchase | Voucher with serial number |

The required document combinations must be defined in an approved document matrix.

Do not reject an expense solely because an optional document is absent.

Do not mark evidence complete if a required payment document is missing.

## 7. Payment Evidence Matching

**Rule ID:** `PAY-001`

Purpose: Associate different documents with the same underlying expense.

Possible matching attributes:
- Supplier.
- Amount.
- Currency.
- Transaction date.
- Invoice number.
- Payment reference.
- Recipient.
- Billing period.

Matching outcomes:
- `MATCHED`
- `POSSIBLE_MATCH`
- `UNMATCHED`
- `REVIEW_REQUIRED`

The system must support one expense having multiple supporting documents.

The system must avoid counting invoices, receipts and bank statements as separate expenditure where they refer to the same transaction.

## 8. Duplicate Document Detection

**Rule ID:** `DUP-001`

Check:
- Original file checksum.
- WhatsApp message ID.
- Document reference number.
- Voucher serial number.
- Merchant, date and amount combination.

Duplicate detection outcomes:
- `UNIQUE`
- `POSSIBLE_DUPLICATE`
- `CONFIRMED_DUPLICATE`

A duplicate must not automatically delete an original document.

Potential duplicates must be reviewable.

## 9. Funding and 90% Threshold

**Rule ID:** `FUND-001`

The platform must track:

- Giving Circles contributions received.
- Matched funding received.
- Total received funding.
- Family allocation.
- Validated expenditure.
- Accepted expenditure, if formal acceptance is required.
- Remaining allocation.

The project requires expenditure monitoring against a 90% funding threshold.

However, the exact mathematical meaning has not yet been approved.

The implementation must therefore support a configurable formula and must not hardcode a maximum or minimum interpretation.

Potential metrics to retain separately:

`Total Received Funding = GC Contributions Received + Matched Funding Received`

`Funding Utilisation = Eligible Expenditure / Approved Funding Base`

`Remaining Allocation = Approved Allocation - Countable Expenditure`

The approved business owner must specify:
- Whether 90% is a maximum or minimum threshold.
- Which funds belong in the denominator.
- Whether expenditure must be submitted, validated or formally accepted before counting.
- Treatment of unmatched funding.
- Treatment of refunds and reversals.
- Treatment of adjustments.
- Whether calculations are family-level or programme-level.
- Whether the threshold applies per reporting period or across the programme lifecycle.

Until approved:
- Store inputs separately.
- Display calculations as provisional.
- Do not automatically reject or approve expenses based on an assumed interpretation.

## 10. Funding Data Principles

Do not confuse:

- Contributions received.
- Matched funding received.
- Allocation.
- Expenditure submitted.
- Expenditure validated.
- Expenditure formally accepted.

These must remain separate concepts in the database.

Do not use `spent` as a single overloaded field.

## 11. OCR Confidence

**Rule ID:** `OCR-001`

The system must store extraction confidence where available.

A configurable threshold may be used to route documents for review.

Do not assume that a single confidence value is sufficient for every field.

Critical fields include:
- Amount.
- Date.
- Merchant.
- Account holder.
- Voucher serial number.
- Payment recipient.

The threshold and handling policy must be calibrated through pilot testing.

## 12. Monthly Amount Raised Versus Amount Spent

**Rule ID:** `FUND-002`

Purpose: Identify monthly expenditure that is lower than the amount raised.

Inputs:
- Monthly GC contributions received.
- Monthly expenditure.
- Relevant family and programme.
- Reporting month.

Calculation:

`Difference = Amount Raised - Total Amount Spent`

When:

`Total Amount Spent < Amount Raised`

Generate:

`UNDERSPEND_REVIEW`

The alert must show the difference and underlying records.

Important:
- This is a monitoring rule, not an automatic expense rejection.
- Do not assume that all funds raised in a month must be spent in that same month.
- The programme owner must approve whether reconciliation is monthly, cumulative or based on funding receipt cohorts.
- Pending and unvalidated receipts must be distinguished from validated expenditure.
- Refunds and adjustments must be handled explicitly.

## 13. Non-Allowable Expenditure Flag

**Rule ID:** `EXP-002`

When an expense does not comply with an approved allowable-expense rule, the system must:
- Flag the expense.
- Record the applicable rule.
- Record the extracted expense description and amount.
- Generate a validation result.
- Route uncertain cases for review.
- Include the expense in exception reporting.

An AI-generated classification alone must not constitute a final rejection.

## 14. Receipt Submission Deadline Following GC Contributions

**Rule ID:** `FUND-003`

When a GC contribution is received and attributed to a family, the family must upload at least one qualifying receipt within one calendar month of the contribution received date.

Requirements:

1. Record the actual contribution received date.
2. Calculate the receipt submission deadline as one calendar month after that date.
3. Check whether at least one qualifying receipt has been successfully received and stored for the family on or after the contribution received date and by the deadline.
4. A receipt upload satisfies this monitoring requirement even if OCR extraction or financial validation is still pending.
5. An invoice, bank statement or unrelated document must not automatically qualify as a receipt.
6. If no qualifying receipt has been uploaded by the deadline, generate an overdue receipt alert.
7. Notify the designated NVPC officer and/or Charity Partner.
8. Record the alert, contribution reference, deadline and notification history.
9. When a qualifying receipt is subsequently uploaded, update the alert status while retaining the historical overdue record.

The monitoring requirement is evaluated against each applicable family-level contribution or funding allocation.

A receipt uploaded before the contribution received date does not satisfy the requirement for that contribution.

This is a one-time submission requirement for each applicable contribution, not a recurring requirement to upload a receipt every month after the first receipt has been received.

The system must distinguish:
- No receipt uploaded.
- Receipt uploaded and stored.
- Receipt uploaded but OCR processing is pending.
- Receipt uploaded but validation is pending.
- Receipt uploaded and validated.
- Receipt uploaded after the deadline.

A late receipt may resolve the outstanding requirement but must not erase the historical overdue alert.

## 15. Monthly Excel Reconciliation

**Rule ID:** `RPT-001`

Generate monthly figures for:
- Amount raised.
- Total expenditure submitted.
- Total expenditure validated.
- Difference between amount raised and expenditure.
- Non-allowable expenditure exceptions.
- Receipt submission status.

Use Azure SQL as the authoritative data source.

Excel updates must be traceable and idempotent.

## 16. Validation Outcome

Each rule execution must generate:

- Rule ID.
- Rule version.
- Input reference.
- Result.
- Explanation.
- Timestamp.
- Processing run ID.
- Relevant evidence.
- Reviewer decision, where applicable.

An overall validation result must be derived from the individual rule results.

Suggested outcomes:

- `VALIDATION_PASSED`
- `REVIEW_REQUIRED`
- `INCOMPLETE`
- `NOT_ELIGIBLE`

Do not use `APPROVED` to mean that OCR or automated checks passed.

Reserve formal acceptance or approval for the authorised programme process.

## 17. Rule Execution Principles

- Rules must be deterministic.
- Rules must be independently testable.
- Rules must have explicit versions.
- Rules must not depend on free-form LLM outputs.
- Rule execution must be repeatable.
- Historical results must remain traceable.
- Manual overrides must require an authorised actor and reason.

