# Business and System Workflows

## Giving Circles Expense Tracker

## 1. Overview

The system follows this lifecycle:

1. Programme setup.
2. Family and Charity Partner onboarding.
3. Funding and reporting-period setup.
4. Document collection.
5. Formal submission.
6. OCR and extraction.
7. Deterministic validation.
8. Manual review where required.
9. Expenditure and funding updates.
10. Programme closure and audit.

A critical requirement is that document collection and formal submission are separate processes.

---

## 2. Workflow A — Programme Setup

**Actor:** NVPC Administrator

1. Create programme record.
2. Configure programme start and end dates.
3. Configure reporting periods.
4. Configure reporting deadlines.
5. Associate approved policies and allowable-expense catalogue.
6. Configure funding rules after approval.
7. Configure reminder schedules.
8. Register participating families.
9. Register Charity Partners.
10. Associate families with Charity Partners.
11. Record contributions and matched funding.
12. Create family allocations.
13. Activate programme.

**Output:** Active programme ready for onboarding.

---

## 3. Workflow B — Family Onboarding

**Actors:** Family, CP and NVPC Administrator

1. NVPC or an authorised administrator creates or imports the family record.
2. Family receives an invitation.
3. Family initiates WhatsApp registration.
4. System identifies the phone number.
5. System requests the relevant registration information.
6. System validates the invitation and family association.
7. System verifies the registration through an approved process.
8. Family members are associated with the family.
9. Assigned Charity Partner is linked.
10. Family receives confirmation.
11. Family account becomes active.

**Failure cases:**

- Unknown phone number.
- Expired invitation.
- Duplicate registration.
- Family association mismatch.
- Incorrect verification details.
- Inactive family.
- Inactive programme.

Do not automatically associate an unknown phone number with a family.

---

## 4. Workflow C — Document Upload

**Actor:** Family or authorised CP

1. User sends a document through WhatsApp.
2. WhatsApp sends a webhook event.
3. Backend verifies the webhook.
4. Backend checks whether the event has already been processed.
5. Backend verifies that the sender is associated with an authorised user.
6. Backend validates attachment metadata.
7. Backend downloads the attachment.
8. Backend calculates a file checksum.
9. Original document is stored in SharePoint.
10. Document metadata is created in Azure SQL.
11. Document status becomes `RECEIVED`.
12. Document is associated with the family and relevant programme.
13. Background processing job is created.
14. User receives a confirmation message.

Example response:

"Your document has been received and saved. It will be processed and added to your document collection."

This message must not imply that the expense has been approved.

---

## 5. Workflow D — OCR Processing

**Actor:** Background Processing Worker

1. Retrieve document-processing job.
2. Check that document is accessible.
3. Set status to `PROCESSING`.
4. Identify document type.
5. Submit supported document to Azure AI Document Intelligence.
6. Retrieve extracted information.
7. Normalise dates, amounts and references.
8. Record confidence values.
9. Store original extraction output.
10. Store normalised extracted fields.
11. Check for obvious duplicate indicators.
12. Associate extraction results with the document.
13. Update document status.

Possible outcomes:

- `EXTRACTED`
- `EXTRACTION_REVIEW_REQUIRED`
- `EXTRACTION_FAILED`

A failed extraction must not delete the document.

---

## 6. Workflow E — Draft Document Collection

**Actor:** Family or authorised CP

1. User uploads documents over time.
2. System processes each document.
3. Documents remain associated with the relevant family.
4. Documents are available for the applicable reporting period.
5. System shows the collected document status.
6. Family may add further documents.
7. No formal submission is created until the user or authorised representative submits the batch.

Draft collection status is independent of individual OCR processing status.

Documents awaiting processing may still exist in the draft collection.

---

## 7. Workflow F — Formal Submission

**Actor:** Family or authorised CP

