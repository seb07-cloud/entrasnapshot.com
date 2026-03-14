# Entra Snapshot

**Monitor. Detect. Remediate.**

Entra Snapshot uses [Microsoft UTCM](https://learn.microsoft.com/en-us/graph/api/resources/tenantconfigurationmanagement-overview) to monitor your Microsoft Entra tenant configuration, detect drift, and maintain compliance.

## What is Entra Snapshot?

Entra Snapshot is a free web application that helps IT administrators and security teams:

- **Capture baselines** of your Entra tenant configuration (Conditional Access policies, Named Locations, Role Definitions, and more)
- **Monitor for drift** with automatic change detection powered by Microsoft's Universal Tenant Configuration Management API
- **Compare configurations** side-by-side to understand exactly what changed
- **Restore configurations** selectively when unauthorized or unintended changes are detected

## Supported Configuration Categories

| Category | Snapshot | Drift Detection | Restore |
|----------|----------|----------------|---------|
| Conditional Access Policies | Yes | Yes | Yes |
| Named Locations | Yes | Yes | Yes |
| Authentication Methods | Yes | Yes | Yes |
| Authorization & Consent | Yes | Yes | Yes |
| Token Lifetime Policies | Yes | Yes | Yes |
| Token Issuance Policies | Yes | Yes | Yes |
| Role Definitions | Yes | Yes | Yes |
| Role Assignments | Yes | Yes | Yes |
| Directory Settings | Yes | Yes | Yes |
| Organization Branding | Yes | Yes | Yes |
| Device Registration Policy | Yes | Yes | Yes |
| Cross-Tenant Access | Yes | Yes | Yes |
| Identity Providers | Yes | Yes | Yes |
| Domain Configuration | Yes | Yes | Yes |
| Claims Mapping Policies | Yes | Yes | Yes |
| Home Realm Discovery | Yes | Yes | Yes |
| Auth Strength Policies | Yes | Yes | Yes |
| Activity Timeout Policies | Yes | Yes | Yes |

## Compliance Baselines

Compare your tenant configuration against industry security frameworks:

| Framework | Controls | Profiles |
|-----------|----------|----------|
| [CIS Microsoft 365 Benchmark v5.0.0](baselines/cis-microsoft-365/v5.0.0/baseline.json) | 40 | Level 1, Level 2 |
| [NIST SP 800-63-4](baselines/nist-sp-800-63/rev4/baseline.json) | 16 | AAL1, AAL2, AAL3 |
| [CISA SCuBA (BOD 25-01)](baselines/cisa-scuba/v1/baseline.json) | 30 | BOD 25-01, Recommended |

Baselines are machine-readable JSON definitions mapping framework controls to Entra Snapshot's 18 configuration categories. See the [baselines directory](baselines/) for details and [contribution guidelines](baselines/CONTRIBUTING.md).

## Getting Started

Visit [entrasnapshot.com](https://entrasnapshot.com) and sign in with your Microsoft Entra account. The guided setup wizard will walk you through granting the necessary permissions.

## Security & Privacy

- **No data stored on our servers** - all configuration data is fetched directly from Microsoft Graph API and processed in your browser session
- **Read-only by default** - write permissions are only requested when you initiate a restore operation
- **OAuth 2.0 authentication** - uses Microsoft's official authentication flow
- **Open source issue tracking** - all bugs and feature requests are tracked publicly in this repository

## Issues & Feature Requests

This repository is the public issue tracker for Entra Snapshot. Use it to:

- [Report a bug](../../issues/new?template=bug_report.md)
- [Request a feature](../../issues/new?template=feature_request.md)
- [Ask a question](../../discussions)

## Links

- **Website**: [entrasnapshot.com](https://entrasnapshot.com)
- **Author**: [seb07-cloud](https://github.com/seb07-cloud)
- **LinkedIn**: [Sebastian Wild](https://www.linkedin.com/in/sewild/)
