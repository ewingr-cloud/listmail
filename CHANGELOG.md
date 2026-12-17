# Changelog

Documented hosted production releases for ListMail. This repository currently tracks release milestones and project documentation; the AppDeploy-managed application source and runtime configuration are not published here.

## Hosted reliability, membership and administration update — 2026-12-16 (America/Phoenix)

**Scope:** Changes verified in the AppDeploy-hosted application, through hosted snapshot **v100**. This changelog is a sanitized operational record, not a source-code release. The GitHub repository does **not** mirror the deployable hosted source.

### Email delivery, approval and inbound recovery
- Reworked outbound SES transport and monitored send paths; the hosted application now uses signed HTTPS SES requests rather than relying on the earlier failing client/socket path.
- Preserved explicit approval before member delivery. Dispatch uses durable per-recipient delivery attempts, bounded batches, safe retries only for known definitive failures, and holds uncertain SES outcomes for investigation instead of blindly resending.
- Recipient eligibility is checked against verified identity, consent, active membership and delivery suppression. A changed recipient cohort after approval triggers protective interruption rather than widening distribution.
- Durable approval-notification jobs and duplicate controls cover moderator messages. Inbound routes include an SQS backup and S3-backed reconciliation/review tooling, with manual recovery staged for approval rather than sent to members.
- Added worker health, approval-notice status, SES event/suppression monitoring, and Super Admin diagnostic views. Scheduled digest, dispatch, feedback-sync and inbound-recovery jobs remain in the hosted environment.
- The latest hosted status check reported enabled cron tasks with their most recent runs successful; a sample recovery-health event reported no failures, and feedback synchronization processed zero queued messages in that sample. These observations do **not** establish successful inbox delivery for any particular announcement.
- The cloud worker/KV free-tier work discussed during the day is **not** independently verified by this repository snapshot; do not claim specific quota savings until usage is measured.

### Member-facing features
- Added secure member management links to newly distributed announcement emails. A member can review only their existing organization memberships, edit shared name/phone information, request a verified email change, and unsubscribe from one organization.
- Email changes reject an address already registered to another ListMail contact. No automatic contact merging or new-list discovery/enrollment is provided from the management page.
- Existing per-organization browser unsubscribe confirmation remains. **RFC 8058 email-client one-click unsubscribe headers have not been verified as implemented** and should not be claimed as completed.
- The welcome message and announcement messages use distinct system/announcement footer presentations; the system-email preview was corrected to reflect that distinction. The preview opens by default.

### Administrator and Settings UX
- Improved organization Settings navigation for desktop and mobile, field spacing, copying email addresses, sign-up page controls, and preview consistency. The organization name remains read-only, without modifying its backend model.
- Moved the existing platform-administrator invitation/list/removal interface into a dedicated Super Admin section; community administrator management remains in the organization page.
- Community administrator rosters now include platform administrators only when they have an active membership in that community. Platform-wide access rights are unchanged by roster visibility.
- Reorganized existing Super Admin diagnostics into overview, delivery, inbound, advanced, and platform-administrator sections. Existing confirmation gates and operational actions were retained.

### Verification, scope, and follow-up
- Last hosted AppDeploy version inspected: **v100** (UTC timestamp 2026-12-17 04:28:31). Its last deployment state was **ready** and validation passed. This is a deployment status, not a claim of full production end-to-end testing.
- Review remaining items: confirm real delivered messages and suppression events; confirm inbound failover and approval notifications under controlled conditions; test recipient-management links and verified email migration end to end; check mobile layouts and admin roster filtering with actual organization memberships; and measure worker/database/cloud quota consumption.
- All hosted configuration, credentials, subscriber data, cloud account identifiers, and raw operational payloads remain outside this public repository.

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
