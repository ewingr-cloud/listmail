# Operational troubleshooting log

This is a sanitized engineering handoff. This repository is source-publication/portability work in progress and **does not** contain the complete deployed application. Hosted-runtime deployments and changes described here are not represented as Git commits unless separately ported and verified. Do not add production tenant identifiers, operational endpoints, subscriber details, AWS account identifiers, or credentials.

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
