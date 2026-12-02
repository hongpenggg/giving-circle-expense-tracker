# Interfaces and API Specification

## 1. Purpose

Define the initial API boundaries between the WhatsApp interface, backend application, administrative interface and external services.

This is a logical API contract. Exact request and response schemas should be implemented and documented using FastAPI and OpenAPI.

All business operations must be performed through application services.

## 2. API Conventions

Base path:

`/api/v1`

Requirements:
- Use REST conventions for administrative and application resources.
- Use JSON for normal API requests and responses.
- Use consistent error responses.
- Validate all incoming data.
- Enforce authentication and authorisation.
- Use pagination for collection endpoints.
- Use UTC timestamps in API responses.
- Use explicit currency codes.
- Never expose internal secrets or unrestricted document URLs.

Suggested error format:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The submitted information is invalid.",
    "details": [],
    "correlation_id": "example-correlation-id"
  }
}
```

## 3. Health Endpoints

### GET `/health/live`

Purpose:
- Confirm that the application process is running.

### GET `/health/ready`

Purpose:
- Confirm that the application can accept work.
- Check required dependencies according to deployment configuration.

Do not expose credentials or sensitive infrastructure information in health responses.

## 4. WhatsApp Webhook Endpoints

### GET `/webhooks/whatsapp`

Purpose:
- Support WhatsApp webhook verification.

### POST `/webhooks/whatsapp`

Purpose:
- Receive WhatsApp messages and status events.

Requirements:
- Validate the webhook signature where supported.
- Parse the webhook event.
- Identify message events versus status events.
- Check the provider event/message identifier.
- Apply idempotency.
- Persist an event record.
- Queue attachment processing.
- Acknowledge promptly.

Do not execute OCR or lengthy business operations synchronously inside this endpoint.

## 5. Programme API

### POST `/api/v1/programmes`

Create a programme.

### GET `/api/v1/programmes`

List authorised programmes.

### GET `/api/v1/programmes/{programme_id}`

Retrieve programme information.

### PATCH `/api/v1/programmes/{programme_id}`

Update permitted programme configuration.

### POST `/api/v1/programmes/{programme_id}/activate`

Activate a programme.

### POST `/api/v1/programmes/{programme_id}/close`

Start the controlled programme-closure workflow.

Programme closure must not be a direct database status update without the required workflow and audit event.

## 6. Family API

### POST `/api/v1/families`

Create family record.

### GET `/api/v1/families`

List families permitted for the requesting user.

### GET `/api/v1/families/{family_id}`

Retrieve family details.

### PATCH `/api/v1/families/{family_id}`

Update permitted details.

### GET `/api/v1/families/{family_id}/members`

List family members.

### POST `/api/v1/families/{family_id}/members`

Add a family member.

All operations must enforce family and programme access restrictions.

## 7. Document API

### POST `/api/v1/documents`

Register a document through an authorised application flow.

The backend should own the actual storage and metadata creation process.

### GET `/api/v1/documents/{document_id}`

Retrieve document metadata.

### GET `/api/v1/documents/{document_id}/content`

Retrieve document content only after authorisation.

Never return a permanent public storage URL.

### POST `/api/v1/documents/{document_id}/reprocess`

Request controlled reprocessing.

Reprocessing must preserve previous extraction history.

### GET `/api/v1/families/{family_id}/documents`

List documents belonging to an authorised family.

Support filtering by:
- Reporting period.
- Document type.
- Status.
- Submission batch.

## 8. Submission API

### GET `/api/v1/families/{family_id}/submissions`

List formal submissions.

### POST `/api/v1/families/{family_id}/submissions`

Create a formal submission after explicit user confirmation.

### GET `/api/v1/submissions/{submission_id}`

Retrieve submission details.

### POST `/api/v1/submissions/{submission_id}/validate`

Start or request a validation run.

The operation must be idempotent or use an explicit validation-run identifier.

### GET `/api/v1/submissions/{submission_id}/validation-results`

Retrieve individual validation outcomes.

### POST `/api/v1/submissions/{submission_id}/request-information`

Authorised officer requests additional evidence.

## 9. Funding API

### GET `/api/v1/families/{family_id}/funding`

Retrieve authorised funding summary.

Suggested response:

```json
{
  "family_id": "example-family-id",
  "currency": "SGD",
  "contributions_received": "5000.00",
  "matched_funding_received": "5000.00",
  "total_received_funding": "10000.00",
  "approved_allocation": "10000.00",
  "submitted_expenditure": "3000.00",
  "validated_expenditure": "2500.00",
  "accepted_expenditure": null,
  "remaining_allocation": "7500.00",
  "funding_rule_status": "NOT_CONFIGURED"
}
```

The values above are illustrative only.

The final response must reflect the approved funding calculation.

Do not expose unapproved financial interpretations as final programme balances.

## 10. Review API

### GET `/api/v1/review-cases`

List review cases accessible to the requesting reviewer.

### GET `/api/v1/review-cases/{case_id}`

Retrieve review case, evidence and validation history.

### POST `/api/v1/review-cases/{case_id}/assign`

Assign a case to an authorised reviewer.

### POST `/api/v1/review-cases/{case_id}/request-information`

Request additional information.

### POST `/api/v1/review-cases/{case_id}/decisions`

Record an authorised human decision.

The request must contain:
- Decision.
- Reason.
- Relevant evidence references.
- Reviewer identity from the authenticated session.

The system must never trust a client-supplied reviewer identity.

## 11. Audit API

### GET `/api/v1/audit/events`

List audit events available to authorised users.

Support filtering by:
- Programme.
- Family.
- Submission.
- Expense.
- User.
- Date range.
- Event type.

### POST `/api/v1/audit/exports`

Create an authorised audit export request.

### GET `/api/v1/audit/exports/{export_id}`

Retrieve export status and controlled download information.

## 12. WhatsApp Interaction Design

WhatsApp is the primary family interaction channel.

The initial command/intention set should include:

### Upload Receipt

Expected flow:
1. User sends a document.
2. System identifies and validates the sender.
3. System stores the document.
4. System acknowledges receipt.
5. System processes the document asynchronously.

### Balance

Expected flow:
1. Verify sender and family association.
2. Retrieve the authorised family funding summary.
3. Display the permitted balance information.
4. Clearly distinguish submitted, validated and formally accepted expenditure.

Do not expose detailed bank statement information.

### Status

Expected flow:
1. Verify sender and family association.
2. Retrieve the family's reporting-period status.
3. Display outstanding documents and submission status.
4. Display any action required.

### Help

Expected flow:
- Explain supported upload types.
- Explain draft document collection.
- Explain formal submission.
- Explain available commands.
- Provide an escalation path.

### Formal Submission

Expected flow:
1. Identify reporting period.
2. Summarise collected documents.
3. Identify missing required evidence where known.
4. Ask for explicit confirmation.
5. Create the formal submission only after confirmation.

## 13. Notification Principles

Notifications should distinguish:

- Document received.
- Document processing completed.
- Additional information required.
- Formal submission received.
- Submission under review.
- Validation completed.
- Authorised programme decision recorded.
- Submission deadline approaching.
- Submission deadline reached.
- Programme closure notification.

Never send "approved" merely because a document was successfully uploaded or OCR processed.

## 14. API Documentation

FastAPI OpenAPI documentation must be generated from the implemented endpoints.

The agent must:
- Keep request models and response models explicit.
- Document security requirements.
- Document status codes.
- Document validation errors.
- Document pagination.
- Include representative synthetic examples.
- Keep OpenAPI definitions consistent with implementation.

