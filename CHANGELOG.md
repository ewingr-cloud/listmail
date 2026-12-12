# Changelog

Documented hosted production releases for ListMail. This repository currently tracks release milestones and project documentation; the AppDeploy-managed application source and runtime configuration are not published here.

## Hosted branding and navigation update — 2026-12-12

**Scope:** Deployed ListMail application only. This entry documents observed hosted changes; the implementation source is **not** included in this repository. No independent GitHub release or portable build was produced.

### Organization branding
- Added a **Settings → Branding** panel for each organization, allowing authorized organization administrators to upload, replace, or remove a logo. Branding changes apply to the selected organization, not all organizations.
- Supported upload types: PNG, JPEG, and WebP. Original file limit: **2 MiB**, with validation of image format and dimensions (maximum 4,000 pixels per side and 10 megapixels). No mandatory aspect ratio; images are displayed proportionally without cropping.
- Existing organizations retain their previously assigned organization-specific artwork unless changed. New or reset organization branding uses the standard ListMail logo.
- Logos are stored separately by organization. The hosted application exposes a public organization-logo endpoint for display and system-email rendering; underlying file storage is not published in this repository.
- Added a preview of organization branding in a sample system email, and reserved the Branding settings section for possible future color customization. **Organization color overrides are not implemented.**

### Neutral ListMail identity
- Replaced hardcoded tenant-branded platform imagery and wording in administrator sign-in, loading and invitation-acceptance views, main application branding, browser favicon, and installed-app manifest.
- Shared system-email templates now use context-sensitive organization logos when a message is organization-scoped, and default ListMail branding for platform-wide messages. Covered paths include welcome and verification emails, administrator invitations, approval notices, and daily administrator digests.
- Shared system-email footer branding changed to **Powered by ListMail**, with a Help Center reference.
- Organization display names, existing subscriber records, sender aliases, announcement subject prefixes, consent state and existing organization-specific copy were intentionally preserved; legitimate tenant identities were **not** globally renamed.
- **Announcement emails were explicitly excluded** from the logo changes. Their existing formatting, sender/reply settings, distribution and unsubscribe behavior were not intended to change.

### Organization selector redesign
- Replaced the separate oversized organization logo and native text-only selector with a unified, responsive dropdown.
- The selected organization appears with its **assigned Branding logo thumbnail, name and chevron**; the expanded menu displays thumbnails and names for the organizations available to the signed-in administrator.
- The current selection is marked visually. The menu supports mouse/touch and keyboard navigation, including arrow keys, Home/End, Escape and focus handling.
- Switching organizations preserves the previous selection persistence and organization-scoped dashboard-navigation behavior. Thumbnails resolve from current organization branding settings, rather than a separate hardcoded menu logo list.
- A signed-in user confirmed the redesigned selector worked as intended on mobile.

### Deployment verification and remaining tests
- AppDeploy reported the last hosted branding/selector deployment as **ready**, with no frontend or backend errors in its automated checks.
- The real-world logo-upload, image rendering in external email clients, and all template delivery paths were **not fully exercised end to end** as part of the available verification. Automated QA is not evidence of successful inbox delivery.
- No DNS, mail routing or standalone deployment changes are represented by this documentation commit.

## [1.0.0] — 2026-12-11

**First production release baseline (hosted deployment).**

### Included in the hosted release
- Multi-organization administration for SFX Dad’s Club, SFX Princess Pack, and SFX Pack 127, with scoped administrator invitations, email invitations and resend, acceptance, and removal.
- Member directory, CSV migration with email-only records, staged enrollment, explicit consent, public sign-up and verification, unsubscribe processing, and member removal without losing opt-out history.
- Inbound email-to-announcement moderation, dashboard submission, explicit approval before distribution, and announcement history.
- AWS SES delivery, individual recipient submission records, suppression for bounces and complaints, and scheduled, bounded dispatch.
- Organization-level sender configuration, reply routing, custom announcement footers, optional forwarded-message Subscribe link, and unique recipient unsubscribe links.
- Refined responsive administrator startup, sign-in, and invitation acceptance experience.

### Release boundaries and implementation notes
- This release identifies the **existing hosted production service**, not an independently installable or audited software distribution.
- The GitHub repository does **not** yet mirror its runtime-specific source code. A separate source preparation and security review is required before public publication.
- No live subscriber data, cloud credentials, infrastructure account identifiers, production environment files, or operational endpoint configuration is included in this repository.
- The dispatch worker runs on a bounded schedule. Higher-throughput queue-worker architecture remains future work.
- Previously archived test announcements remain archived; one-time test cleanup controls have been removed.

### Verification
- The hosted deployment reported a ready status with no frontend or backend errors during its most recent deployment verification.
- Live external delivery and administrator email receipt must be verified independently; SES acceptance does not guarantee inbox delivery.
