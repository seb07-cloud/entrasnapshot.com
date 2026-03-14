# Compliance Baselines

Machine-readable compliance baseline definitions for comparing your Microsoft Entra tenant configuration against industry security frameworks.

## What Are Baselines?

Baselines define the **expected configuration** for a Microsoft Entra tenant according to a specific compliance framework. Entra Snapshot can compare your live tenant configuration against these baselines to identify gaps and generate compliance reports.

Each baseline maps framework controls to Entra Snapshot's 18 supported configuration categories, providing concrete expected values where frameworks specify them.

## Included Frameworks

| Framework | Version | Release Date | Profiles | Controls |
|-----------|---------|-------------|----------|----------|
| [CIS Microsoft 365 Foundations Benchmark](cis-microsoft-365/v5.0.0/baseline.json) | 5.0.0 | 2025-04-30 | Level 1, Level 2 | 40 Entra-relevant controls |
| [NIST SP 800-63 Digital Identity Guidelines](nist-sp-800-63/rev4/baseline.json) | Revision 4 | 2025-07-31 | AAL1, AAL2, AAL3 | 16 controls |
| [CISA SCuBA Secure Configuration Baseline](cisa-scuba/v1/baseline.json) | 1.0 | 2023-12-21 | BOD 25-01, Recommended | 30 controls |

## Category Coverage Matrix

How each framework covers Entra Snapshot's 18 configuration categories:

| Category | CIS v5.0 | NIST 800-63 | CISA SCuBA |
|----------|:--------:|:-----------:|:----------:|
| Conditional Access Policies | 12 | 3 | 10 |
| Named Locations | indirect | -- | -- |
| Authentication Methods | 6 | 3 | 4 |
| Authorization & Consent | 3 | -- | 3 |
| Token Lifetime Policies | 1 | 2 | -- |
| Token Issuance Policies | -- | -- | -- |
| Role Definitions | indirect | -- | indirect |
| Role Assignments | 2 | -- | 3 |
| Directory Settings | 5 | indirect | 1 |
| Organization Branding | -- | -- | -- |
| Device Registration Policy | 4 | 1 | 2 |
| Cross-Tenant Access | 3 | indirect | 3 |
| Identity Providers | 1 | indirect | indirect |
| Domain Configuration | -- | -- | -- |
| Claims Mapping Policies | -- | -- | -- |
| Home Realm Discovery | -- | -- | -- |
| Auth Strength Policies | 2 | 3 | 3 |
| Activity Timeout Policies | 1 | 2 | -- |

**Legend:** Number = direct controls | `indirect` = referenced by other controls | `--` = not applicable

## Directory Structure

```
baselines/
  schema/
    baseline.schema.json         # JSON Schema for validation
  cis-microsoft-365/
    v5.0.0/
      baseline.json              # CIS Microsoft 365 Benchmark v5.0.0
  nist-sp-800-63/
    rev4/
      baseline.json              # NIST SP 800-63 Revision 4
  cisa-scuba/
    v1/
      baseline.json              # CISA SCuBA BOD 25-01
  README.md                      # This file
  CONTRIBUTING.md                # How to add or update baselines
```

## JSON Schema

All baseline files conform to the schema defined in [`schema/baseline.schema.json`](schema/baseline.schema.json). Each control entry includes:

- **id**: Official control identifier from the framework
- **title**: Official control title
- **description**: What the control requires
- **profiles**: Which compliance profiles include this control
- **category**: Entra Snapshot category mapping
- **category_mapped**: Whether the category exists in Entra Snapshot today
- **recommendation.expected**: Concrete configuration values where specified
- **references**: Links to authoritative source documents

## Official Source Documents

- **CIS**: [cisecurity.org/benchmark/microsoft_365](https://www.cisecurity.org/benchmark/microsoft_365) (free PDF, registration required)
- **NIST**: [csrc.nist.gov/pubs/sp/800/63/b/4/final](https://csrc.nist.gov/pubs/sp/800/63/b/4/final) (public domain)
- **NIST-Entra Mapping**: [learn.microsoft.com/entra/standards/nist-overview](https://learn.microsoft.com/en-us/entra/standards/nist-overview)
- **CISA SCuBA**: [github.com/cisagov/ScubaGear](https://github.com/cisagov/ScubaGear) (public domain)
- **CISA Entra ID Baseline**: [cisa.gov/resources-tools/services/m365-entra-id](https://www.cisa.gov/resources-tools/services/m365-entra-id)

## Accuracy & Verification

Every control in these baselines is sourced from official framework documentation:

- **CIS controls** are cross-referenced with the [Maester testing framework](https://maester.dev/docs/tests/cis/)
- **NIST controls** use Microsoft's published [AAL-to-Entra mapping](https://learn.microsoft.com/en-us/entra/standards/nist-overview)
- **CISA controls** are verified against the [ScubaGear Rego policies](https://github.com/cisagov/ScubaGear)

Controls where exact configuration values could not be fully verified from public sources are marked with `"confidence": "verify"`.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to add new frameworks or update existing baselines.
