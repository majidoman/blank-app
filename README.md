# Esaal

Esaal is planned as a bilingual Arabic/English financial documents SaaS for invoices, quotations, cash receipts, analytics, and team workflows.

## Current repository status

This repository currently contains a minimal Streamlit starter app. It does not yet include the planned FastAPI backend or React/Vite frontend.

Current runnable entry point:

```bash
streamlit run streamlit_app.py
```

## Current local setup

1. Install the current requirements:

   ```bash
   pip install -r requirements.txt
   ```

2. Run the current Streamlit app:

   ```bash
   streamlit run streamlit_app.py
   ```

3. Open the app on Streamlit's default port, `8501`.

## Planned Esaal stack

Backend:

- FastAPI
- SQLAlchemy 2
- Alembic
- PostgreSQL for SaaS deployments
- SQLite only for local development or prototypes
- Redis for OTP, sessions, and rate-limit state
- APScheduler or Celery Beat for recurring document jobs
- Secure HttpOnly cookie sessions
- Passkeys/WebAuthn for strong authentication

Frontend:

- React 18
- TypeScript
- Vite
- Tailwind CSS
- TanStack Query
- React Hook Form
- Zod
- i18next
- React Router
- Recharts
- Playwright tests

## Planned product scope

Core modules:

- Invoice management
- Quotation management
- Cash receipt management
- Client database
- Products and services catalog
- Team roles and permission overrides
- Approval workflows
- Recurring document templates
- Analytics dashboard
- CSV, JSON, PDF, and future Excel exports
- Audit logs
- AI-assisted document parsing with human review
- Email delivery
- WhatsApp document delivery and inbound parsing, not login
- Full Arabic/English and RTL support

## Security baseline

Esaal's authentication and authorization baseline is documented in [SECURITY_BASELINE.md](SECURITY_BASELINE.md).

High-level security decisions:

- Email OTP is the default login method.
- No passwords.
- No SMS OTP.
- No WhatsApp login.
- Passkeys/WebAuthn are the strong authentication layer.
- Admins must use passkeys.
- Sensitive actions require passkey step-up verification.
- Sessions use secure HttpOnly cookies, not `localStorage` JWTs.
- CSRF protection is required for cookie-based authentication.
- Tenant isolation and object-level authorization are required on every object and ID-based endpoint.
