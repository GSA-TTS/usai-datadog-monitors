# Tenants pending enablement

Multi-tenant rollout of USAi monitors + dashboards.
A tenant becomes enable-able once its `*-shared-dd-api-key` / `*-shared-dd-app-key`
secrets are readable by the `Tenant_Aigov_Tech_Lead` SSO role — which requires
the secrets to carry the `Environment=production` tag (the
`FCS_IDC_CMP_Tenant_TechLeads` IAM policy only grants `secretsmanager:*` on
resources tagged `Environment in [prod, production]`).

## Enabled (20) — secrets readable, wired in `tenants.tf`

dnfsb, doc, doi, doj, dot, ed, fhfa, ftc, gsa, hud, ncua, nlrb, nrc, nsf, ntsb, pc, sss, stateoig, usda, usitc

13 have edge synthetics on (doc, doi, dot, ed, fhfa, ftc, gsa, hud, ncua, pc, sss,
stateoig, usda); the other 7 are WAF-blocked (see below).

(Original 7 enabled 2026-06-10; remaining tenants unblocked 2026-07-09 after FCS
applied tagging to all USAi agencies. nsf + eeoc onboarded 2026-07-25 — PR #32.
Offboarding: ang, disa/jitc, eeoc, faa, frtib removed 2026-11-24; hhs, opm, oge removed 2026-11-24 — PR #XX.
nlrb verified WAF-unreachable 2026-11-24; usitc verified WAF-unreachable 2026-12-28.)

Note non-standard secret names / profiles:
- Most tenants → `usai-<tenant>-shared-dd-*` (not `<tenant>-shared-dd-*`)

## Offboarded (8) — secrets access lost, resources removed

ang, disa/jitc, eeoc, faa, frtib, hhs, opm, oge

These tenants were offboarded 2026-11-24. All provider aliases, data sources,
modules, and RUM credentials have been removed from `tenants.tf` and `outputs.tf`.
The faa and eeoc Keycloak realms were also removed from the `scim_realms` list in aigov
monitoring.

Terraform will destroy their live Datadog resources (monitors, synthetics,
dashboards, RUM apps) when applied.

## WAF-Unreachable (7) — secrets readable, wired, synthetics disabled

dnfsb, doj, nrc, ntsb, nlrb, nsf, usitc

(usitc: verified 2026-12-28 by a live apply — all 6 edge synthetics failed from
`aws:us-gov-west-1`, so it was switched back off. Its Keycloak realm synthetic still
runs, as it does for every gated tenant.)

These tenants cannot deploy edge synthetics because the GSA on-prem/Zscaler WAF
allowlist does not include Datadog's public `aws:us-gov-west-1` location. Tests
time out with "request couldn't be completed in reasonable time" (silent perimeter
drop, not app fault). Verified by testing from outside GSA network 2026-11-24.

Wired in `tenants.tf` with `enable_edge_synthetics = false` (default). Their per-tenant
monitors (Bedrock, Azure OpenAI, infra) remain active. Full edge/API monitoring would
require a Datadog private location inside the GSA on-prem network or WAF allowlist expansion.

## Removed from Terraform management — secret access lost (1)

doli

`doli` was removed from `tenants.tf` after the DevOps/SRE role lost
`secretsmanager:GetSecretValue` access to Datadog API/app-key secrets.
Terraform cannot configure that tenant's Datadog provider without the keys, so
it cannot destroy or update live Datadog resources. Remove existing
objects from Terraform state with `terraform state rm` (state-only) when applying
this change; any live Datadog resources in that org are then orphaned and must
be cleaned up manually if needed.

## No SSO access — disa

disa — the `disa` SSO profile returns ForbiddenException on GetRoleCredentials
(no role access at all), separate from the tagging issue.

## aigov Keycloak monitors + dashboard — managed

`terraform/monitors.tf` (5 aigov-specific Keycloak log alerts) and
`terraform/dashboard.tf` (the Keycloak dashboard) are now Terraform-managed via
the `datadog.aigov` provider alias. The pre-existing hand-created resources were
adopted via `terraform import` (monitors 568525–568532, dashboard `g2g-uxq-vqh`)
— no duplicates. ROADMAP P2, done.
