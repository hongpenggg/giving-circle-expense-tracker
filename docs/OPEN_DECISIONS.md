# Open Decisions and Assumptions

## Giving Circles Expense Tracker

**Purpose:** Maintain a controlled list of unresolved programme, technical, security and operational decisions.

The coding agent must not silently resolve these decisions.

Each decision must eventually have:
- Decision ID.
- Description.
- Options.
- Impact.
- Decision owner.
- Status.
- Final decision.
- Date confirmed.

Statuses:
- `OPEN`
- `IN_DISCUSSION`
- `APPROVED`
- `REJECTED`
- `DEFERRED`

---

## 1. Business Decisions

### DEC-001 — Interpretation of the 90% Funding Threshold

**Status:** OPEN  
**Priority:** BLOCKING

The programme requires expenditure monitoring against a 90% threshold.

Confirm:
- Is 90% a maximum expenditure limit?
- Is it a minimum expenditure target?
- Is it measured against GC contributions only?
- Does it include matched funding?
- Does it apply to received funds or allocated funds?
- Does expenditure count at submission, validation or final acceptance?
- Is the threshold calculated per family or across the programme?
- How are refunds and adjustments handled?

**Implementation restriction:** Do not hardcode a financial decision based on an assumed interpretation.

### DEC-002 — Formal Approval Authority

**Status:** OPEN  
**Priority:** BLOCKING

Confirm the relationship between:
- Automated validation.
- NVPC review.
- Charity Partner responsibilities.
- Formal programme approval.
- Programme closure checks.

The system must distinguish automated validation from human-authorised acceptance.

### DEC-003 — Approved Allowable-Expense Catalogue

**Status:** OPEN  
**Priority:** BLOCKING

Confirm:
- Complete list of allowable expenses.
- Non-allowable expenses.
- Conditional categories.
- Evidence requirements.
- Exception rules.
- Responsible policy owner.
- Policy versioning process.

Illustrative README examples are not an approved catalogue.

### DEC-004 — Document Requirements

**Status:** OPEN

Confirm the complete document matrix for:
- Recurring expenses.
- Receipts.
- Invoices.
- Bank statements.
- PayNow or transfer evidence.
- Grocery vouchers.
- Other ad-hoc expenses.

Confirm which combinations are mandatory.

### DEC-005 — Family Identity Matching

**Status:** OPEN

Confirm:
- Which document types require name matching.
- Acceptable alternative account-holder arrangements.
- Treatment of abbreviations and spelling differences.
- Which exceptions require officer review.

### DEC-006 — Submission Schedule

**Status:** OPEN

The programme material mentions:
- Month 1 recurring bills.
- Subsequent submissions every three months and/or ad hoc.
- Reminders seven days before the deadline.
- Reminders on the due date.

Confirm exact reporting periods, dates and deadlines.

### DEC-007 — Programme Closure

**Status:** OPEN

Confirm:
- Who can initiate closure.
- Who authorises closure.
- How outstanding submissions are handled.
- Whether reminders stop immediately or after a final deadline.
- Who completes final reconciliation.
- When records become read-only.

### DEC-008 — Document Retention

**Status:** OPEN

The existing README mentions seven years, subject to Finance and Governance confirmation.

Confirm the approved retention and deletion policy.

---

## 2. Technical Decisions

### DEC-009 — LLM Provider

**Status:** OPEN  
**Priority:** HIGH

The existing README identifies Claude models, whereas the initial architecture proposal identifies Azure OpenAI.

Confirm:
- Approved LLM provider.
- Approved model.
- Azure deployment requirements.
- Data-processing and privacy requirements.
- Cost and usage constraints.
- Model access permissions.

Until confirmed, the application should use an LLM provider abstraction and mock implementation.

### DEC-010 — Administrative Frontend

**Status:** OPEN

Confirm whether the administrative interface should use:
- A Python-based web frontend.
- React or another JavaScript framework.
- Microsoft Power Apps.
- Another approved platform.

The manual review workflow requires an accessible administrative interface.

### DEC-011 — SharePoint Integration

**Status:** OPEN

Confirm:
- SharePoint site.
- Document library.
- Authentication mechanism.
- Folder structure.
- Metadata requirements.
- Access permissions.
- File versioning.
- Retention and deletion configuration.

### DEC-012 — Reminder Scheduler

**Status:** OPEN

Confirm whether scheduling is owned by:
- Backend scheduler and queue.
- Azure Functions.
- Power Automate.
- Another approved service.

There must be one authoritative scheduler to avoid duplicate notifications.

### DEC-013 — Deployment and Environments

**Status:** OPEN

Confirm:
- Development environment.
- Testing environment.
- Production environment.
- Azure subscription and resource group.
- Network restrictions.
- CI/CD approach.
- Backup requirements.
- Disaster recovery requirements.

### DEC-014 — Authentication

**Status:** OPEN

Confirm:
- NVPC identity provider.
- CP authentication approach.
- Family identity verification.
- WhatsApp phone-number association.
- Invitation expiry.
- Account recovery.

### DEC-015 — Document Access and Malware Scanning

**Status:** OPEN

Confirm approved file-size limits, file types, scanning controls and document access methods.

---

## 3. Operational Decisions

### DEC-016 — Pilot Size and Scope

**Status:** OPEN

Confirm:
- Number of families.
- Number of Charity Partners.
- Expected monthly document volume.
- Pilot duration.
- Supported document types.
- UAT participants.

### DEC-017 — Success Metrics

**Status:** OPEN

Confirm targets for:
- OCR accuracy.
- Validation agreement.
- Processing-time reduction.
- Family adoption.
- Submission completion.
- Audit retrieval.

### DEC-018 — Human Review SLA

**Status:** OPEN

Confirm:
- Reviewer responsibilities.
- Review turnaround expectations.
- Escalation paths.
- Outstanding-information handling.

---

## 4. Agent Instructions

The coding agent may implement components that do not depend on unresolved decisions.

For unresolved decisions:

1. Record the impact.
2. Identify affected features.
3. Implement a configurable or mock abstraction where practical.
4. Avoid unsafe defaults.
5. Do not claim the feature is production-ready.
6. Request a decision when implementation is blocked.

The agent must update this document when a decision is confirmed.

