# Giving Circles Expense Verification & Fund Tracking Platform

> An AI-assisted, WhatsApp-based expense verification and fund tracking platform for the Giving Circles programme.
>
> The platform is designed to help families and Charity Partners (CPs) submit expenditure documents, automate document processing and validation, monitor funding utilisation, and maintain an organised, audit-ready record of programme expenditure.

**Project Status:** Planning / Discovery  
**Proposed Technology:** Python, FastAPI, Microsoft Azure, WhatsApp Cloud API, Azure AI Document Intelligence, Azure SQL, SharePoint Online and Power BI.

---

## 1. Project Overview

### 1.1 Background

The Giving Circles (GC) programme provides financial support to families through contributions and matched funding.

The programme requires families and Charity Partners to submit supporting documents to demonstrate that funds have been used for allowable expenses.

The current process involves collecting, reviewing, verifying and organising expenditure documents. This can create significant administrative work for families, Charity Partners and programme administrators.

This project aims to streamline the process through WhatsApp-based document submission, automated document extraction, deterministic business rules and centralised record management.

### 1.2 Project Objectives

The platform has five primary objectives:

**1. Verify Allowable Expenses**

Ensure expenditure is consistent with the programme's approved allowable-expense catalogue and policy requirements.

**2. Monitor Funding Utilisation**

Track expenditure against:
- Giving Circles contributions.
- Matched funding.
- Family allocations.
- Programme funding limits.
- The programme's 90% expenditure requirement.

**3. Simplify Document Submission**

Allow families to upload receipts and supporting documents through WhatsApp as they incur expenses, without requiring immediate formal submission.

**4. Automate Submission Management**

Provide scheduled reminders, submission tracking, missing-document notifications and status updates.

**5. Maintain Audit-Ready Records**

Store original documents, extracted information, validation results, manual review decisions and audit logs in an organised and retrievable manner.

---

## 2. Target Users

### 2.1 Families

Families receiving Giving Circles support.

Expected capabilities:
- Register through WhatsApp.
- Upload receipts and invoices.
- Submit proof of payment.
- Accumulate documents throughout the reporting period.
- Formally submit documents at the relevant deadline.
- Receive reminders and submission status notifications.
- Request clarification or assistance.

### 2.2 Charity Partners (CPs)

Charity Partners supporting participating families.

Expected capabilities:
- Associate with assigned families.
- Assist with document submissions.
- Upload supporting documents.
- Monitor submission progress.
- Respond to outstanding document requests.
- Help resolve incomplete submissions.

### 2.3 NVPC Officers / Programme Administrators

Programme administrators responsible for oversight and governance.

Expected capabilities:
- Manage family and Charity Partner records.
- Maintain programme allocations and contributions.
- Manage allowable-expense policies.
- Review exceptions and validation failures.
- Record manual decisions and overrides.
- Monitor expenditure and funding utilisation.
- Track submission compliance.
- Generate audit reports and supporting documentation.
- Manage programme closure.

---

## 3. Functional Requirements

### 3.1 Family Registration and Onboarding

The system should support registration and association of:
- Family identification.
- Family members.
- WhatsApp phone numbers.
- Assigned Charity Partners.
- Programme participation.
- Funding allocations.

Phone numbers must be associated with verified family records through a controlled onboarding process.

### 3.2 Document Collection

Families should be able to upload supporting documents through WhatsApp.

A critical workflow requirement is:

**Upload as you go, formally submit at the deadline.**

The platform should therefore distinguish between:
- Documents collected in draft.
- Documents ready for formal submission.
- Documents formally submitted.
- Documents undergoing validation.
- Documents requiring additional information.
- Documents that have completed review.

An upload should not automatically be treated as a formal submission.

### 3.3 Recurring Expense Management

Some recurring expenses require initial documentation during Month 1, such as:
- Utilities.
- Telecommunications.
- Other approved recurring bills.

The system should capture the initial invoices and subsequently request proof of payment at the appropriate reporting intervals.

### 3.4 Submission Cycles

The system should support:
- Scheduled reporting periods, including quarterly submissions.
- One-off or ad-hoc submissions.
- Configurable submission deadlines.
- Reminders seven days before the deadline.
- Reminders on the submission due date.
- Outstanding-document notifications.

