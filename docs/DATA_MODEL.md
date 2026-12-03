# Data Model Specification

## 1. Design Principles

The database must represent programme funding, families, submissions, expenses, evidence and validation history separately.

Do not implement the entire application using a single family table with embedded expense and document fields.

Use relational entities, explicit foreign keys and database constraints.

Use:
- UUID or another consistent unique identifier strategy.
- Decimal numeric fields for money.
- ISO currency codes.
- UTC timestamps.
- Explicit status fields.
- Created and updated timestamps.
- Soft deletion only where appropriate and approved.

Financial and audit records must not be silently deleted.

## 2. Core Entities

### 2.1 programmes

Purpose: Store Giving Circles programme information.

Suggested fields:
- `id`
- `programme_code`
- `name`
- `description`
- `start_date`
- `end_date`
- `currency`
- `status`
- `timezone`
- `created_at`
- `updated_at`
- `gc_members`

### 2.2 families

Purpose: Store participating family records.

Fields:
- `id`
- `external_reference`
- `display_name`
- `programme_id`
- `status`
- `created_at`
- `updated_at`

### 2.3 family_members

Purpose: Record eligible family members.

Fields:
- `id`
- `family_id`
- `name`
- `relationship` (optional)
- `status`
- `created_at`
- `updated_at`

### 2.4 users

Purpose: Application users.

Fields:
- `id`
- `display_name`
- `phone_number`
- `email`
- `identity_provider_id`
- `status`
- `created_at`
- `updated_at`

Do not store authentication passwords if authentication is delegated to an identity provider.

### 2.5 user_roles

Purpose: Assign system roles.

Fields:
- `id`
- `user_id`
- `role`
- `programme_id` (nullable where global access is authorised)
- `created_at`

Suggested roles:
- `FAMILY`
- `CHARITY_PARTNER`
- `NVPC_OFFICER`
- `SYSTEM_ADMIN`

### 2.6 charity_partners

Purpose: Store approved Charity Partner records.

Fields:
- `id`
- `name`
- `organisation_reference`
- `status`
- `created_at`
- `updated_at`

### 2.7 family_partner_assignments

Fields:
- `id`
- `family_id`
- `charity_partner_id`
- `effective_from`
- `effective_to`
- `status`

### 2.8 contributions

Purpose: Track received funding.

Fields:
- `id`
- `programme_id`
- `family_id`
- `contribution_type`
- `contribution_received_date`
- `amount`
- `currency`
- `received_date`
- `reference`
- `status`
- `created_at`
- `gc_member_id`

Contribution types must distinguish GC contributions and matched funding.

### 2.9 allocations

Purpose: Track funds allocated to a family.

Fields:
- `id`
- `programme_id`
- `family_id`
- `allocated_amount`
- `currency`
- `effective_from`
- `effective_to`
- `status`
- `created_at`

### 2.10 submission_periods

Fields:
- `id`
- `programme_id`
- `period_name`
- `period_start`
- `period_end`
- `submission_deadline`
- `period_type`
- `status`
- `created_at`

Support regular and ad-hoc reporting periods.

### 2.11 submission_batches

Fields:
- `id`
- `family_id`
- `programme_id`
- `submission_period_id`
- `submitted_by_user_id`
- `submitted_at`
- `status`
- `created_at`
- `updated_at`

### 2.12 documents

Purpose: Track original uploaded files.

Fields:
- `id`
- `family_id`
- `programme_id`
- `uploaded_by_user_id`
- `submission_batch_id` (nullable before formal submission)
- `document_type`
- `original_filename`
- `mime_type`
- `file_size`
- `checksum`
- `repository_provider`
- `repository_reference`
- `message_provider_id`
- `received_at`
- `status`
- `created_at`

Do not store a publicly accessible file URL.

### 2.13 document_extractions

Purpose: Store OCR output separately from the original document.

Fields:
- `id`
- `document_id`
- `provider`
- `model_or_api_version`
- `raw_extraction_reference`
- `normalised_data`
- `confidence_data`
- `processing_status`
- `processed_at`
- `created_at`

