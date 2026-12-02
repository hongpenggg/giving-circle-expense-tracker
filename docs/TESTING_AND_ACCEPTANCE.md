# Testing and Acceptance Criteria

## 1. Testing Philosophy

The system processes financial and personal information.

Testing must prioritise correctness, repeatability, data integrity and access control.

Every important business rule must have automated tests.

Tests must use synthetic data and mock integrations unless a dedicated integration environment has been approved.

## 2. Unit Testing

Test the following components independently:

- Family association.
- Submission-period calculations.
- Document-date validation.
- Expense classification.
- Family-member name matching.
- Payment evidence matching.
- Duplicate detection.
- Funding calculations.
- 90% threshold configuration.
- State transitions.
- Reminder scheduling.
- Role-based permission checks.
- Audit record generation.

Every financial calculation must include boundary-value tests.

## 3. Document Processing Tests

Test:
- Valid receipt.
- Valid invoice.
- Bank statement.
- Payment transfer proof.
- Grocery voucher.
- Unsupported document.
- Corrupted file.
- Unreadable image.
- Rotated document.
- Missing date.
- Missing amount.
- Multiple amounts on one document.
- Incorrect currency.
- OCR timeout.
- OCR provider failure.
- Duplicate document.

Verify that a failed OCR operation never deletes the original document.

## 4. Business Scenario Tests

### Scenario 1: Valid Receipt

Given:
- A registered family.
- An active programme.
- A receipt within the reporting period.
- An item in the approved allowable-expense catalogue.
- Complete required evidence.

When:
- The expense is submitted.

Then:
- OCR information is recorded.
- Applicable validation rules run.
- Each rule result is stored.
- The overall outcome is calculated correctly.

### Scenario 2: Out-of-Period Document

Given:
- A document dated outside the reporting period.

When:
- Validation is run.

Then:
- The date rule returns `FAIL`.
- The result is recorded.
- The expense is not silently accepted.

### Scenario 3: Non-Allowable Expense

Given:
- An item that does not satisfy the approved allowable-expense rules.

When:
- Validation is run.

Then:
- The category rule returns the appropriate result.
- The policy version is recorded.
- The case is handled according to the approved workflow.

### Scenario 4: Family Name Mismatch

Given:
- A document containing a name not matching registered family members.

When:
- Identity validation runs.

Then:
- The case is routed for review unless an approved exception applies.

### Scenario 5: Invoice and Payment Receipt

Given:
- An invoice for an expense.
- A receipt or transfer document proving payment of that invoice.

When:
- Both documents are uploaded.

Then:
- Both documents can be linked to one expense.
- The financial amount is counted only once.

### Scenario 6: Duplicate Receipt

Given:
- The same receipt uploaded twice.

When:
- The second upload is processed.

Then:
- The duplicate is detected.
- The original evidence remains preserved.
- Duplicate handling follows the approved policy.

### Scenario 7: Missing Payment Evidence

Given:
- An invoice that requires subsequent proof of payment.
- No matching payment evidence.

When:
- Validation is run.

Then:
- The evidence completeness rule identifies the missing proof.
- An additional-document request can be created.

### Scenario 8: Funding Threshold

Given:
- Family funding data.
- Expenditure records.
- An approved 90% threshold configuration.

When:
- Funding validation is executed.

Then:
- The calculation uses the approved formula.
- The output is traceable.
- Boundary cases are correct.

No test may assume a threshold interpretation that has not been approved.

### Scenario 9: Draft Upload

Given:
- A family uploads a receipt without formally submitting the reporting period.

When:
- OCR completes.

Then:
- The document is stored and processed.
- It remains in the draft collection.
- A formal submission batch is not created automatically.

### Scenario 10: Formal Submission

Given:
- A family has several collected documents.

When:
- The user confirms formal submission.

Then:
- One submission batch is created.
- Documents are associated with the batch.
- Submitter and timestamp are recorded.
- Submission validation is initiated.

### Scenario 11: Programme Closure

Given:
- A programme is marked for closure.

When:
- The closure process begins.

Then:
- Scheduled programme automation pauses.
- NVPC administrators are notified.
- Outstanding records are identified.
- Historic data remains accessible.

## 5. Integration Testing

Use mocked integration providers for default automated tests.

Test:
- WhatsApp inbound webhook.
- WhatsApp duplicate event handling.
- Attachment retrieval.
- WhatsApp outbound message.
- Document Intelligence request and response.
- SharePoint upload.
- Azure SQL persistence.
- Queue processing.
- Notification scheduling.
- Application Insights logging.

Live integrations require an explicitly configured integration environment.

## 6. Security Testing

Test:
- Unauthenticated API access.
- Family accessing another family's documents.
- CP accessing an unassigned family.
- Unauthorised officer actions.
- Insecure document URL access.
- Invalid webhook signatures.
- Malicious file uploads.
- Duplicate webhook events.
- Sensitive-data leakage through logs.
- Secrets accidentally exposed in API responses.

## 7. State Transition Testing

Test all permitted and prohibited transitions.

Examples:
- A draft submission can become submitted.
- A submitted batch can become validating.
- A completed validation can require review.
- A resolved review case cannot silently revert to open.
- A closed programme cannot generate routine reminders.

The backend must reject invalid transitions.

## 8. Audit Testing

For every material action, verify:
- Audit event exists.
- Correct actor is recorded.
- Correct entity is referenced.
- Timestamp exists.
- Before and after state are accurate where applicable.
- Relevant business rule version is recorded.
- Sensitive data is not unnecessarily duplicated in the audit log.

## 9. Code Quality

Target:
- Automated unit tests.
- Automated integration tests.
- Linting.
- Formatting.
- Static analysis.
- Type checking.
- Database migration verification.

The project may adopt an 80% unit-test coverage target, but coverage percentage must not replace meaningful business scenario testing.

## 10. Pilot Acceptance Criteria

The following targets are proposed for pilot measurement and require business-owner approval.

| Metric | Indicative Target |
|---|---|
| OCR field extraction accuracy | Greater than 90% |
| Validation agreement with human review | Greater than 95% |
| Submission completion rate | Greater than 85% |
| Administrative processing-time reduction | Greater than 70% |
| Family adoption | Greater than 80% |
| Audit retrieval time | Less than 5 minutes |

Measure OCR accuracy by document type and field.

Measure validation agreement using an independently reviewed sample of cases.

Do not count automatic pass rates as approval accuracy.

## 11. Definition of Acceptance

A feature is accepted only when:
- Requirements are satisfied.
- Relevant automated tests pass.
- Access controls are verified.
- Business rules are documented.
- Audit records are generated.
- Errors are recoverable.
- User-facing behaviour is clear.
- No known critical security defects remain.

