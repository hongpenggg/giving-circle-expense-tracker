# Implementation Plan

## Giving Circles Expense Tracker

## 1. Implementation Strategy

Build the platform incrementally.

Do not begin with advanced AI or RAG.

The priority order is:

1. Foundation.
2. Family and programme data.
3. Document collection.
4. OCR processing.
5. Formal submissions.
6. Business rules.
7. Funding monitoring.
8. Manual review.
9. Notifications.
10. Audit and reporting.
11. AI assistance.

Each phase must produce testable functionality.

## Phase 0 — Repository and Development Foundation

Objectives:
- Establish project structure.
- Configure Python environment.
- Configure FastAPI.
- Configure dependency management.
- Configure linting and formatting.
- Configure automated tests.
- Configure local development settings.
- Create `.env.example`.
- Create database connection layer.
- Configure Alembic.
- Add health-check endpoint.

Exit criteria:
- Application runs locally.
- Automated test suite runs.
- Database migrations work.
- No production credentials are required.

## Phase 1 — Core Domain and Database

Implement:
- Programmes.
- Families.
- Family members.
- Users.
- Roles.
- Charity Partners.
- Funding contributions.
- Allocations.
- Submission periods.

Exit criteria:
- Core records can be created and queried.
- Referential integrity is enforced.
- Role permissions are tested.
- Database migrations are versioned.

## Phase 2 — WhatsApp Integration and Document Intake

Implement:
- Webhook verification.
- Incoming message handling.
- Sender association.
- Attachment retrieval.
- File validation.
- Document metadata.
- Secure document storage.
- Draft document collection.
- Duplicate webhook protection.
- Upload acknowledgement.

Initially use mock WhatsApp and repository providers.

Exit criteria:
- A synthetic test document can be received and stored.
- Duplicate events do not create duplicate document records.
- Unauthorised users cannot upload against unrelated families.

## Phase 3 — OCR and Extraction

Implement:
- Document processing queue.
- Document classification.
- OCR provider interface.
- Azure AI Document Intelligence adapter.
- Extracted-field normalisation.
- Extraction confidence.
- Processing history.
- Failure handling.

Exit criteria:
- Supported test documents are processed.
- Extraction failures can be recovered.
- Original documents remain preserved.

## Phase 4 — Formal Submission Management

Implement:
- Submission periods.
- Draft collections.
- Submission batches.
- Submission confirmation.
- Submission status management.
- Required-document checks.
- Ad-hoc submission support.

Exit criteria:
- Uploading a document does not automatically submit it.
- Formal submission generates an auditable batch.
- Missing evidence is identifiable.

## Phase 5 — Deterministic Business Rules

Implement:
- Date validation.
- Allowable-expense validation.
- Family identity matching.
- Evidence completeness checks.
- Payment evidence matching.
- Duplicate expense detection.
- Rule versioning.
- Validation history.

Exit criteria:
- Each rule is independently tested.
- Validation is reproducible.
- Manual review can be triggered.

## Phase 6 — Funding Monitoring

Implement:
- Contribution tracking.
- Matched funding tracking.
- Allocation tracking.
- Expenditure aggregation.
- Remaining allocation.
- Funding utilisation metrics.

Implement the 90% rule only after the programme owner approves its precise definition.

Exit criteria:
- Funding metrics reconcile against source records.
- No duplicate expenditure is counted.
- All calculations are tested.

## Phase 7 — Manual Review and Administration

Implement:
- Review queue.
- Case assignment.
- Evidence display.
- Reviewer comments.
- Document requests.
- Authorised decisions.
- Override controls.
- Audit history.

Exit criteria:
- Officers can process exceptions.
- Every decision records a reason and reviewer.
- Automated validation history is preserved.

## Phase 8 — Notifications and Reminders

Implement:
- Seven-day reminders.
- Due-date reminders.
- Submission acknowledgements.
- Missing-document notifications.
- Review notifications.
- Programme closure notifications.
- Notification logs.

Exit criteria:
- Reminder events are idempotent.
- Closed programmes do not receive routine reminders.
- Delivery failures are visible.

## Phase 9 — Reporting and Audit

Implement:
- Programme summaries.
- Family summaries.
- Funding utilisation reports.
- Outstanding submission reports.
- Validation reports.
- Audit export.
- Reporting data views.

Exit criteria:
- An administrator can trace expenditure to original supporting evidence and decisions.

## Phase 10 — AI and RAG

Only after core workflows are working:

Implement:
- Approved policy indexing.
- Azure AI Search integration.
- Configured LLM provider.
- Policy retrieval.
- Explanatory summaries.
- Classification recommendations.

Exit criteria:
- AI responses cite approved policy sources.
- AI recommendations are recorded as suggestions.
- LLM output cannot bypass business rules.

## Phase 11 — Pilot and Production Readiness

Implement and complete:
- UAT.
- OCR accuracy assessment.
- Validation accuracy assessment.
- Security testing.
- Backup testing.
- Operational documentation.
- Monitoring and alerting.
- Production configuration.
- Deployment procedures.

Production release requires explicit business and technical sign-off.

## 2. Development Priority

Prioritise the following work:

**P0 — Foundation and correctness**
- Database.
- Family records.
- Document intake.
- Document storage.
- Submission states.
- Audit logging.

**P1 — Core automation**
- OCR.
- Business rules.
- Funding calculations.
- Manual review.

**P2 — Operational efficiency**
- Reminders.
- Administrative interface.
- Dashboards.
- Audit exports.

**P3 — AI enhancements**
- RAG.
- LLM assistance.
- Advanced classification.

## 3. Agent Working Method

For each task:
1. Identify the relevant requirement.
2. Identify the dependencies.
3. Implement one complete vertical slice.
4. Write tests.
5. Update documentation.
6. Report results.
7. Identify blockers.

Do not attempt to build all phases in one unreviewed change.