Submission schedules should be configurable rather than hardcoded.

### 3.5 Document Validation

Each submission should undergo relevant validation checks:

1. Is the document readable?
2. Is the document date within the permitted reporting period?
3. Does the expenditure relate to an allowable item?
4. Is the expenditure within the applicable funding rules?
5. Does the document identify an eligible family member, where required?
6. Is the required proof of payment available?
7. Is the document potentially duplicated?
8. Is the submitted evidence complete?

Validation outcomes should be recorded individually and made available for audit.

### 3.6 Funding Utilisation

The system should track:
- Contributions received.
- Matched funding received.
- Allocated funding.
- Submitted expenditure.
- Expenditure that has passed validation.
- Expenditure requiring review.
- Remaining available allocation.
- Cumulative funding utilisation.

The programme's 90% expenditure requirement must be implemented as an explicit, configurable business rule.

**Important business decision:** The programme owner must confirm whether the 90% requirement represents a maximum expenditure limit, minimum utilisation target or another form of threshold. The calculation must also define which contributions and matched funds are included, the applicable reporting period, treatment of pending expenses and handling of adjustments.

The system must not assume the interpretation of this requirement.

---

## 4. Document Requirements Matrix

Different document types require different extraction and validation logic.

| Document Type | Information to Extract | Validation |
|---|---|---|
| Invoice | Supplier, invoice date, amount, billing period | Date range and allowable expense |
| Receipt | Merchant, transaction date, amount, purchased items | Allowable expense and duplicate detection |
| Bank Statement | Account holder, transaction date, transaction amount, reference | Family identity and payment matching |
| Transfer / PayNow Proof | Recipient, date, amount, reference | Payment destination and amount matching |
| Grocery Voucher | Voucher serial number, value, date | Voucher validity and duplicate detection |
| Recurring Bill | Supplier, billing period, amount | Initial invoice and subsequent payment evidence |

### Important Document Handling Requirements

- Preserve original uploaded documents.
- Store extracted information separately from the original document.
- Allow multiple documents to be associated with one expense.
- Support matching invoices with subsequent proof of payment.
- Avoid counting an invoice and its corresponding payment receipt as two separate expenses.
- Flag duplicate or potentially duplicated submissions.
- Record OCR confidence and extraction errors.
- Route unreadable, incomplete or ambiguous documents for human review.

---

## 5. Target Solution Architecture

The proposed architecture separates document processing, business-rule validation, policy assistance and administrative reporting.

### 5.1 High-Level Architecture

```mermaid
flowchart TD
    A[Families / Charity Partners] --> B[WhatsApp Cloud API]
    B --> C[FastAPI Webhook Service]
    C --> D[Message Intake and Validation]
    D --> E[Processing Queue]
    E --> F[Document Processing Worker]

    F --> G[Azure AI Document Intelligence]
    G --> H[Extracted Document Data]

    H --> I[Deterministic Rules Engine]
    I --> J[Azure SQL Database]

    F --> K[SharePoint Online]
    K --> J

    I --> L{Validation Outcome}

    L -->|Passes Checks| M[Validation Passed]
    L -->|Incomplete or Ambiguous| N[Manual Review Queue]
    L -->|Fails Checks| O[Exception / Information Required]

    N --> P[NVPC Officer Review]
    P --> J

    M --> Q[WhatsApp Notification]
    O --> Q
    P --> Q

    J --> R[Power BI Dashboard]

    S[Programme Policies] --> T[Azure AI Search]
    T --> U[Azure OpenAI]
    U --> I
    U --> V[Policy Assistance / Explanations]
```

Azure OpenAI and Azure AI Search provide supporting policy interpretation and assistance. They do not replace the deterministic rules engine or authorised human decisions.

### 5.2 Architecture Components

