# Esaal Security Baseline

Esaal is a bilingual Arabic/English financial documents SaaS. Security decisions should assume sensitive business, customer, tax, payment, and audit data.

This baseline uses the following standards as product targets:

- NIST SP 800-63-4 for digital identity guidance.
- OWASP ASVS 5.0.0 for application security verification.
- OWASP API Security guidance, especially broken object-level authorization prevention.

## Authentication model

### Default login: email OTP

Use email OTP as the default login method.

Rules:

- Do not use passwords.
- Do not use SMS OTP.
- Do not use WhatsApp for login.
- Send a 6 to 8 digit code by email.
- Set OTP TTL to 5 minutes.
- Allow only one active code per email.
- Store only hashed OTP values.
- Delete the OTP after successful verification.
- Limit verification attempts to 5 per OTP.
- Add cooldown after repeated failures.
- Rate limit by email, IP address, device, and organization.
- Always return the same request response: `If this email exists, we sent a code.`
- Never reveal whether an email exists.
- Send an alert email after login from a new device.
- Require re-verification before changing an email address.

### Strong login: passkeys and WebAuthn

Passkeys should be available from day one, even while email OTP remains the main path.

Recommended rollout:

- Email OTP for first login.
- User adds a passkey after login.
- Admins must add a passkey.
- Managers should add a passkey.
- Accountants may start with email OTP.
- Sensitive actions require passkey step-up verification.

Passkeys protect Esaal from phishing, credential stuffing, and reusable-secret attacks because there is no password to steal.

Passkey protection is required for:

- Admin login.
- Inviting users.
- Changing permissions.
- Exporting reports.
- Deleting documents.
- Changing bank details.
- Approving invoices.
- Changing organization settings.

Audit logs must not be disabled.

## Recommended MVP authentication flow

1. User enters email.
2. Backend normalizes the email address.
3. Backend creates a hashed OTP.
4. Backend sends the OTP by email.
5. User submits the OTP.
6. Backend verifies hash, TTL, attempts, and risk signals.
7. Backend creates a secure session cookie.
8. User lands on the dashboard.
9. Admin users are prompted to create a passkey.
10. Admin-only actions require passkey step-up.

## Session security

Do not store JWTs in `localStorage`.

Use:

- HttpOnly cookies.
- `Secure` cookie flag.
- `SameSite=Lax` or `SameSite=Strict`.
- Short-lived access tokens, ideally 10 to 15 minutes.
- Rotating refresh tokens.
- Refresh token reuse detection.
- Logout from all devices.
- Idle timeout.
- Absolute session timeout.
- User-visible session list page.

Sessions should be invalidated after logout and after high-risk account changes.

## CSRF and frontend security

Because Esaal uses cookies instead of `localStorage` JWTs, all state-changing endpoints need CSRF protection.

Use:

- Signed double-submit CSRF tokens bound to the authenticated session.
- Origin checks.
- Referer checks.
- No state-changing `GET` endpoints.
- Content Security Policy.
- Strict CORS allowlist.
- XSS-safe rendering.
- No raw HTML injection.

## Access control model

Base roles are useful but not sufficient. Esaal should use layered authorization:

- RBAC for base roles.
- Permission overrides per user.
- Organization-level tenant isolation.
- Object-level authorization on every document and ID-based endpoint.
- Field-level permissions for sensitive data.
- Approval rules based on amount.
- Maker-checker approval for sensitive actions.

Example authorization rules:

- Accountant creates invoice.
- Manager approves invoices above OMR 500.
- Admin changes permissions.
- No user approves their own high-value document.
- No endpoint trusts frontend role checks.

Every endpoint that accepts an object ID must verify that the authenticated user belongs to the organization and has permission to access that exact object.

## High-risk actions requiring step-up verification

Require passkey step-up for:

- Inviting or removing a user.
- Changing roles or permission overrides.
- Exporting reports.
- Deleting, voiding, or restoring documents.
- Changing bank details.
- Approving high-value invoices.
- Changing organization settings.
- Changing email address.
- Disabling or rotating API keys.

## Database and architecture targets

SQLite is acceptable only for local development and prototypes.

For serious SaaS deployments, use:

- PostgreSQL.
- Alembic migrations.
- Redis for rate limits and OTP state.
- Background worker for email and reports.
- Object storage for attachments.
- Daily backups.
- Point-in-time recovery.
- Row-level tenant isolation pattern.
- Database indexes on `org_id`, `document_type`, `status`, `issue_date`, and `client_id`.

## Required security features by priority

### Priority 1

- Email OTP login.
- Passkeys for admins.
- Secure cookie sessions.
- Rate limiting.
- CSRF protection.
- Audit logs.
- Tenant isolation.
- Object-level permission checks.
- Backup and restore.
- Secrets in environment variables.

### Priority 2

- Device management.
- Login alerts.
- Export audit trail.
- IP allowlist for enterprise accounts.
- Session revocation.
- Suspicious login detection.
- Admin activity report.
- Permission change history.

