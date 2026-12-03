# Solution Architecture

## 1. Architecture Objectives

The solution must provide:

- Secure document collection.
- Reliable asynchronous processing.
- Accurate OCR extraction.
- Deterministic expense validation.
- Controlled manual review.
- Funding utilisation monitoring.
- Audit-ready records.
- Integration with Microsoft Azure and WhatsApp.

The architecture must support incremental implementation and mock-based development.

## 2. Proposed Technology Stack

| Layer | Technology |
|---|---|
| Backend | Python / FastAPI |
| ORM | SQLAlchemy |
| Migrations | Alembic |
| Database | Azure SQL Database |
| Messaging | WhatsApp Cloud API |
| OCR | Azure AI Document Intelligence |
| Repository | SharePoint Online |
| Search | Azure AI Search |
| LLM | Provider abstraction; vendor to be confirmed |
| Hosting | Azure App Service |
| Queue | Azure Service Bus |
| Secrets | Azure Key Vault |
| Monitoring | Azure Application Insights |
| Reporting | Power BI |

Power Automate may be used for selected administrative processes, but the platform must have one authoritative owner for reminder scheduling and delivery.

Do not create competing reminder schedulers.

## 3. Logical Components

### 3.1 API Layer

Responsibilities:
- HTTP endpoints.
- Webhook handling.
- Request validation.
- Authentication.
- Authorisation.
- Response formatting.

The API layer must not contain business rules.

### 3.2 Application Services

Responsibilities:
- User onboarding.
- Document intake.
- Submission management.
- Validation orchestration.
- Funding calculations.
- Manual review.
- Notifications.
- Programme closure.

### 3.3 Domain Layer

Responsibilities:
- Business entities.
- Business rules.
- State transitions.
- Validation results.
- Funding calculations.
- Eligibility decisions.

This layer must be independent of WhatsApp, Azure and SharePoint SDKs.

### 3.4 Infrastructure Layer

Responsibilities:
- Azure SQL persistence.
- SharePoint integration.
- WhatsApp API integration.
- Document Intelligence integration.
- Queue processing.
- Search and LLM integration.
- Notifications.

### 3.5 Background Workers

Use background workers for:
- OCR.
- Document classification.
- Document matching.
- Validation runs.
- Notifications.
- Reminder scheduling.
- Reporting exports.

Do not perform lengthy OCR processing inside the WhatsApp webhook request.

## 4. Processing Architecture

Incoming documents follow this sequence:

```text
WhatsApp
   |
   v
FastAPI Webhook
   |
   v
Webhook Verification
   |
   v
Idempotency Check
   |
   v
Document Download
   |
   v
Secure Document Storage
   |
   v
Azure SQL Metadata Record
   |
   v
Background Queue
   |
   v
Document Intelligence
   |
   v
Extraction Normalisation
   |
   v
Business Rules Engine
   |
   +-------------------------+
   |                         |
   v                         v
Validation Passed       Manual Review
   |                         |
   +------------+------------+
                |
                v
          Result Recording
                |
                v
         User Notification
                |
                v
         Audit Trail
```

## 5. Integration Boundaries

Each external dependency must have a service abstraction.

Recommended interfaces:

### WhatsAppProvider
- Verify webhook.
- Receive event.
- Download attachment.
- Send message.
- Send approved template.
- Retrieve delivery status.

### DocumentRepositoryProvider
- Upload document.
- Retrieve document metadata.
- Retrieve document content for authorised processing.
- Create controlled access references.
- Record document version information.

### DocumentIntelligenceProvider
- Classify document.
- Extract document fields.
- Retrieve processing result.

### PolicySearchProvider
- Search approved policies.
- Retrieve relevant policy passages.
- Return source references.

### LLMProvider
- Interpret ambiguous text.
- Suggest expense categories.
- Summarise evidence.
- Explain relevant policies.

LLM responses must be advisory only.

### NotificationProvider
- Send notifications.
- Track notification status.
- Handle retry.

### QueueProvider
- Submit jobs.
- Retrieve jobs.
- Acknowledge completion.
- Handle failures.

All providers must have mock implementations.

## 6. Data Flow and Authority

Azure SQL is the authoritative source for structured business information.

SharePoint Online is the proposed document repository for original supporting files.

Azure AI Search is the semantic policy-retrieval layer.

The LLM must not become the authoritative source for:
- Funding balances.
- Family identity.
- Submission status.
- Expense eligibility.
- Approved policy versions.
- Validation results.

These must come from structured records and approved rules.

## 7. Error Handling

Handle:
- Webhook verification failures.
- Duplicate messages.
- Attachment download failures.
- Unsupported file types.
- OCR service failures.
- Queue failures.
- Database errors.
- SharePoint errors.
- WhatsApp delivery failures.
- Invalid configuration.

Use:
- Structured logging.
- Correlation IDs.
- Retry with limits.
- Dead-letter handling.
- Manual recovery.
- Processing status tracking.

Never return a successful processing result when the operation has only been queued.

## 8. Local Development

Local development must not require production Azure credentials.

Provide:
- `.env.example`.
- Mock WhatsApp provider.
- Mock OCR provider.
- Mock document repository.
- Mock LLM provider.
- Local database configuration.
- Seed data containing synthetic records only.
- Test fixtures for supported document categories.

Development configuration must be separated from production configuration.

## 9. AI and RAG Architecture

RAG is a supporting capability, not the approval engine.

The RAG layer should:
1. Retrieve relevant approved policy passages.
2. Include document and policy identifiers.
3. Include policy version and effective date.
4. Generate an explanatory response.
5. Retain references to retrieved material.

Do not use RAG results as a substitute for deterministic validation.

Do not index private family financial information in a general policy-search index.

Any future retrieval of family-specific data must enforce strict authorisation and data isolation.

## 10. Architecture Decision Requirements

The following decisions remain open:
- LLM provider.
- Production deployment topology.
- Administrative frontend framework.
- SharePoint authentication method.
- Queue implementation and service tier.
- Power Automate versus backend scheduler ownership.
- Detailed operational and recovery requirements.

Record decisions in `docs/OPEN_DECISIONS.md` and update this document when they are approved.

## 11. Image Storage: WhatsApp Image and Document Support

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

