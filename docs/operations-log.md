# Operational troubleshooting log

This is a sanitized engineering handoff. This repository is source-publication/portability work in progress and **does not** contain the complete deployed application. Hosted-runtime deployments and changes described here are not represented as Git commits unless separately ported and verified. Do not add production tenant identifiers, operational endpoints, subscriber details, AWS account identifiers, or credentials.

## 2026-12-16 — Hosted ListMail delivery and UI review (America/Phoenix)

**Latest reviewed hosted snapshot:** v100. **GitHub scope:** sanitized operations/change documentation only. Hosted runtime source is not imported into this public repository.

### Delivery and recovery status
- Later hosted source inspection confirmed signed HTTPS SES transport, persisted per-recipient delivery claims, conservative behavior on unknown SES outcomes, bounded dispatch, and a recipient eligibility check designed to detect post-approval drift.
- Approval emails are tracked through durable per-administrator attempts. Inbound delivery has backup/reconciliation and recovery queue tooling. Manual recovered inbound announcements are staged for human approval, not automatically dispatched.
- Last hosted app-status query: deployment ready, validated, with enabled digest, outbound dispatch, event-sync and inbound-recovery schedules. Their latest reported scheduled runs succeeded. Sample logs showed an inbound worker-health check reporting no failures and no pending SES feedback events. This is operational worker evidence, not proof of any particular recipient's inbox receipt.
- The **2026-12-11 unresolved direct-send failure** below is a historical finding about the earlier transport. It should not be represented as the latest app's current state. The precise moment of restored delivery and a verified recipient inbox test were not independently established by this documentation review.

### Changes confirmed in the hosted application
- Recipient-only management page with multi-organization memberships, editable shared profile, verified email change, duplicate-address rejection and per-organization opt-outs; links appear in newly sent announcements when token issuance succeeds.
- Settings UI reorganization and system-vs-announcement email preview separation, without organization-name editing.
- Platform administrator management now lives under Super Admin. The organization administrator roster displays a platform administrator only if also an active community member; access rights are unaffected.
- Super Admin tools were grouped without intentionally altering existing server authorization, manual recovery confirmation, or send-test safeguards.

### Risks and follow-up tests
1. **End-to-end email delivery:** verify approval notice, announcement, welcome/verification and feedback event flows with actual inbox/recipient evidence. SES acceptance alone is insufficient.
2. **Member management:** test expired/forwarded management links, account email verification, duplicate-address rejection, unsubscribe isolation and multi-membership migrations. Shared identity changes are consequential and merit transactional/audit review.
3. **Mailing-list standards:** do not assume RFC 8058 `List-Unsubscribe-Post` support solely from browser unsubscribe links.
4. **Recovery and quota:** reproduce backup and S3 reconciliation safely without replaying or duplicating delivery; inspect Cloudflare/worker and database consumption before making free-tier claims.
5. **UI/permissions:** verify the new responsive panels, org-specific roster display, active membership status, and platform-admin invite/removal from signed-in accounts.
6. **Source publication:** production source may contain operational identifiers/tenant configuration; do not push raw AppDeploy source to public GitHub without a dedicated security review and sanitized, portable implementation.

## 2026-12-11 — SES outbound delivery investigation

**Status:** Unresolved. Do not regard an HTTP 500 as proof of an AWS SES rejection. Live deployment health and email delivery health are separate.

### Observations
- A previously used direct SES outbound path was restored for testing. Delivery dispatch from the scheduled sync was removed, while SES sync, duplicate checks, and a maximum of two recipients per direct-send request were retained in the hosted implementation.
- A direct-send retry returned HTTP 500. The hosted Deno worker reported `ECONNREFUSED`; the observed failure was not demonstrated to be an AWS SES rejection. No successful test message delivery was confirmed.
- An initial no-send diagnostic evaluated request handling, database, eligibility, secret presence, and SES-client construction. Reported results: request PASS, database PASS, eligibility PASS (one eligible recipient), secrets PASS (credentials present), SES client PASS (client constructed).
- The next SES API probe failed with HTTP 500. Successful client construction and secret presence do **not** establish outbound network connectivity or successful SES API authentication.
- The earlier diagnostic observations were not reliably persisted. The latest SES API response must be captured from the hosted runtime's server logs or another durable diagnostic path before assigning root cause.
- Hosted app status was independently checked on Dec 11: deployment ready, scheduled SES sync enabled and latest reported run successful; no frontend/backend errors in the returned deployment status snapshot. That does not establish that outgoing SES API requests work.

### Outstanding investigation
1. Capture the SES API probe's server-side error name, message, code, and stack/context with sensitive values redacted; preserve an ISO timestamp and hosted deployment version.
2. Distinguish Deno worker/socket/egress errors from DNS, region/endpoint configuration, TLS failures, AWS signing/authentication errors, and SES service responses. Test the smallest non-sending SES API operation where feasible.
3. Confirm the custom-domain API proxy routing does not return frontend HTML for API routes; compare an API response using a verified backend path without recording private operational URLs here.
4. Verify SNS subscription and delivery-event processing separately from outbound send. Do not infer email delivery solely from successful cron runs or event sync.
5. When a fix is verified, record the test conditions, response status, delivery event, deployed snapshot version, and separately port relevant code to this repository.

### Known limitation
This repository was last updated with portability scaffolding in October 2026; no claim is made that this log mirrors the full current deployed source. Keep production secrets and recipient data out of GitHub.