Retain previous extraction attempts where material.

### 2.14 expenses

Purpose: Represent the actual expenditure.

Fields:
- `id`
- `family_id`
- `programme_id`
- `submission_period_id`
- `merchant`
- `expense_date`
- `billing_period_start`
- `billing_period_end`
- `amount`
- `currency`
- `expense_category_id`
- `description`
- `status`
- `created_at`
- `updated_at`

The same expense may be supported by multiple documents.

### 2.15 expense_evidence

Purpose: Link expenses to supporting documents.

Fields:
- `id`
- `expense_id`
- `document_id`
- `evidence_type`
- `matching_status`
- `matching_confidence`
- `created_at`

### 2.16 expense_categories

Fields:
- `id`
- `category_code`
- `name`
- `description`
- `status`
- `created_at`
- `updated_at`

### 2.17 allowable_expense_rules

Fields:
- `id`
- `category_id`
- `rule_code`
- `rule_version`
- `description`
- `effective_from`
- `effective_to`
- `configuration`
- `approval_status`
- `created_at`

### 2.18 validation_runs

Fields:
- `id`
- `submission_batch_id`
- `run_number`
- `rule_set_version`
- `overall_outcome`
- `started_at`
- `completed_at`
- `created_at`

### 2.19 validation_results

Fields:
- `id`
- `validation_run_id`
- `expense_id` (nullable)
- `document_id` (nullable)
- `rule_code`
- `rule_version`
- `outcome`
- `explanation`
- `input_reference`
- `created_at`

### 2.20 review_cases

Fields:
- `id`
- `family_id`
- `submission_batch_id`
- `expense_id`
- `review_reason`
- `status`
- `assigned_to`
- `opened_at`
- `resolved_at`
- `created_at`

### 2.21 approvals

Purpose: Record authorised human decisions.

Fields:
- `id`
- `review_case_id`
- `decision`
- `decision_reason`
- `reviewer_user_id`
- `policy_version`
- `decided_at`
- `created_at`

### 2.22 reminders

Fields:
- `id`
- `family_id`
- `submission_period_id`
- `reminder_type`
- `scheduled_at`
- `sent_at`
- `delivery_status`
- `provider_message_id`
- `created_at`
- `monitoring_alerts`

### 2.23 audit_logs

Fields:
- `id`
- `actor_user_id`
- `actor_type`
- `action`
- `entity_type`
- `entity_id`
- `previous_state`
- `new_state`
- `reason`
- `correlation_id`
- `created_at`
- `excel_sync_records`

Audit logs must be protected against unauthorised modification.

## 3. Key Relationships

- One programme has many families.
- One family has many family members.
- One family can have multiple contributions.
- One family can have multiple allocations.
- One family can have many submission periods.
- One submission batch contains many documents.
- One document can have multiple extraction attempts.
- One expense can have multiple supporting documents.
- One submission can contain multiple expenses.
- One validation run has multiple validation results.
- One review case may have multiple review events.
- One human decision references an authorised reviewer.
- One family can have many reminders.

## 4. Financial Data Requirements

Money must use fixed-precision decimal storage.

Recommended SQL precision:

`DECIMAL(19,4)`

Currency must be stored separately.

Do not store derived balances as the sole authoritative financial record.

Balances must be derived from authoritative contribution, allocation and expenditure records.

Any cached balance must be recalculable.

## 5. Database Integrity

Use:
- Foreign-key constraints.
- Unique constraints where appropriate.
- Transactional updates.
- Indexes for family, programme and date queries.
- Controlled status transitions.
- Migration scripts.
- Referential integrity.

WhatsApp provider message IDs should have suitable uniqueness protection to prevent duplicate processing.

Document checksums should support duplicate detection while allowing legitimate resubmission scenarios to be reviewed.

## 6. Implementation Notes

This is a logical data model, not a requirement to create every table immediately.

Implement entities incrementally in the order required by the implementation plan.

The agent must update this document when implementation introduces an approved schema change.

