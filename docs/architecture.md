# Architecture and deployment portability

ListMail's application design is provider-independent in principle, but the current implementation is **not yet provider-independent**.

## Logical components

1. React/TypeScript user interface
2. Authenticated API with organization-scoped authorization
3. Persistent storage for organizations, contacts, memberships, approvals, announcements, and delivery records
4. Email sending and inbound delivery-event processing
5. Background scheduling for delivery-event reconciliation
6. Secrets management and audit logging

## Example independent deployment

- Frontend: static React/Vite build on a CDN or web host
- API: Node.js/TypeScript service or serverless functions
- Authentication: OIDC identity provider with server-side authorization
- Database: PostgreSQL or DynamoDB, with migrations and transactional uniqueness constraints
- Email: AWS SES or an equivalent provider, with verified domains and feedback events
- Workers: scheduled job runner or cloud scheduler
- Secrets: cloud secret manager with least-privilege access

## Required work before self-hosting

- Replace hosted-runtime client and server SDK integrations
- Move organization defaults, public URLs, email sender identities, and administrative bootstrap identities into configuration
- Implement and test database schema, access controls, and migration tooling
- Configure delivery-event signature verification and unsubscribe confirmation
- Validate rate limits, retries, duplicate prevention, and deployment health checks
- Document least-privilege IAM policies without exposing account-specific resources

No operational credentials, organization names, real domain names, or cloud account IDs are published here.

## Organization branding in the hosted implementation (documented 2026-12-12)

- The platform uses neutral ListMail branding by default; organization logos are optional tenant-scoped overrides. A branded organization must not change the shared sign-in or platform identity.
- Each organization's branding settings include logo mode (default, existing assigned art, or custom), stored asset metadata, and a revision identifier. Branding colors are a future possibility, **not a shipped capability**.
- Logo uploads are authorization-checked, restricted to PNG/JPEG/WebP and 2 MiB, and validated by actual file signature and bounded pixel dimensions. Store branding separately per organization and expose only approved display assets.
- A public, stable organization-logo URL is used by email clients and the UI. The hosted implementation can redirect to a short-lived asset URL; a standalone port must choose and validate its own public delivery/caching mechanism without exposing writable storage.
- The shared **system-email** template resolves the organization logo for welcome, verification, invitation, approval and digest messages; platform-wide email uses the standard logo. **Announcement messages are not logo-branded by this feature.**
- The organization's selector presents the current branding thumbnail and name together, sourcing options only from the authenticated administrator's authorized organizations. Preserve selected-organization state, permission checks, data reload, keyboard access and graceful image fallback.
- A portable implementation must make default logos and public asset base URLs configuration-driven, enforce authorization and content-type validation server-side, and test cross-organization isolation and email-image accessibility.

This section describes the **hosted application's behavior**, not code already ported to the public repository.
