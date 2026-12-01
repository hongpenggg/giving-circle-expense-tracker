# Giving Circles Expense Verification & Fund Tracking Platform

> AI-powered WhatsApp-based expenditure verification system for the Giving Circles programme.
>
> This platform enables families and charity partners to submit expenditure documents through WhatsApp, automatically verifies submissions against programme rules and allocated budgets, stores supporting documents for audit purposes, and assists NVPC officers with review and approval workflows.

---

# Problem Statement

Giving Circles currently requires manual collection, review, tracking, and verification of expenditure documents submitted by families and Charity Partners (CPs).

The existing process faces several challenges:

- High administrative effort for families and CPs
- Manual verification of submitted expenses
- Difficulty tracking cumulative expenditure against allocated funding
- Delayed follow-up on missing submissions
- Lack of centralized audit trail
- Time-consuming preparation for audits and compliance checks
- Risk of inconsistent approval decisions

The goal of this project is to automate as much of the verification workflow as possible while maintaining strong governance and auditability.

---

# Project Objectives

## Primary Objectives

### 1. Verify Allowable Expenses

Validate whether submitted expenses fall within approved expenditure categories.

Examples:

- Utilities
- Telecommunications
- Groceries
- Education
- Medical expenses

Examples of non-allowable items:

- Alcohol
- Tobacco
- Gambling
- Luxury goods
- Discretionary entertainment

---

### 2. Monitor Budget Usage

Track expenditure against:

- Allocated family budget
- GC contributions
- Matching funds
- Programme limits

System should automatically determine:

```text
Remaining Budget
=
Allocated Amount
-
Approved Expenditure
```

---

### 3. Automate Submission Management

Provide:

- Deadline reminders
- Submission tracking
- Status updates
- Follow-up notifications

---

### 4. Create Audit-Ready Records

Store:

- Receipts
- Invoices
- Bank statements
- Approval history
- Officer review logs

All records must be easily retrievable during:

- Internal audits
- Finance reviews
- External compliance checks

---

# Target User Groups

## Families

Families receiving Giving Circles support.

Capabilities:

- Register
- Upload receipts
- Upload invoices
- Submit proof of payment
- Check remaining balance
- View submission status

---

## Charity Partners (CPs)

Capabilities:

- View assigned families
- Upload supporting documents
- Monitor family compliance
- Respond to document requests

---

## NVPC Officers

Capabilities:

- Review approvals
- Override decisions
- Manage programme rules
- Track budget utilization
- Generate audit reports

---

# High-Level Architecture

```text
                         ┌─────────────────────┐
                         │     WhatsApp        │
                         │    Cloud API        │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │   Webhook Service   │
                         │     (FastAPI)       │
                         └──────────┬──────────┘
                                    │
             ┌──────────────────────┼──────────────────────┐
             │                      │                      │
             ▼                      ▼                      ▼

     ┌──────────────┐      ┌──────────────┐      ┌──────────────┐
     │ OCR Service  │      │ RAG Service  │      │ Rules Engine │
     └──────┬───────┘      └──────┬───────┘      └──────┬───────┘
            │                     │                     │
            └─────────────┬───────┴─────────────┬───────┘
                          │                     │
                          ▼                     ▼

              ┌─────────────────────┐
              │     Azure SQL       │
              └─────────────────────┘

                          │

                          ▼

              ┌─────────────────────┐
              │     SharePoint      │
              │ Document Repository │
              └─────────────────────┘

                          │

                          ▼

                Power BI Dashboard
```

---

# Core Components

## 1. WhatsApp Cloud API

Primary user interface.

Users interact entirely through WhatsApp.

Examples:

```text
Upload Receipt

Balance

Status

Help
```

### Features

- Message handling
- File uploads
- Template notifications
- Automated reminders
- Approval responses

---

## 2. OCR Engine

Technology:

- Azure AI Document Intelligence

Supported documents:

- Receipts
- Invoices
- Bank Statements
- Grocery Vouchers
- PayNow Proofs

### Extracted Data

```json
{
  "merchant": "NTUC",
  "amount": 42.30,
  "date": "2026-11-25",
  "reference": "ABC12345"
}
```