| Component | Technology | Responsibility |
|---|---|---|
| Messaging | WhatsApp Cloud API | Document uploads, notifications and user interaction |
| Backend | Python / FastAPI | Business APIs and webhook handling |
| Asynchronous Processing | Azure Service Bus or equivalent | Reliable document-processing jobs |
| Hosting | Azure App Service | Backend application hosting |
| OCR | Azure AI Document Intelligence | Document extraction |
| Business Rules | Python-based validation service | Deterministic programme-rule validation |
| Database | Azure SQL Database | Structured programme and transaction records |
| Document Repository | SharePoint Online | Original documents and supporting evidence |
| Policy Search | Azure AI Search | Retrieval of approved programme policies |
| AI Layer | Azure OpenAI | Policy assistance and document interpretation |
| Notifications | WhatsApp Cloud API / Power Automate | Reminders and status notifications |
| Reporting | Power BI | Programme reporting and monitoring |
| Monitoring | Azure Application Insights | Application monitoring and diagnostics |
| Secret Management | Azure Key Vault | Secure storage of credentials and API secrets |

The final service configuration should be confirmed during architecture and security review.

---

## 6. AI and Document Intelligence Strategy

### 6.1 Azure AI Document Intelligence

Primary responsibility: read and extract information from uploaded documents.

Expected extracted fields include:

```json
{
  "document_type": "receipt",
  "merchant": "Example Grocery Store",
  "transaction_date": "2026-11-25",
  "amount": 42.30,
  "currency": "SGD",
  "reference": "ABC12345",
  "extraction_confidence": 0.96
}
```

The above is an illustrative output, not a fixed document schema.

Extraction requirements include:
- Document classification.
- Date extraction.
- Amount extraction.
- Merchant and supplier extraction.
- Family-member name extraction where available.
- Voucher serial-number extraction.
- Transaction-reference extraction.
- Confidence assessment.

Different document types should have their own extraction and validation requirements.

### 6.2 Retrieval-Augmented Generation (RAG)

Azure OpenAI and Azure AI Search should support programme-policy retrieval.

**Azure AI Search**

Stores and indexes approved programme knowledge, including:
- Allowable-expense policies.
- Programme guidelines.
- Submission requirements.
- Frequently asked questions.
- Supporting operational procedures.
- Audit requirements.

**Azure SQL**

Remains the authoritative source for structured operational information, including:
- Family profiles.
- Members.
- Contributions.
- Funding allocations.
- Expenditure.
- Submission records.
- Validation results.
- Approval history.

Structured financial information should be retrieved through authorised SQL queries rather than relying on unstructured LLM responses.

**Azure OpenAI**

Can assist with:
- Interpreting ambiguous document descriptions.
- Suggesting expense classifications.
- Retrieving relevant programme policies.
- Explaining validation failures.
- Providing policy guidance to officers.
- Generating summaries for human reviewers.

### 6.3 AI Governance Principle

**AI assists with interpretation. Deterministic rules control financial validation. Humans resolve exceptions.**

The LLM must not independently approve expenses or calculate authoritative funding balances.

AI-generated suggestions must be distinguishable from verified business-rule outcomes.

Where policy interpretation is uncertain, the submission must be routed for human review.

---

## 7. Business Rules and Validation Engine

The rules engine is a core component of the platform.

It should produce consistent, explainable and repeatable validation results.

### 7.1 Validation Checks

| Rule | Description | Expected Outcome |
|---|---|---|
| Document Date | Check date against reporting period | Pass / Review / Fail |
| Allowable Expense | Check against approved expense catalogue | Pass / Review / Fail |
| Family Identity | Match document name against registered family members where required | Pass / Review |
| Payment Evidence | Match invoice with payment evidence | Pass / Review |
| Funding Threshold | Check expenditure against programme funding rules | Pass / Review / Fail |
| Completeness | Check required supporting documents are present | Complete / Incomplete |
| Duplicate Detection | Identify previously submitted documents or expenses | Unique / Review |

### 7.2 Validation Outcomes

Suggested system outcomes:

- `PASS` — All applicable automated checks passed.
- `REVIEW_REQUIRED` — A human decision or clarification is necessary.
- `INCOMPLETE` — Additional documentation is required.
- `FAIL` — A defined programme rule was not satisfied.

Passing automated validation should be distinguished from any formal programme approval or acceptance decision.

The authorised business owner must define which outcomes require officer review.

### 7.3 Manual Review

