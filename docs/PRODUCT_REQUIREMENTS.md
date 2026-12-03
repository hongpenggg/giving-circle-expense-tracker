# Product Requirements Document

## Giving Circles Expense Verification & Fund Tracking Platform

**Status:** Proposed  
**Primary Users:** Families, Charity Partners and NVPC Officers  
**Primary Interface:** WhatsApp  
**Administrative Interface:** Web-based officer interface (technology to be confirmed)

---

## 1. Product Scope

The platform manages the collection, submission, validation, monitoring and audit of expenditure incurred by families participating in the Giving Circles programme.

The system is not simply a document-upload application.

It must manage the relationship between:

- Families.
- Family members.
- Charity Partners.
- Giving Circles contributions.
- Matched funding.
- Funding allocations.
- Reporting periods.
- Supporting documents.
- Expenses.
- Validation results.
- Manual reviews.
- Programme closure.

## 2. User Roles

### 2.1 Family

A participating family can:

- Register through an authorised invitation.
- Associate a WhatsApp number with its family account.
- Upload invoices, receipts and supporting evidence.
- Accumulate documents before formal submission.
- Review collected document status.
- Formally submit documents for a reporting period.
- Receive deadline reminders.
- Receive requests for additional information.
- Receive submission status notifications.
- Request assistance.

A family must only access its own information.

### 2.2 Charity Partner (CP)

An authorised Charity Partner can:

- Associate with assigned families.
- Submit supporting documents on behalf of an assigned family.
- Monitor submission progress for assigned families.
- Receive document requests.
- Assist in resolving incomplete submissions.

A CP must not access unrelated families.

A full CP web portal is not assumed for the initial MVP. The required CP interaction channel and interface must be confirmed.

### 2.3 NVPC Officer

An authorised officer can:

- View participating families.
- View assigned Charity Partners.
- Manage programme records.
- Review submitted evidence.
- Review validation results.
- Resolve exceptions.
- Request additional documentation.
- Record authorised decisions.
- Monitor funding utilisation.
- Review submission compliance.
- View audit history.
- Export supporting audit records.
- Manage programme closure.

### 2.4 System Administrator

An authorised system administrator can:

- Manage system users and permissions.
- Configure integrations.
- Manage system health.
- Manage operational settings.
- Access administrative logs.

Technical administration does not automatically grant authority to approve family expenses.

---

## 3. Core Functional Modules

### FR-001: Programme Management

The system shall support multiple Giving Circles programme records.

Each programme should contain:
- Programme identifier.
- Programme name.
- Start date.
- End date.
- Currency.
- Status.
- Reporting configuration.
- Approved expense policy version.
- Funding rules configuration.
- Closure information.

Programme status:

- `DRAFT`
- `ACTIVE`
- `CLOSING`
- `CLOSED`

A closed programme must not continue scheduled submission automation.

### FR-002: Family Management

Each family shall have:
- Unique identifier.
- Family name or approved display identifier.
- Programme association.
- Registered family members.
- Contact information.
- WhatsApp association.
- Assigned Charity Partner.
- Funding records.
- Participation status.

Family identity data must be access-controlled.

### FR-003: Member Management

The system shall support multiple registered members per family.

Members shall be used for document-name matching where a submitted document identifies a person.

Name matching must account for spelling differences and OCR uncertainty.

An uncertain match must not automatically result in rejection.

### FR-004: Document Upload

Users shall be able to upload supported documents through WhatsApp.

Supported categories:

1. Invoices.
2. Receipts.
3. Bank statements.
4. Payment transfer evidence, including PayNow proof.
5. Grocery vouchers with serial numbers.

The original uploaded file must be retained.

The platform must support receiving images and documents through WhatsApp.

Supported formats should include:
- JPEG / JPG.
- PNG.
- PDF.

The system shall:
- Download incoming WhatsApp media.
- Preserve the original image or document.
- Store the file in the designated SharePoint document repository.
- Associate the file with the correct family.
- Record the upload date and time.
- Process supported images and documents through the OCR pipeline.
- Retain original files even when extraction fails.

SharePoint must organise documents using an agreed structure based on programme, family and reporting period.