---

## 3. Retrieval-Augmented Generation (RAG)

The AI layer does not rely solely on the LLM.

Instead, it retrieves data from programme knowledge bases.

### Structured Retrieval

Source:

Azure SQL

Contains:

- Family profiles
- Budgets
- Expenditure history
- Approval records

---

### Semantic Retrieval

Source:

Azure AI Search

Contains:

- Programme policies
- Allowed expenditure rules
- FAQ content
- Audit requirements
- Approval guidelines

---

### LLM Layer

Purpose:

- Classification
- Eligibility assessment
- Approval recommendation

Not used as final approver during Pilot.

---

## 4. Approval Engine

Responsible for determining:

### Automatic Approval

Conditions:

- Valid receipt
- Recognized merchant
- Valid expenditure date
- Allowable category
- Available budget

Result:

```text
APPROVED
```

---

### Manual Review

Conditions:

- OCR confidence below threshold
- Unknown merchant
- Budget exceeded
- Missing information
- Potential policy violation

Result:

```text
REVIEW REQUIRED
```

---

## 5. Document Repository

Storage:

- SharePoint Online

Stores:

- Original files
- Approval records
- Audit artifacts

Required retention:

```text
7 years
```

(Subject to Finance and Governance confirmation.)

---

# Workflow

## Initial Onboarding

### Step 1

Family receives invitation.

### Step 2

Family registers via WhatsApp.

### Step 3

System validates:

- Family ID
- Phone number
- CP assignment

### Step 4

Family profile activated.

---

## Monthly Submission Flow

### Step 1

Reminder sent.

```text
Please submit your November expenditure documents.
```

### Step 2

Family uploads document.

### Step 3

OCR extracts fields.

### Step 4

Approval engine evaluates:

- Expense category
- Date
- Budget
- Family eligibility

### Step 5

Decision generated.

### Step 6

If approved:

```text
Thank you.
Your submission has been approved.
```

### Step 7

Database updated.

### Step 8

Audit logs generated.

---

# Planned Database Schema

## families

| Column | Description |
|----------|-------------|
| family_id | Unique family identifier |
| family_name | Registered family |
| allocation | Budget allocation |
| spent | Total approved expenditure |
| balance | Remaining allocation |

---

## members

| Column | Description |
|----------|-------------|
| member_id | Member identifier |
| family_id | Related family |
| name | Registered family member |

---

## expenses

| Column | Description |
|----------|-------------|
| expense_id | Expense identifier |
| family_id | Linked family |
| amount | Expense value |
| category | Classification |
| status | Approval state |

---

## documents

| Column | Description |
|----------|-------------|
| document_id | Unique document |
| file_url | Storage reference |
| extracted_text | OCR output |

---

## approvals

| Column | Description |
|----------|-------------|
| approval_id | Approval record |
| officer | Reviewing officer |
| outcome | Approved / Rejected |
| timestamp | Review timestamp |

---

## audit_logs

Stores all system actions.

Examples:

- Uploads
- Decisions
- Overrides
- Rule matches

---

# Technology Stack

## Messaging

- WhatsApp Cloud API

---

## Backend

- Python
- FastAPI

---

## Hosting

- Azure App Service

---

## Database

- Azure SQL Database

---

## Object Storage

- SharePoint Online

---

## OCR

- Azure AI Document Intelligence

---

## Vector Search

- Azure AI Search

---

## AI Model

Recommended:

- Claude Sonnet 5.5

Optional:

- Claude Opus 5.5

---

## Dashboards

- Power BI

---

## Monitoring

- Azure Application Insights

---

# Security Requirements

## Authentication

- NVPC Officers via Microsoft Entra ID
- Role-Based Access Control (RBAC)

---

## Data Protection

- Encryption at rest
- Encryption in transit
- Audit logging

---

## PDPA Compliance

Personal data handled:

- Family details
- Contact information
- Financial records
- Bank statements

All access must be logged.

---

# WhatsApp Cloud API Setup

## Prerequisites

### Meta Business Portfolio

Required before registration.

### Business Verification Documents