### Priority 3

- SSO with Google and Microsoft.
- SAML or OIDC for enterprise.
- SCIM user provisioning.
- SOC 2 readiness controls.
- Data retention policies.
- Legal hold.
- DPA and privacy center.

SOC 2 readiness matters for business customers and should map controls across security, availability, processing integrity, confidentiality, and privacy.

## Email system

Use email for:

- OTP login.
- Login alerts.
- Invoice delivery.
- Quotation delivery.
- Payment reminders.
- Team invites.
- Approval requests.
- Export-ready notifications.
- Security alerts.

Recommended transactional email providers:

- Postmark.
- AWS SES.
- Resend.
- SendGrid.

For financial SaaS, prioritize transactional reliability and deliverability over marketing features.

## Data model additions

Add these tables as the product moves from prototype to SaaS:

- `organizations`
- `users`
- `memberships`
- `roles`
- `permissions`
- `permission_overrides`
- `login_otps`
- `sessions`
- `passkeys`
- `audit_logs`
- `clients`
- `products`
- `documents`
- `document_items`
- `document_events`
- `recurring_templates`
- `attachments`
- `report_exports`
- `email_events`
- `ai_parse_jobs`
- `security_events`

## Financial product improvements

Add:

- Client database.
- Products and services catalog.
- Tax profiles.
- VAT support.
- Multi-currency.
- Currency exchange rate snapshot per document.
- Credit notes.
- Debit notes.
- Partial payments.
- Payment allocation.
- Aging report.
- Client statement.
- Document numbering rules.
- Duplicate invoice detection.
- Approval workflow by amount.
- Document comments.
- Attachments.
- Activity timeline.
- PDF export.
- Email sending.
- WhatsApp sending for delivery only, not login.
- Payment reminders.
- Overdue alerts.
- Recurring invoice preview before generation.

## Document pipelines

### Invoice

- Draft.
- Pending approval.
- Approved.
- Sent.
- Viewed.
- Partially paid.
- Paid.
- Archived.
- Void.

### Quotation

- Draft.
- Pending approval.
- Approved.
- Sent.
- Viewed.
- Accepted.
- Rejected.
- Converted to invoice.
- Archived.

### Cash receipt

- Draft.
- Pending approval.
- Approved.
- Issued.
- Sent.
- Reconciled.
- Archived.
- Void.

## AI document parsing guardrails

AI must not create financial records directly.

Use this flow:

1. User uploads a PDF, image, or email text.
2. AI extracts fields.
3. System returns a confidence score.
4. User reviews the extracted data.
5. User confirms.
6. System creates a draft document.
7. Audit log stores original file, parsed output, user edits, and final result.

Extract:

- Client name.
- Tax number.
- Invoice number.
- Issue date.
- Due date.
- Currency.
- Line items.
- Quantity.
- Unit price.
- Tax.
- Total.
- Payment terms.
- Bank details.

Guardrails:

- Never overwrite approved records.
- Flag mismatched totals.
- Flag duplicate invoice numbers.
- Flag suspicious bank detail changes.
- Require passkey step-up before accepting changed bank details.

## Reporting and dashboard targets

Reports:

- Revenue summary.
- Outstanding invoices.
- Aging report.
- Paid invoices.
- Cash receipts.
- Quotation conversion.
- Client statement.
- VAT or tax summary.
- Pipeline report.
- Team activity.
- Recurring documents.
- Audit log export.
- Deleted or voided documents.
- Permission changes.
- AI parsing accuracy.

Exports:

- CSV.
- JSON.
- PDF.
- Excel later.

Dashboard metrics:

- Total outstanding.
- Overdue amount.
- Revenue this month.
- Collection rate.
- Average days to payment.
- Quote conversion rate.
- Drafts awaiting approval.
- Recurring invoices due this week.
- Top clients by revenue.
- Risk alerts.

## Bilingual and RTL requirements

Arabic and English support requires more than translation.

Add:

- Full RTL layout.
- Arabic-first invoice PDF templates.
- English invoice PDF templates.
- Arabic and English client names.
- Arabic and English product names.
- Locale-aware numbers.
- Locale-aware dates.
- Currency display per locale.
- Hijri date option later if users need it.
- Search in Arabic and English.
- Arabic font optimized for PDFs.

## Recommended implementation stack

Backend:

- FastAPI.
- SQLAlchemy 2.
- Alembic.
- PostgreSQL.
- Redis.
- APScheduler or Celery Beat.
- Pydantic Settings.
- PyJWT or Authlib.
- Argon2 or bcrypt for hashing OTP tokens.
- WebAuthn library for passkeys.

Frontend:

- React 18.
- TypeScript.
- Vite.
- Tailwind CSS.
- TanStack Query.
- React Hook Form.
- Zod.
- i18next.
- React Router.
- Recharts.
- Playwright tests.
