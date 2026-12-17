# ListMail

**Multi-organization email announcements and membership management for clubs, schools, associations, and businesses.**

ListMail is intended for organizations that need member enrollment, email verification, organization-specific administration, approval-based announcements, unsubscribe controls, and delivery auditing.

## Project status

**First hosted production release: v1.0.0 (2026-12-11).** The hosted system subsequently received an **organization-branding and navigation update (2026-12-12)**, documented in [CHANGELOG.md](CHANGELOG.md). No new standalone release/version is implied.

**Hosted application status update (2026-12-16, America/Phoenix):** The AppDeploy-hosted application is at snapshot **v100** following delivery/recovery safeguards, member-management additions, and a Settings/Super Admin UX cleanup. The hosted deployment reported a ready/validated state, but actual recipient inbox delivery and all member/admin journeys still require end-to-end verification. See [CHANGELOG.md](CHANGELOG.md) and [docs/operations-log.md](docs/operations-log.md) for the sanitized review.

**Source publication in progress.** The hosted application runs in an AppDeploy-managed environment. This public repository does not yet contain the deployable hosted source or a standalone application package. The production snapshot remains in the hosted deployment system. Cloning this repository does not start a working service, and this release designation must not be interpreted as a verified self-hosted build.

## Design goals

- Organization-scoped membership and administrator permissions
- Verified and consent-based email enrollment
- Review and approval before sending announcements
- Email delivery, bounce/complaint processing, and unsubscribe support
- Auditable administrative actions
- Organization-specific logo settings with neutral platform branding and logo-aware organization navigation
- Deployment flexibility and replaceable infrastructure components

## Deployment and portability

The frontend uses React and TypeScript. The existing backend uses a hosted runtime's database, authentication, secrets, routing, and scheduling APIs. Those are **not** automatically portable: a standalone deployment requires compatible replacements and integration testing.

A possible self-hosted architecture uses a React frontend, Node.js API, managed identity provider, PostgreSQL or DynamoDB, an email delivery service, a scheduled worker, and secure secret storage. This is a reference architecture, **not** a completed or verified deployment.

No live organization configuration, real subscriber data, credentials, infrastructure account identifiers, or operational endpoints belong in this repository.

## License

Source-available under the [PolyForm Perimeter License 1.0.0](LICENSE). Organizations may use and customize the software for their own operations. Consultants may provide deployment and support services. Using the software to offer a competing product is not permitted under the license. The license text controls.

## Security

Do not commit secrets, production environment files, subscriber records, access tokens, private keys, or cloud account identifiers. Report vulnerabilities privately to the repository owner rather than opening a public issue containing exploit details.
