# Security Policy

## Private vulnerability reporting

Please **do not publish security vulnerabilities, proof-of-concept exploits, secrets, authentication tokens, account identifiers, customer content, or server configuration in GitHub Issues or public pull requests**.

Report suspected vulnerabilities privately to:

**[support@operator.miraqlum.com](mailto:support@operator.miraqlum.com)**

Subject suggestion: `Security report — MiraQlum Operator`

Include:
- A brief impact statement and affected product component.
- The relevant version, WordPress version and environment if known.
- Minimal, **redacted** reproduction steps and expected/observed behavior.
- A safe way to contact you for follow-up.

Please avoid testing security issues on accounts or sites you do not own or lack authorization to assess. Do not extract other customers' data or publish exploit chains.

## Scope

The [public product repository](https://github.com/miraqlum/miraqlum-operator) contains the distributable Connector source and releases. For current security boundaries and reporting, see its [security policy](https://github.com/miraqlum/miraqlum-operator/blob/main/SECURITY.md). The hosted service is separate. Documentation does not grant permission to scan or alter production infrastructure.

## Product security principles

MiraQlum emphasizes account/site-bound authorization, bounded proposed changes, explicit approval for material writes and verification of WordPress outcomes. Those principles are design commitments and proven in documented owner-use scenarios, not a blanket security certification.

Security issues may require private coordination before public disclosure. No guaranteed response-time SLA is promised in this document.

[Support](SUPPORT.md) · [Architecture](docs/architecture.md)
