# Implementation guide

## What is implemented now

The current deliverable is a dependency-free static website: `index.html` is the public landing page, `styles.css` provides responsive styling, and `campaign-calendar.ics` is an importable draft schedule. The site has no lead-capture backend, customer portal, authentication, payment collection, processor connection, or advertising automation. The contact links are placeholders and must be replaced before publication.

This separation is intentional: a public landing page can be launched without pretending the not-yet-built secure compliance platform or processor relationships already exist.

## Publish the temporary site

1. Replace both `hello@example.com` links in `index.html` with an inbox BCA controls. Consider using a business contact form only after selecting a secure form service, publishing a privacy notice, and defining retention.
2. Review all claims and event logistics with counsel and subject-matter experts. Keep the independent-program and no-endorsement statements visible.
3. Preview `index.html` on desktop and mobile. Check keyboard navigation and the downloaded `.ics` file in the calendar clients used by the team.
4. Publish from GitHub Pages: repository **Settings → Pages → Deploy from a branch → `main` → `/ (root)**. For production, use a domain BCA controls and enable HTTPS.
5. Treat campaign dates as reminders. No posts, emails, paid advertising, or calendar invitations are automatically sent by this site.

## Portal product requirements (not implemented)

Build a separate authenticated application only after customer discovery, legal review, a privacy/data-flow review, and a threat model. A reasonable first release would include:

- Organization accounts with explicit owner/admin and learner roles, MFA, and tenant-isolation tests.
- Versioned course content, enrollment, progress, assessment results, and completion records.
- A readiness workspace with control prompts, owner, due date, status, and non-sensitive notes.
- Audit events for privileged changes and certificate issuance/revocation.
- Retention, export, correction, deletion, support, and incident-response workflows.
- An administrator view of organizations and activity that does not expose unnecessary personal data.

Do not begin with merchant document uploads or a custom payment-card form. If evidence uploads are later essential, define allowed file types and fields, malware scanning, private object storage, encryption, per-tenant access checks, retention/deletion, audit logging, and incident handling before enabling them.

### Suggested technical shape

Use a maintained web framework and PostgreSQL, hosted in a region selected after jurisdiction and privacy review. Use a reputable OIDC identity provider for login and MFA; do not build password storage yourself. Keep authorization checks server-side on every organization-scoped request. Store secrets in a managed secret store, encrypt traffic and backups, and centralize security logging without sensitive request bodies. Separate production, staging, and development data.

Example resource boundaries for a later API:

```text
GET    /api/v1/organizations/{orgId}/training
POST   /api/v1/organizations/{orgId}/enrollments
GET    /api/v1/organizations/{orgId}/enrollments/{enrollmentId}
POST   /api/v1/organizations/{orgId}/enrollments/{enrollmentId}/assessment
GET    /api/v1/organizations/{orgId}/readiness-items
POST   /api/v1/organizations/{orgId}/readiness-items
PATCH  /api/v1/organizations/{orgId}/readiness-items/{itemId}
GET    /api/v1/organizations/{orgId}/course-completions
```

Authorize each operation against the authenticated user's organization membership and role; never trust an organization ID supplied by the browser alone. Apply request validation, rate limits, CSRF protections for cookie sessions, safe error responses, and audit events. Do not include PAN, CVV/CVC, PIN, track data, authentication secrets, or payment credentials in APIs, logs, analytics, uploads, support tools, or course assessments.

### Course completion record

A record should identify the learner, exact course/version, completion date, assessment outcome if applicable, and a verification identifier. Its public description should say that it confirms BCA course completion only; it is not an audit, attestation, card-brand approval, merchant classification, underwriting decision, or guarantee of processing. Provide revocation and correction processes. Have counsel review the term “certificate” and any verification page before use.

## Payment, processor, and ISO integrations

There is no universal integration that lets BCA add a monthly fee to every processor statement. Cardsystems, NDC Global, First Data/Fiserv, and any other prospective partner must each confirm product availability, API access, onboarding, permissible data, security standards, support ownership, fee display, tax/refund treatment, and commercial terms in writing. Product names and APIs can change; confirm current availability directly with each organization.

Integration sequence:

1. Obtain a signed agreement and named technical/business contacts from a processor or ISO.
2. Obtain current API documentation, sandbox credentials, data-protection terms, and approval for merchant consent and disclosures.
3. Start with a read-only or partner-hosted enrollment flow. Do not receive cardholder data. Use the partner's hosted billing/tokenization tools for any approved recurring fee.
4. Implement a partner-specific adapter behind an internal interface; validate signed webhooks, use idempotency keys, reconcile billing, and handle retries, refunds, cancellations, and disputes.
5. Complete security, privacy, accessibility, and partner acceptance testing before a limited pilot.

Residual revenue is not automatically owed just because an ISO refers a merchant. A contract must define eligible accounts and transactions, calculation and timing, adjustments, term, reporting, audit rights, taxes, termination, and required merchant disclosures/consents. Do not create a billing line item or collect a residual until the responsible payment partner authorizes it.

## Checks and ACH

Check acceptance is a separate product and risk domain, not a card-brand certification. Define whether “check program” means paper checks, remote deposit capture, e-check/ACH debit, or check-risk scoring. Each has different bank/processor rules, authorization and return handling, fraud controls, data minimization, and possibly NACHA obligations for ACH. Confirm the scope with a bank/processor and qualified counsel before designing the workflow. Do not store full bank-account credentials unless a vetted provider and approved architecture make it necessary.

## Release gates

Before any real customer data or payments enter the portal, require:

- A reviewed data-flow diagram, threat model, privacy notice, retention schedule, and incident-response plan.
- Authentication/MFA, tenant-isolation and role tests, secure secret management, backups, restore test, and vulnerability review.
- Accessibility and usability testing, support procedures, and documented course/content review.
- Written processor/ISO approvals for each enabled integration, fee, data flow, and marketing claim.
- Pilot exit criteria and a rollback plan. Stop launch if a partner, counsel, or security reviewer finds a blocking issue.