Manual review should be triggered by:
- Low OCR confidence.
- Unknown or ambiguous merchants.
- Missing family identity information.
- Missing payment evidence.
- Potential duplicate documents.
- Unclear expense classifications.
- Funding threshold exceptions.
- Policy ambiguity.
- Inconsistent extracted information.

Every manual decision should record:
- Reviewer identity.
- Decision.
- Date and time.
- Reason for the decision.
- Supporting evidence.
- Original validation result.
- Applicable policy version.

Manual overrides must be auditable.

---

## 8. End-to-End Workflow

### 8.1 Initial Onboarding

1. Family receives an invitation.
2. Family registers through WhatsApp.
3. System associates the WhatsApp number with a family record.
4. Family-member records are verified.
5. Charity Partner association is established.
6. Funding allocation and programme participation are recorded.
7. Family receives onboarding instructions.

### 8.2 Document Collection

1. Family uploads an invoice, receipt or other supporting document.
2. System confirms receipt.
3. Original file is stored in SharePoint.
4. Document metadata is recorded in Azure SQL.
5. OCR processing extracts relevant information.
6. Document is associated with the correct family.
7. Document is retained in the family's draft collection until formal submission.

### 8.3 Formal Submission

1. System sends a reminder seven days before the submission deadline.
2. Family reviews collected documents.
3. Family formally submits the reporting-period documents.
4. System records the submission timestamp.
5. System checks whether required documents are present.
6. Submission enters the validation workflow.

### 8.4 Automated Validation

1. OCR extraction is completed or retrieved.
2. Document information is normalised.
3. Duplicate detection is performed.
4. Family identity is checked where applicable.
5. Reporting-period dates are validated.
6. Allowable-expense rules are applied.
7. Payment evidence is matched where required.
8. Funding utilisation is calculated.
9. Validation outcomes are recorded.

### 8.5 Review and Notification

If all applicable checks pass:
- Record the validation outcome.
- Update expenditure records.
- Notify the family according to the approved programme process.

If clarification or manual review is needed:
- Create a review case.
- Notify the appropriate officer or Charity Partner.
- Record the reason and supporting evidence.
- Request additional information where necessary.
- Record the final authorised decision.
- Notify the family.

### 8.6 Programme Closure

When Giving Circles closes:
- Notify NVPC administrators.
- Stop scheduled reminders and programme submission automation once closure is confirmed.
- Complete outstanding reviews.
- Reconcile funding and expenditure records.
- Prepare the final audit package.
- Preserve records according to the approved retention policy.

---

## 9. Proposed Database Design

The database should be designed around programme, family, submission, expense, evidence and decision records.

| Entity | Purpose |
|---|---|
| `programmes` | Programme information and lifecycle |
| `families` | Participating family records |
| `family_members` | Registered family members |
| `charity_partners` | Charity Partner information |
| `users` | System user accounts |
| `user_roles` | Access roles and permissions |
| `family_partner_assignments` | Family and Charity Partner associations |
| `contributions` | Giving Circles and matched funding received |
| `allocations` | Funding allocations by family |
| `submission_periods` | Reporting periods and deadlines |
| `submission_batches` | Formal submissions by family and period |
| `documents` | Uploaded document metadata |
| `expenses` | Individual expenditure records |
| `expense_evidence` | Links expenses to invoices, receipts and payment evidence |
| `expense_categories` | Structured expense categories |
| `allowable_expense_rules` | Approved validation rules |
| `policy_versions` | Versioned programme policies |
| `validation_runs` | Individual validation executions |
| `validation_results` | Individual rule outcomes |
| `review_cases` | Exceptions and manual review cases |
| `approvals` | Authorised decisions and overrides |
| `reminders` | Scheduled and sent reminders |
| `audit_logs` | Immutable history of system activities |

### 9.1 Data Design Principles

- Use unique identifiers and appropriate foreign-key relationships.
- Keep document records separate from expense records.
- Allow multiple documents to support one expense.
- Avoid double-counting invoices and corresponding payment evidence.
- Use appropriate decimal precision for financial amounts.
- Preserve the original extracted information.
- Record policy and rule versions used during validation.
- Maintain a complete history of manual decisions and overrides.
- Use database transactions for financial updates.
- Derive balances from authoritative funding and expenditure records rather than relying solely on manually updated totals.

