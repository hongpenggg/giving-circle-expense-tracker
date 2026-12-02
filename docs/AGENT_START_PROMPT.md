# Initial Development Assignment — Giving Circles Expense Tracker

You are starting work on the Giving Circles Expense Verification & Fund Tracking Platform.

The repository contains the product specification, business workflows, business rules, architecture, data model, security requirements, testing requirements and implementation plan.

Your first responsibility is to understand the project before writing application code.

## Instructions

### 1. Read the Project Documentation

Read:
- `AGENTS.md`
- `README.md`
- All documents under `docs/`

Pay particular attention to:
- Business rules.
- The 90% funding threshold.
- Document collection versus formal submission.
- Payment evidence matching.
- Manual review.
- Programme closure.
- Security and privacy.

### 2. Inspect the Repository

Identify:
- Existing files.
- Git status.
- Existing dependencies.
- Existing application code, if any.
- Configuration.
- Available test infrastructure.

Do not assume that previous architecture proposals have already been implemented.

### 3. Identify Blockers

Review `docs/OPEN_DECISIONS.md`.

Identify which decisions block implementation and which tasks can proceed independently.

Do not invent financial rules or formal approval authority.

### 4. Propose the Initial Architecture

Confirm the proposed:
- Python/FastAPI backend.
- Modular application structure.
- SQLAlchemy database layer.
- Alembic migrations.
- Azure integration interfaces.
- Background processing architecture.
- Test architecture.

Identify any conflicts between the existing repository and the specification.

### 5. Implement Phase 0 Only

Implement the repository and development foundation.

Expected deliverables:

1. Python application structure.
2. FastAPI application entry point.
3. Health and readiness endpoints.
4. Configuration management.
5. Environment-variable configuration.
6. `.env.example`.
7. Dependency management.
8. SQLAlchemy database setup.
9. Alembic migration setup.
10. Logging configuration.
11. Error-handling foundation.
12. Pytest configuration.
13. Basic automated tests.
14. Linting and formatting configuration.
15. Updated development instructions.

Use mock integrations where necessary.

Do not connect to live WhatsApp, Azure, SharePoint or LLM services during Phase 0.

Do not insert actual family or financial data.

### 6. Expected Repository Structure

Use a modular structure similar to:

```text
app/
├── main.py
├── api/
│   ├── health.py
│   └── routes/
├── core/
│   ├── config.py
│   ├── logging.py
│   └── errors.py
├── domain/
├── application/
├── infrastructure/
│   ├── database/
│   └── providers/
├── models/
├── schemas/
└── services/

tests/
├── unit/
└── integration/

docs/
infrastructure/
scripts/
```

Adapt this structure when technically justified, but preserve clear separation between domain logic, application services and infrastructure integrations.

### 7. Testing

Before reporting completion:
- Run the application locally.
- Run all available tests.
- Check application startup.
- Check health endpoint.
- Check readiness endpoint.
- Check database connectivity using the configured development environment.
- Verify migrations.
- Run formatting and linting.

Report actual results.

### 8. Final Report

When Phase 0 is complete, report:

1. Architecture implemented.
2. Repository structure.
3. Files created.
4. Dependencies added.
5. Environment variables required.
6. Database setup instructions.
7. Tests executed and results.
8. Outstanding technical decisions.
9. Any deviations from the project specification.
10. Recommended next implementation task.

Do not start Phase 1 automatically in the same unreviewed change.

Wait for review of Phase 0 and then proceed incrementally.

**Primary objective:** Establish a clean, testable and secure engineering foundation before implementing Giving Circles business functionality.