1. System sends a reminder seven days before the deadline.
2. User reviews the documents collected for the reporting period.
3. User initiates formal submission.
4. System displays the proposed submission summary.
5. User confirms the submission.
6. System creates a submission batch.
7. System links relevant documents to the batch.
8. System records submitter and timestamp.
9. Batch status becomes `SUBMITTED`.
10. System starts submission-level validation.
11. User receives confirmation.

The system must support an ad-hoc submission workflow where permitted.

The system must not silently change the reporting period of a previously submitted document.

---

## 8. Workflow G — Submission Completeness Check

**Actor:** Validation Engine

1. Retrieve submission batch.
2. Retrieve required document types for the reporting period.
3. Identify documents received.
4. Identify missing documents.
5. Check recurring expense requirements.
6. Identify documents requiring payment evidence.
7. Identify incomplete or unreadable documents.
8. Record completeness results.

Possible outcomes:

- `COMPLETE`
- `INCOMPLETE`
- `REVIEW_REQUIRED`

If incomplete:

1. Create an outstanding-document request.
2. Notify the family or CP.
3. Record the request.
4. Keep the submission open or in an action-required state according to approved workflow configuration.

---

## 9. Workflow H — Expense Validation

**Actor:** Deterministic Rules Engine

For each identifiable expense:

1. Load extracted information.
2. Identify family and programme.
3. Identify reporting period.
4. Validate document date.
5. Check applicable expense category.
6. Check allowable-expense rules.
7. Check family-member identity where required.
8. Check payment evidence where required.
9. Check duplicate indicators.
10. Retrieve relevant funding information.
11. Apply approved funding rules.
12. Record each result.
13. Generate an overall validation outcome.

Possible outcomes:

- `VALIDATION_PASSED`
- `REVIEW_REQUIRED`
- `INCOMPLETE`
- `NOT_ELIGIBLE`

Validation passing does not automatically constitute formal programme approval.

---

## 10. Workflow I — Payment Evidence Matching

Examples:

### Invoice with Receipt

1. Identify invoice.
2. Identify corresponding receipt.
3. Compare supplier.
4. Compare amount.
5. Compare reference numbers where available.
6. Compare dates and billing information.
7. Associate documents with one expense.
8. Record matching confidence.
9. Route uncertain matches for review.

### Bank Statement

1. Identify account holder.
2. Identify transaction.
3. Extract transaction date.
4. Extract amount.
5. Extract transaction reference or recipient.
6. Match against the relevant expense or invoice.
7. Route uncertain matches for review.

### Grocery Voucher

1. Extract serial number.
2. Extract value.
3. Extract date and other available details.
4. Compare serial number with recorded voucher information where available.
5. Flag potential duplicate use.

Do not assume that OCR extraction alone is sufficient proof of payment.

---

## 11. Workflow J — Manual Review

**Actor:** Authorised NVPC Officer

A manual review case may be created because of:

- Low OCR confidence.
- Unknown merchant.
- Ambiguous expense classification.
- Missing payment evidence.
- Family-member name mismatch.
- Potential duplicate document.
- Funding exception.
- Unclear policy.
- Contradictory evidence.

Review process:

1. Create review case.
2. Assign reviewer.
3. Display original document.
4. Display extracted information.
5. Display relevant business rule.
6. Display previous validation outcomes.
7. Allow reviewer to request additional information.
8. Allow authorised reviewer to record a decision.
9. Require a reason for rejection or override.
10. Record reviewer identity and timestamp.
11. Update the case and associated validation status.
12. Notify the relevant family or CP.

The system must preserve the original automated validation result when a manual decision is recorded.

---

## 12. Workflow K — Reminders

**Actor:** Scheduled Reminder Service

For each active reporting period:

1. Identify submission deadline.
2. Calculate the seven-day reminder date.
3. Send reminder seven days before the deadline.
4. Record reminder event.
5. Send reminder on the due date.
6. Record delivery status.
7. Identify outstanding submissions.
8. Apply any additional approved escalation policy.

Reminder processing must be idempotent.

Do not send routine reminders after the programme has entered the relevant closed state.

---