An alternative family-facing upload channel may be introduced later if WhatsApp is insufficient.

### FR-005: Document Collection

Documents must be stored in a draft collection before formal submission.

Users must be able to upload multiple documents throughout a reporting period.

An upload must not automatically close or formally submit the reporting period.

### FR-006: Formal Submission

The system shall support formal submission batches associated with a family and reporting period.

A formal submission must record:
- Family.
- Programme.
- Reporting period.
- Submitted documents.
- Submission timestamp.
- Submitter.
- Submission status.

Once submitted, the submission must enter the validation workflow.

Changes after formal submission must be recorded in the audit trail.

### FR-007: Recurring Expenses

The system shall support recurring expenses.

During Month 1, families may be required to submit initial invoices for recurring bills, including utilities and telecommunications.

Subsequent submissions may require proof of payment.

The precise recurring-document requirements must be configurable and governed by the approved programme rules.

### FR-008: OCR and Document Extraction

The system shall use Azure AI Document Intelligence as the proposed OCR service.

Extracted fields may include:

- Document type.
- Merchant or supplier.
- Document date.
- Billing period.
- Total amount.
- Currency.
- Purchased items.
- Account holder.
- Transaction reference.
- Voucher serial number.
- Payment recipient.
- Payment date.

Each extracted value should have an associated confidence measure where the service provides one.

### FR-009: Expense Validation

The system shall validate expenses against approved programme rules.

Checks include:
- Reporting-period eligibility.
- Allowable-expense classification.
- Family identity where applicable.
- Required supporting evidence.
- Payment evidence where applicable.
- Funding limits.
- Duplicate indicators.

Each check must generate a traceable result.

### FR-010: Payment Evidence Matching

The system shall support associating:
- An invoice with its payment receipt.
- An invoice with a bank statement transaction.
- A purchase with a transfer record.
- A voucher with its serial number and purchase record.

The system must not count the invoice and payment evidence as separate expenditure.

### FR-011: Funding Monitoring

The system shall track:
- Contributions.
- Matched funding.
- Allocations.
- Expenses.
- Validated expenditure.
- Pending expenditure.
- Remaining balance.

The 90% funding rule must remain configurable until its exact interpretation is approved.

### FR-012: Reminders

The system shall generate reminders:
- Seven days before a submission deadline.
- On the submission due date.
- Additional reminders when specifically configured.

Reminder schedules must use the programme's timezone.

A reminder must only be sent once for each scheduled event unless a retry is required because of delivery failure.

### FR-013: Manual Review

The system shall provide a review queue for:
- Low-confidence extraction.
- Unknown expense categories.
- Identity mismatches.
- Missing documents.
- Potential duplicates.
- Funding exceptions.
- Ambiguous policy cases.

Reviewers must be able to record decisions and reasons.

### FR-014: Audit Trail

The system shall record all material business events.

The original source document must remain retrievable.

Each decision must be traceable to its evidence, validation results and policy version.

### FR-015: Reporting

The system shall support programme-level and family-level reports.

Reports should include:
- Funding received.
- Matched funding.
- Allocations.
- Expenditure.
- Remaining balances.
- Submission completion.
- Missing documents.
- Pending reviews.
- Validation outcomes.

### FR-016: Programme Closure

When a programme reaches closure:

1. Scheduled submission automation must be paused.
2. NVPC administrators must be notified.
3. Outstanding submissions and reviews must be identified.
4. Funding and expenditure must be reconciled.
5. Final closure checks must be recorded.
6. Audit records must remain accessible.

Closure must be controlled and auditable.

### FR-017: Monthly GC Member Contribution Tracking

The system shall support recording contributions raised from individual Giving Circles members.

Each contribution record must capture:
- GC member.
- Contribution amount.
- Contribution date.
- Contribution month.
- Associated Giving Circles programme.
- Associated family or funding allocation, where applicable.
- Payment or receipt reference, where available.
- Contribution status.

The system shall aggregate contributions by:
- Individual GC member.
- Month.
- Giving Circles programme.
- Family or funding allocation, where applicable.

The system must distinguish contributions pledged from contributions actually received.

### FR-018: Monthly Expenditure Aggregation