---

## 10. Audit and Governance

Auditability is a fundamental requirement, not an optional feature.

Each expenditure record should be traceable to:

1. Original supporting document.
2. Document classification.
3. OCR-extracted information.
4. Family and reporting period.
5. Related funding allocation.
6. Associated expense record.
7. Applicable policy and rule version.
8. Validation results.
9. Manual review history, where applicable.
10. Final authorised decision.

### 10.1 Audit Log Requirements

The audit log should capture:
- Document uploads.
- Document updates and replacements.
- Submission events.
- OCR processing results.
- Validation executions.
- Rule outcomes.
- Notifications.
- Manual reviews.
- Approval decisions.
- Overrides.
- Programme configuration changes.
- User access to sensitive records where required.

Audit records should be protected against unauthorised alteration or deletion.

### 10.2 Audit Package Export

The platform should eventually support an export containing:
- Family-level expenditure summaries.
- Funding contribution and allocation summaries.
- Original supporting documents.
- OCR extraction results.
- Expense-to-document references.
- Validation results.
- Approval and review history.
- Policy versions.
- Audit logs.

The export should support family-level and programme-level audit retrieval.

---

## 11. Security and Data Protection

The platform will handle personal and financial information, including family details, contact information and bank statements.

Security and data protection requirements must be incorporated from the start.

### 11.1 Authentication and Access Control

- Microsoft Entra ID authentication for authorised administrative users.
- Role-Based Access Control (RBAC).
- Separate access permissions for NVPC officers and Charity Partners.
- Family-to-phone-number association through controlled onboarding.
- Restricted access to family financial documents.
- Administrative access logging.

### 11.2 Data Protection

- Encryption in transit.
- Encryption at rest.
- Secure credential management through Azure Key Vault.
- Restricted SharePoint document permissions.
- Secure API authentication.
- WhatsApp webhook verification.
- Input validation and attachment security checks.
- Regular backup and recovery testing.
- Appropriate data retention and deletion controls.

### 11.3 Privacy and Governance

Before production deployment, confirm:
- Applicable PDPA obligations.
- Data ownership and access responsibilities.
- Approved document retention periods.
- Personal data minimisation requirements.
- Handling of bank statements containing unrelated personal transactions.
- Data access and disclosure procedures.
- Incident response arrangements.
- Third-party AI data-processing arrangements.

The previously suggested seven-year retention period is not a confirmed requirement and must be approved by the relevant Finance and Governance owners.

---

## 12. Reliability and Operational Controls

The platform should be designed to handle failures without losing submitted documents or creating duplicate financial records.

Requirements include:

- Idempotent WhatsApp webhook processing.
- Duplicate message-event protection.
- Durable document-processing queues.
- Automatic retry for transient integration failures.
- Failed-job monitoring and manual recovery.
- Document-processing status tracking.
- WhatsApp delivery-status tracking.
- API error logging.
- Processing-time monitoring.
- Backup and disaster recovery procedures.

The webhook should acknowledge incoming messages promptly, with lengthy OCR and validation tasks performed asynchronously.

---

## 13. Reporting and Dashboard

Power BI will provide programme-level visibility.

### 13.1 Programme Dashboard

Suggested reporting indicators:

| Metric | Description |
|---|---|
| Total Families | Number of participating families |
| Total Contributions | Giving Circles funds received |
| Total Matched Funding | Matching contributions received |
| Total Allocations | Funding allocated to families |
| Total Expenditure | Cumulative expenditure |
| Validated Expenditure | Expenditure passing the required checks |
| Pending Review | Expenditure awaiting manual review |
| Remaining Allocation | Funding remaining |
| Submission Completion | Percentage of submissions completed |
| Outstanding Submissions | Families with outstanding documents |
| Exceptions | Number of validation failures or review cases |

### 13.2 Family-Level Dashboard

Each family record should provide:
- Programme and family information.
- Funding allocation.
- Contributions and matched funding.
- Expenditure summary.
- Remaining balance.
- Submission history.
- Outstanding documents.
- Validation status.
- Manual review status.

### 13.3 Operational Dashboard

