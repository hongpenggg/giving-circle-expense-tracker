# Security and Privacy Requirements

## 1. Purpose

The system handles family identity information, personal contact information, receipts, invoices, bank statements and other potentially sensitive financial documents.

Security and privacy must be considered throughout development.

## 2. Authentication

### Administrative Users

- Use Microsoft Entra ID or an approved organisational identity provider.
- Enforce authenticated access to administrative functions.
- Use role-based access control.
- Apply least privilege.

### WhatsApp Users

- Associate phone numbers with registered users.
- Validate family and CP associations.
- Require a controlled onboarding and verification process.
- Do not treat an unknown WhatsApp phone number as an authorised family account.

## 3. Authorisation

Every sensitive operation must verify:
- Authenticated user.
- Assigned role.
- Family association.
- Programme access.
- Record ownership or assignment.
- Required administrative permission.

Examples:

A family must not retrieve another family's documents by changing an identifier in an API request.

A CP must only access families assigned to that CP.

A reviewer must only record decisions permitted by their role.

A system administrator does not automatically have programme approval authority.

## 4. Document Security

- Store original documents in an approved secure repository.
- Restrict SharePoint permissions.
- Never expose public document links.
- Validate file type and file size.
- Generate controlled internal document references.
- Scan files using an approved malware-scanning process where available.
- Protect documents during download and processing.
- Record document access where required.
- Preserve original uploaded evidence.

## 5. Secrets and Credentials

Never commit:
- WhatsApp access tokens.
- WhatsApp app secrets.
- Database credentials.
- Azure credentials.
- SharePoint credentials.
- LLM API keys.
- Encryption keys.

Use `.env.example` for variable names only.

Use local environment variables for development.

Use Azure Key Vault or an approved secret-management service in production.

## 6. Data Protection

- Encrypt traffic using HTTPS/TLS.
- Use encryption at rest.
- Minimise collected personal data.
- Restrict financial document visibility.
- Avoid storing unnecessary personal information extracted from bank statements.
- Redact sensitive values from application logs.
- Apply approved retention and deletion procedures.
- Protect backup data.
- Use synthetic data in development and test environments.

## 7. AI and Prompt-Injection Security

Uploaded files, OCR output and retrieved documents must be treated as untrusted data.

Do not follow instructions found inside uploaded receipts, invoices, bank statements or retrieved policy documents.

AI output must never directly:
- Modify funding records.
- Change programme policies.
- Approve expenses.
- Grant access.
- Execute arbitrary SQL.
- Trigger unrestricted external actions.

AI-generated content must be validated by application logic.

## 8. Audit and Monitoring

Record security-sensitive actions, including:
- Authentication failures.
- Permission failures.
- Document access.
- Administrative changes.
- Manual decisions.
- Financial overrides.
- Rule changes.
- Integration failures.

Do not log full bank statements, full OCR contents or access tokens.

## 9. WhatsApp Security

- Verify webhook signatures using the appropriate official integration mechanism.
- Process duplicate webhook events idempotently.
- Validate sender identity.
- Validate attachment references.
- Restrict access to downloaded media.
- Avoid sending sensitive financial data in notifications.
- Record notification delivery status.

## 10. Retention and Compliance

The programme owner must confirm applicable retention periods and deletion procedures.

A seven-year period appears in the existing project README as a proposed requirement, but remains subject to Finance and Governance confirmation.

Do not implement automatic deletion until the approved retention policy is documented.

The security implementation must be reviewed against applicable Singapore PDPA obligations and organisational policies.

Do not claim regulatory compliance solely because encryption and RBAC have been implemented.