Prepare:

- UEN
- Registered Address
- Organization Details
- Website

### Dedicated Business Number

Recommended:

```text
Separate number for Giving Circles
```

---

## Permissions

Required:

```text
business_management
whatsapp_business_management
whatsapp_business_messaging
```

---

## Webhooks

Required webhook events:

```text
messages
message_status
delivery
read
```

---

# Cost Estimates

## Monthly Cost (Pilot)

Assumptions:

- 50 families
- 200 documents/month

| Component | Cost (SGD/month) |
|------------|------------------|
| WhatsApp | 20 - 50 |
| Azure Hosting | 20 - 60 |
| Azure SQL | 15 - 40 |
| OCR | 5 - 20 |
| LLM Usage | 5 - 10 |
| Storage | 5 - 10 |
| Total | 70 - 190 |

---

## Monthly Cost (Production)

Assumptions:

- 300 families
- 1,800 documents/month

| Component | Cost (SGD/month) |
|------------|------------------|
| WhatsApp | 150 - 400 |
| Hosting | 100 - 250 |
| Azure SQL | 80 - 300 |
| OCR | 30 - 100 |
| LLM Usage | 20 - 50 |
| Storage | 10 - 30 |
| Total | 390 - 1,130 |

---

# Implementation Roadmap

## Phase 0 – Discovery (Weeks 1-2)

### Deliverables

- Business requirements
- Approval workflow
- Data model
- Security review
- Policy digitization

### Exit Criteria

- Approval matrix finalized
- Allowed expenses catalog approved

---

## Phase 1 – Foundation (Weeks 3-5)

### Deliverables

- WhatsApp integration
- Backend API
- Azure SQL deployment
- SharePoint configuration

### Exit Criteria

- Able to receive and store submissions

---

## Phase 2 – OCR & Classification (Weeks 6-7)

### Deliverables

- OCR extraction
- Merchant classification
- Data normalization

### Exit Criteria

- Receipt processing operational

---

## Phase 3 – RAG & Approval Engine (Weeks 8-9)

### Deliverables

- AI Search
- LLM integration
- Rules Engine

### Exit Criteria

- Automated approval recommendations available

---

## Phase 4 – Dashboard & Reporting (Weeks 10-11)

### Deliverables

- Officer portal
- Approval queue
- Power BI dashboards

### Exit Criteria

- Real-time reporting available

---

## Phase 5 – Pilot (Weeks 12-15)

### Deliverables

- Pilot rollout
- User training
- Monitoring

### Success Metrics

- OCR Accuracy > 90%
- Approval Accuracy > 95%
- Family Adoption > 80%

---

## Phase 6 – Production Rollout (Weeks 16-17)

### Deliverables

- Production launch
- Documentation
- Support procedures

### Exit Criteria

- Go-live completed

---

# Testing Strategy

## Unit Testing

Coverage:

- API endpoints
- Rule validation
- Budget calculations

Target:

```text
80%+ coverage
```

---

## Integration Testing

Validate:

- WhatsApp
- OCR
- SQL
- SharePoint
- RAG

---

## User Acceptance Testing

Participants:

- NVPC Officers
- Charity Partners
- Selected Families

---

## Pilot Evaluation

Measure:

- Approval accuracy
- OCR extraction accuracy
- Processing speed
- User satisfaction

---

# Success Metrics

| Metric | Target |
|----------|----------|
| OCR Accuracy | >90% |
| Approval Accuracy | >95% |
| Submission Completion Rate | >85% |
| Processing Time Reduction | >70% |
| Adoption Rate | >80% |
| Audit Retrieval Time | <5 minutes |

---

# Future Enhancements

## Phase 2

- Duplicate receipt detection
- Voucher serial number verification
- Advanced fraud detection

---

## Phase 3

- Charity Partner Portal
- Family self-service dashboard
- Multi-language capability

---

## Phase 4

- Predictive budget monitoring
- Risk scoring
- Automated audit package generation

---

# Project Status

🚧 In Planning / Discovery

Current focus:

- Business requirements finalization
- Governance approval
- Architecture validation
- Pilot preparation

---
