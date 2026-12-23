# Bankcard Compliance Authority (BCA)

An independent education and compliance-readiness initiative for businesses that accept electronic payments.

This repository contains a temporary public landing page and the initial business and implementation plan. It is not a payment-processing product, a security certification, or an endorsement by Visa, Mastercard, an acquiring bank, or any processor. Course completion cannot change a processor's underwriting decision, merchant agreement, or card-brand rules.

## Preview and publish the landing page

The site is static and has no build step or external dependencies:

1. Open `index.html` in a browser to preview it locally.
2. Replace the sample contact email in `index.html` with an address BCA controls.
3. In the repository's **Settings → Pages**, publish from the `main` branch and `/ (root)`, or deploy the files to another static host.
4. Configure a domain and HTTPS only after confirming ownership and the organization's legal name.

The **Download campaign calendar** link downloads an iCalendar file with the proposed campaign schedule and the April 1, 2027 event. Dates are planning suggestions, not scheduled or sent advertisements.

## Project files

- `index.html`, `styles.css`: public-facing temporary landing page.
- `business-plan.md`: operating model, risks, launch steps, and milestones.
- `implementation-guide.md`: phased product specification and safe integration approach.
- `campaign-calendar.ics`: importable campaign/event calendar.

## Before offering a program

Have qualified payments counsel and PCI DSS expertise review the curriculum, public claims, privacy terms, record-retention policy, and any certificate. Get written approval from each acquiring/processor partner before using their marks, exchanging merchant data, or adding a fee to a merchant statement. Never collect or store card numbers, CVV values, track data, or payment credentials in the BCA portal.