Administrators should be able to monitor:
- Upcoming deadlines.
- Overdue submissions.
- Documents awaiting OCR.
- Failed document-processing jobs.
- Pending reviews.
- Incomplete submissions.
- Programme closure status.

---

## 14. Proposed Technology Stack

| Layer | Proposed Technology |
|---|---|
| Messaging | WhatsApp Cloud API |
| Backend Language | Python |
| Backend Framework | FastAPI |
| Application Hosting | Azure App Service |
| Asynchronous Processing | Azure Service Bus or equivalent |
| Database | Azure SQL Database |
| Document Repository | SharePoint Online |
| OCR | Azure AI Document Intelligence |
| Policy Search | Azure AI Search |
| LLM | Azure OpenAI |
| Workflow Automation | Power Automate |
| Reporting | Power BI |
| Authentication | Microsoft Entra ID |
| Secrets | Azure Key Vault |
| Monitoring | Azure Application Insights |

This is the proposed reference stack. Final product selection, service tiers, model deployments and integration configuration remain subject to technical validation and organisational approval.

---

## 15. Implementation Roadmap

The following is an indicative 17-week implementation plan.

| Phase | Timeline | Deliverables |
|---|---|---|
| Phase 0: Discovery and Design | Weeks 1–3 | Business requirements, process flows, rules matrix, document matrix, data model and security requirements |
| Phase 1: Foundation | Weeks 4–6 | WhatsApp integration, FastAPI backend, database and SharePoint repository |
| Phase 2: Document Intelligence | Weeks 7–9 | OCR, document classification, extraction and confidence handling |
| Phase 3: Validation Workflow | Weeks 10–11 | Deterministic rules engine, budget validation, exception handling and notifications |
| Phase 4: Dashboard and Reporting | Weeks 12–13 | Administrative dashboard, Power BI and audit reporting |
| Phase 5: Pilot | Weeks 14–16 | User acceptance testing, pilot deployment, training and refinement |
| Phase 6: Production Release | Week 17 onwards | Security sign-off, operational handover, production deployment and support |

The timeline is indicative and should be revised after detailed requirements, integration dependencies and pilot scope are agreed.

### 15.1 Phase 0: Discovery and Design

Deliverables:
- Confirm business owner and system owner.
- Document the end-to-end workflow.
- Define allowable-expense rules.
- Clarify the 90% funding requirement.
- Define family and Charity Partner permissions.
- Create document requirements matrix.
- Confirm reporting periods and deadlines.
- Agree retention and audit requirements.
- Finalise solution architecture.

Exit criteria:
- Business requirements signed off.
- Business rules approved.
- Document requirements agreed.
- Data and security design reviewed.

### 15.2 Phase 1: Foundation

Deliverables:
- Meta Business Portfolio setup.
- WhatsApp Cloud API integration.
- Dedicated business phone number.
- Webhook deployment.
- Backend API.
- Azure SQL database.
- SharePoint repository.
- Family registration and association.

Exit criteria:
- System can receive and securely store test submissions.
- Family records can be associated with WhatsApp users.

### 15.3 Phase 2: Document Intelligence

Deliverables:
- Azure AI Document Intelligence integration.
- Document classification.
- Data extraction.
- Field normalisation.
- OCR confidence handling.
- Document-to-family association.

Exit criteria:
- Supported document types can be processed.
- Extraction failures can be identified and routed for review.

### 15.4 Phase 3: Validation Workflow

Deliverables:
- Allowable-expense rules engine.
- Reporting-period validation.
- Family identity checks.
- Funding utilisation calculations.
- Payment evidence matching.
- Duplicate-document detection.
- Manual review workflow.
- Automated notifications.

Exit criteria:
- Validation outcomes are deterministic, explainable and recorded.
- Exceptions can be reviewed and resolved.

### 15.5 Phase 4: Dashboard and Reporting

Deliverables:
- Administrative dashboard.
- Family expenditure reporting.
- Funding utilisation monitoring.
- Outstanding submission monitoring.
- Audit export capability.

Exit criteria:
- Administrators can monitor the programme and retrieve supporting records.

### 15.6 Phase 5: Pilot