## 13. Workflow L — Funding Monitoring

**Actor:** Funding Service

1. Retrieve received contributions.
2. Retrieve matched funding received.
3. Retrieve family allocation.
4. Retrieve relevant expenditure records.
5. Separate pending, validated and accepted expenditure.
6. Apply the approved funding calculation.
7. Calculate remaining allocation.
8. Generate funding utilisation metrics.
9. Display results to authorised administrators.

Do not use an unapproved interpretation of the 90% requirement.

---

## 14. Workflow M — Programme Closure

**Actor:** NVPC Administrator

1. Programme reaches its closing date or is manually marked for closure.
2. Programme status changes to `CLOSING`.
3. Scheduled automation is paused.
4. NVPC administrators receive a closure notification.
5. Outstanding submissions are identified.
6. Pending documents are identified.
7. Outstanding review cases are identified.
8. Funding and expenditure reconciliation is performed.
9. Authorised officers complete final checks.
10. Closure decision is recorded.
11. Programme status changes to `CLOSED`.
12. Records remain available for audit.

A closed programme must not lose its historic data or audit trail.

---

## 15. Workflow N — Monthly Contribution and Expenditure Reconciliation

**Actors:** NVPC Administrator and System

1. Record GC member contributions received.
2. Associate contributions with the relevant programme and family allocation.
3. Aggregate contributions by month.
4. Retrieve uploaded receipts and supporting documents.
5. Aggregate expenditure by family and month.
6. Exclude duplicate evidence from expenditure calculations.
7. Retrieve validated expenditure totals.
8. Compare monthly amounts raised against expenditure.
9. Identify non-allowable expenditure and outstanding review cases.
10. Calculate the difference between amount raised and amount spent.
11. Generate financial reconciliation alerts where applicable.
12. Update the monthly Excel reporting workbook.
13. Record the update and its timestamp.
14. Make monthly figures available on the administrative dashboard.

---

## 16. Workflow O — Excel Reporting

1. Retrieve authorised monthly contribution data from Azure SQL.
2. Retrieve corresponding expenditure data.
3. Calculate monthly financial totals.
4. Calculate outstanding differences.
5. Generate the Excel reporting output.
6. Update the approved workbook or produce an export.
7. Verify that the update completed successfully.
8. Record the export/update status.
9. Allow authorised officers to retrieve the latest workbook.

Updates must be idempotent. Re-running an export must not duplicate previously exported financial records.

---

## 17. Workflow P — Receipt Inactivity Alert

**Actor:** Scheduled Monitoring Service

1. Retrieve funding records and their received dates.
2. Identify families with funding received.
3. Check whether qualifying expenditure receipts have been uploaded.
4. Determine the date of the latest qualifying receipt.
5. Calculate the elapsed time since funding receipt or latest qualifying receipt, according to the approved monitoring rule.
6. If the configured one-month period is exceeded, generate an alert.
7. Notify the designated NVPC officer and/or Charity Partner.
8. Record the alert and notification.
9. Monitor the case until supporting evidence is received or an authorised officer resolves it.

An alert must not be generated repeatedly without updating the existing open case. Repeated notifications should follow a configurable escalation policy.

---

## 18. Important State Machines

### Document State

`RECEIVED -> STORED -> PROCESSING -> EXTRACTED`

Possible exception paths:

- `PROCESSING -> EXTRACTION_REVIEW_REQUIRED`
- `PROCESSING -> EXTRACTION_FAILED`

A corrected extraction must preserve the previous extraction result.

### Submission State

- `DRAFT`
- `SUBMITTED`
- `VALIDATING`
- `ACTION_REQUIRED`
- `UNDER_REVIEW`
- `VALIDATION_COMPLETED`
- `CLOSED`

Transitions must be validated by the backend.

### Review Case State

- `OPEN`
- `ASSIGNED`
- `IN_PROGRESS`
- `WAITING_FOR_INFORMATION`
- `RESOLVED`
- `CLOSED`

All state changes must be auditable.
