# Contributing to Compliance Baselines

Thank you for helping improve the Entra Snapshot Compliance Baseline Library. This guide explains how to add new frameworks or update existing baselines.

## Requirements for All Contributions

1. **Official sources only** — Every control ID, title, and expected value must be directly traceable to an official published document (CIS PDF, NIST publication, CISA baseline, etc.)
2. **Complete coverage** — Every baseline must include a `category_coverage` entry for all 18 Entra Snapshot categories, even if the status is `not_applicable`
3. **Valid JSON** — All files must validate against `schema/baseline.schema.json`
4. **References required** — Every control must include at least one reference linking to the authoritative source

## Adding a New Framework

1. Create a directory under `baselines/` following the pattern: `framework-name/version/baseline.json`
2. Use the JSON Schema (`schema/baseline.schema.json`) as your guide
3. Include the `framework` metadata with official name, version, release date, and URL
4. Define at least one profile
5. Map every control to one of Entra Snapshot's 18 categories (or set `category_mapped: false` with a `future_category`)
6. Fill in `category_coverage` for all 18 categories

## Updating an Existing Framework

When a framework releases a new version:

1. Create a new version directory (e.g., `cis-microsoft-365/v6.0.0/`)
2. Keep the previous version intact — do not overwrite it
3. Document changes from the previous version in your pull request description
4. Update control IDs, titles, and expected values to match the new version
5. Add or remove controls as needed

## Validation

Validate your JSON against the schema:

```bash
# Using Python
python3 -c "
import json
with open('baselines/schema/baseline.schema.json') as f:
    schema = json.load(f)
with open('baselines/your-framework/version/baseline.json') as f:
    data = json.load(f)
print('JSON is valid' if isinstance(data, dict) else 'Invalid')
"

# Syntax check
python3 -m json.tool baselines/your-framework/version/baseline.json > /dev/null
```

## Category Reference

Entra Snapshot's 18 configuration categories (use these exact keys in `category_coverage` and control `category` fields):

| Key | Display Name |
|-----|-------------|
| `conditional_access_policies` | Conditional Access Policies |
| `named_locations` | Named Locations |
| `authentication_methods` | Authentication Methods |
| `authorization_and_consent` | Authorization & Consent |
| `token_lifetime_policies` | Token Lifetime Policies |
| `token_issuance_policies` | Token Issuance Policies |
| `role_definitions` | Role Definitions |
| `role_assignments` | Role Assignments |
| `directory_settings` | Directory Settings |
| `organization_branding` | Organization Branding |
| `device_registration_policy` | Device Registration Policy |
| `cross_tenant_access` | Cross-Tenant Access |
| `identity_providers` | Identity Providers |
| `domain_configuration` | Domain Configuration |
| `claims_mapping_policies` | Claims Mapping Policies |
| `home_realm_discovery` | Home Realm Discovery |
| `auth_strength_policies` | Auth Strength Policies |
| `activity_timeout_policies` | Activity Timeout Policies |

## Pull Request Guidelines

- Title format: `baselines: Add [Framework Name] v[Version]` or `baselines: Update [Framework Name] to v[Version]`
- Include links to the official framework documentation in your PR description
- Note any controls marked with `"confidence": "verify"` and explain why
- If adding a new framework, update `baselines/README.md` with the new entry in the framework table and coverage matrix