Deliverables:
- Pilot rollout.
- Family and Charity Partner onboarding.
- NVPC officer training.
- Real-world document testing.
- OCR accuracy assessment.
- Validation accuracy assessment.
- User feedback.
- Workflow improvements.

Exit criteria:
- Pilot acceptance criteria achieved.
- Critical defects resolved.
- Governance and security approval obtained.

### 15.7 Phase 6: Production Release

Deliverables:
- Production deployment.
- Operational documentation.
- Support procedures.
- Monitoring and alerting.
- Backup and recovery verification.
- User handover.

---

## 16. Testing Strategy

### 16.1 Unit Testing

Test:
- API endpoints.
- Business-rule calculations.
- Funding utilisation.
- Allowable-expense validation.
- Document classification logic.
- Duplicate detection.
- Submission status transitions.

### 16.2 Integration Testing

Test:
- WhatsApp Cloud API.
- Azure AI Document Intelligence.
- Azure SQL.
- SharePoint.
- Azure OpenAI.
- Azure AI Search.
- Power Automate.
- Power BI.

### 16.3 Business Scenario Testing

Test scenarios should include:

- Valid receipt.
- Receipt dated outside the reporting period.
- Non-allowable expenditure.
- Missing receipt information.
- Incorrect family name.
- Unknown merchant.
- Duplicate receipt.
- Invoice without proof of payment.
- Bank statement with unrelated transactions.
- Grocery voucher with duplicate serial number.
- Funding utilisation approaching and exceeding the approved threshold.
- Multiple documents supporting the same expense.
- Incomplete formal submission.
- Late submission.
- Programme closure with outstanding reviews.

### 16.4 User Acceptance Testing

Participants:
- NVPC Officers.
- Charity Partners.
- Selected families.

Testing should cover the complete process from initial registration through document collection, formal submission, validation, manual review and audit retrieval.

---

## 17. Pilot Success Metrics

The following are initial target suggestions, not approved production acceptance criteria.

| Metric | Indicative Target |
|---|---|
| OCR Field Extraction Accuracy | Greater than 90% |
| Validation Agreement with Human Review | Greater than 95% |
| Submission Completion Rate | Greater than 85% |
| Administrative Processing Time Reduction | Greater than 70% |
| Family Adoption Rate | Greater than 80% |
| Audit Document Retrieval Time | Less than 5 minutes |

Metrics should be measured against representative documents and actual pilot workflows.

OCR accuracy should be measured by document type and individual extracted fields, rather than relying on one overall accuracy score.

Validation agreement should be assessed against an independently reviewed sample of cases, including exceptions and ambiguous documents.

---

## 18. Pre-Implementation Checklist

### Business and Governance

- [ ] Business owner identified.
- [ ] System owner identified.
- [ ] Programme approval workflow documented.
- [ ] Authoritative allowable-expense catalogue approved.
- [ ] 90% funding requirement clearly defined.
- [ ] Family master data prepared.
- [ ] Family-member information prepared.
- [ ] Charity Partner master data prepared.
- [ ] Reporting periods and deadlines agreed.
- [ ] Recurring expense requirements documented.
- [ ] Ad-hoc submission requirements defined.
- [ ] Manual review responsibilities agreed.
- [ ] Audit retention requirements approved.
- [ ] Privacy and security requirements reviewed.

### WhatsApp and Meta

- [ ] Meta Business Portfolio created.
- [ ] Business verification documents prepared.
- [ ] Dedicated business phone number obtained.
- [ ] WhatsApp Cloud API configured.
- [ ] Access permissions configured.
- [ ] Permanent access token securely managed.
- [ ] Webhook deployed and verified.
- [ ] Notification templates prepared.

### Azure Infrastructure

- [ ] Azure subscription and resource group prepared.
- [ ] Azure App Service configured.
- [ ] Azure SQL deployed.
- [ ] SharePoint repository configured.
- [ ] Azure AI Document Intelligence deployed.
- [ ] Azure AI Search configured.
- [ ] Azure OpenAI access approved and configured.
- [ ] Azure Key Vault configured.
- [ ] Application Insights configured.
- [ ] Backup and recovery procedures established.

### Development and Testing