The system shall calculate cumulative expenditure from uploaded and validated receipts.

The system shall aggregate expenditure by:
- Family.
- Reporting month.
- Expense category.
- Giving Circles programme.

The system must distinguish:
- Total expenditure submitted.
- Total expenditure validated.
- Total expenditure requiring review.
- Total accepted expenditure, where applicable.

An invoice and its corresponding payment evidence must not be counted as separate expenses.

### FR-019: Direct SharePoint Excel Workbook Integration

The system shall directly update the existing Giving Circles financial tracking Excel workbook stored in SharePoint.

The existing workbook must remain the operational Excel reporting document used by NVPC.

The system shall:
- Connect to the approved SharePoint site and existing Excel workbook.
- Retrieve and update the designated worksheet or structured Excel Table.
- Populate monthly GC member contribution figures.
- Populate monthly family expenditure figures.
- Calculate or populate the difference between amount raised and total amount spent.
- Populate allowable-expense exception indicators.
- Populate receipt submission and overdue status.
- Record the date and time of successful updates.

Integration requirements:

1. Azure SQL remains the authoritative source of structured financial records.
2. The existing SharePoint workbook must be updated directly. Generating a separate Excel export is not an acceptable replacement.
3. Updates must be idempotent. Reprocessing the same financial data must not create duplicate rows.
4. Use stable record identifiers to determine whether a row should be inserted or updated.
5. Preserve existing workbook structure, formulas, formatting and manually maintained NVPC fields.
6. The system must only modify approved columns and tables.
7. Failures must be logged and support retry.
8. NVPC administrators must be able to identify whether the workbook is synchronised with the latest database records.
9. Changes made by the system must be distinguishable from manual changes.

The exact worksheet names, table names, column mapping and update permissions must be confirmed before integration development.

### FR-020: Monthly Financial Reconciliation Alerts

The system shall compare the total amount raised against total expenditure for each relevant family and month.

The system shall flag cases where expenditure is lower than the amount raised.

The alert should include:
- Family.
- Month.
- Total amount raised.
- Total expenditure.
- Difference.
- Number of receipts received.
- Date of latest qualifying receipt.

The alert is a monitoring exception and must not automatically imply misconduct or expense rejection.

### FR-021: Receipt Inactivity Monitoring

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

---

## 4. Non-Functional Requirements

### Performance

- WhatsApp webhooks must acknowledge incoming events promptly.
- OCR must run asynchronously.
- Long-running tasks must not block API requests.
- The application should support concurrent document submissions.

### Reliability

- Duplicate webhook events must not create duplicate expenses.
- Failed OCR tasks must be recoverable.
- Temporary integration failures must support retry.
- Original documents must not be lost when processing fails.

### Security

- Enforce role-based access control.
- Protect personal and financial information.
- Encrypt data in transit and at rest.
- Store secrets outside source control.
- Restrict document access.
- Record sensitive administrative actions.

### Maintainability

- Use modular application components.
- Separate business rules from external integrations.
- Use database migrations.
- Write automated tests.
- Maintain technical and operational documentation.

### Auditability

- Preserve original evidence.
- Maintain versioned rules.
- Record validation outcomes.
- Record reviewer decisions.
- Maintain traceability between documents, expenses and submissions.

---

## 5. MVP Scope

The first operational MVP should prioritise:

1. Programme and family records.
2. Family and CP onboarding association.
3. WhatsApp webhook integration.
4. Document upload and secure storage.
5. Draft document collection.
6. Formal submission batches.
7. OCR for supported document types.
8. Deterministic validation engine.
9. Basic funding monitoring.
10. Manual review workflow.
11. Deadline reminders.
12. Audit logs.
13. Basic administrative review interface.

RAG, advanced AI classification, predictive analytics and fraud scoring are not prerequisites for the first working MVP.

## 6. Explicitly Out of Scope for Initial MVP

Unless separately approved:

- Autonomous LLM expense approval.
- Predictive financial modelling.
- Advanced fraud detection.
- Fully featured family web portal.
- Fully featured CP web portal.
- Automated bank account access.
- Direct financial transactions.
- Automatic changes to programme policy based on AI recommendations.

