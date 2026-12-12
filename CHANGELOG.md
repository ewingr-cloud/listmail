# Changelog

Documented hosted production releases for ListMail. This repository currently tracks release milestones and project documentation; the AppDeploy-managed application source and runtime configuration are not published here.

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