- [ ] Database schema implemented.
- [ ] Family onboarding implemented.
- [ ] Document upload workflow implemented.
- [ ] Draft and formal submission states implemented.
- [ ] OCR integration tested.
- [ ] Business rules engine tested.
- [ ] Manual review workflow tested.
- [ ] Duplicate detection tested.
- [ ] Payment evidence matching tested.
- [ ] Notifications tested.
- [ ] Dashboard implemented.
- [ ] Audit export tested.
- [ ] User acceptance testing completed.
- [ ] Security review completed.
- [ ] Pilot sign-off obtained.

---

## 19. Key Design Decisions to Resolve

The following decisions should be completed during Discovery before financial validation logic is finalised.

| Area | Decision Required |
|---|---|
| 90% Threshold | Is 90% a maximum, minimum target or another control? |
| Funding Base | Are GC contributions and matched funding both included in the calculation? |
| Expense Recognition | Does expenditure count when submitted, validated or formally accepted? |
| Recurring Expenses | Which recurring bills require initial invoices and subsequent proof of payment? |
| Identity Matching | Which documents require family-member name verification? |
| Payment Matching | What constitutes sufficient proof of payment? |
| Allowable Expenses | Who approves and maintains the expense catalogue? |
| Manual Review | Which exceptions require NVPC intervention? |
| Programme Closure | Who authorises closure and pauses automation? |
| Retention | What are the approved retention and deletion periods? |
| User Access | What information can families, Charity Partners and officers access? |
| Notifications | Which events require WhatsApp notifications, and which require officer escalation? |

These decisions should be documented, approved and version-controlled.

---

## 20. Future Enhancements

Potential future capabilities include:

- Advanced duplicate receipt detection.
- Grocery voucher serial-number verification.
- Invoice and payment reconciliation.
- Family self-service dashboard.
- Charity Partner portal.
- Multi-language WhatsApp interactions.
- Advanced expenditure anomaly detection.
- Improved audit package generation.
- Automated programme closure reporting.
- Predictive funding utilisation monitoring.

These enhancements should be prioritised based on pilot feedback and operational requirements.

---

## 21. Repository and Development Status

### Current Project Status

**Planning / Discovery**

The current repository serves as the project documentation and solution-design baseline.

The architecture, requirements and implementation plan described in this README represent proposed capabilities. They should not be interpreted as confirmation that all components have already been developed or deployed.

Implementation instructions, source code, environment configuration and deployment procedures will be added as the application is developed.

### Suggested Repository Structure

The following is a proposed structure for the implementation:

```text
giving-circle-expense-tracker/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── app/
│   ├── api/
│   │   ├── webhooks/
│   │   └── routes/
│   │
│   ├── services/
│   │   ├── whatsapp/
│   │   ├── document_intelligence/
│   │   ├── validation/
│   │   ├── funding/
│   │   ├── notifications/
│   │   └── audit/
│   │
│   ├── ai/
│   │   ├── rag/
│   │   └── policy_assistance/
│   │
│   ├── database/
│   ├── models/
│   ├── schemas/
│   └── config/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── scenarios/
│
├── migrations/
├── infrastructure/
├── scripts/
├── docs/
│   ├── architecture/
│   ├── business_rules/
│   ├── data_model/
│   └── operations/
│
└── requirements.txt
```

This structure is illustrative and can be adapted as development progresses.

---

## 22. Project Principles

The following principles should guide all implementation decisions:

1. **Business rules before AI:** Financial validation must be based on approved, deterministic rules.
2. **Human oversight:** Ambiguous cases and exceptions must be routed to authorised reviewers.
3. **Auditability by design:** Every important action and decision must be traceable.
4. **Document integrity:** Original supporting documents must be preserved.
5. **Data security:** Family and financial information must only be accessible to authorised users.
6. **Operational simplicity:** WhatsApp should make document collection straightforward for families and Charity Partners.
7. **Reliable automation:** Failed integrations and processing tasks must be recoverable without data loss or duplicate financial entries.
8. **Policy governance:** Every validation decision must be linked to the applicable approved policy and rule version.

---

## 23. License

This project is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.

---

*Giving Circles Expense Verification & Fund Tracking Platform — Project Roadmap and Solution Design.*
