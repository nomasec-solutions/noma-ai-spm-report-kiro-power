# AI-SPM report template

```markdown
# Noma AI-SPM Report: <Tenant Name>

**Scope:** <tenant/environment/filter scope>  
**Generated:** <timestamp and timezone>  
**Coverage:** <complete or partial, with one-line qualification>

## Overall Status: <🟢 HEALTHY | 🟡 NEEDS ATTENTION | 🔴 CRITICAL>

<Two to four sentences explaining the decisive evidence, affected assets or environments, and primary next step.>

## Executive Metrics

| Metric | Value | Assessment |
| --- | ---: | --- |
| Total inventoried assets | ... | ... |
| Open critical / high findings | ... | ... |
| Assets with known owners | ... | ... |
| Agents / toolsets | ... | ... |
| Deployed models | ... | ... |
| Runtime applications with profiles | ... | ... |

Omit or qualify metrics whose source population is incomplete or unsupported.

## Dimension Status

| Dimension | Status | Evidence |
| --- | --- | --- |
| Inventory Coverage | 🟢/🟡/🔴/⚪ | ... |
| Findings & Exposure | 🟢/🟡/🔴/⚪ | ... |
| Ownership & Accountability | 🟢/🟡/🔴/⚪ | ... |
| Agent & Tool Surface | 🟢/🟡/🔴/⚪ | ... |
| Model & Dataset Posture | 🟢/🟡/🔴/⚪ | ... |
| Notebook & Pipeline Posture | 🟢/🟡/🔴/⚪ | ... |
| Runtime Protection | 🟢/🟡/🔴/⚪ | ... |

## Inventory Overview

Summarize counts and concentration by asset type and environment. Highlight active/deployed assets, status anomalies, stale assets, and visibility gaps.

## Findings & Exposure

Summarize open findings by severity, policy, resource type, and environment. List the highest-impact findings with asset, finding ID, risk/impact, remediation, and URL when returned.

## Ownership & Accountability

Report owner coverage only for entity types that return owner fields. Identify ownerless high-risk or deployed/active assets first.

## Agent & Tool Surface

Describe agent and toolset vendors/types, MCP exposure, executor/status distribution, shared environments or pipeline instances, ownership gaps, and related findings.

## Model & Dataset Posture

Describe deployed models, frameworks, sources, versions, licenses, environments, dataset kinds/licenses, freshness, and related findings. Do not score dataset ownership when it is unavailable.

## Notebook & Pipeline Posture

Describe notebook-file and pipeline-job coverage, parent instances, active jobs, creators/owners, freshness, and related findings.

## Runtime Protection

Describe application-to-profile coverage and relevant profile detector/channel settings. Mark this section `⚪ Not Assessed` when the runtime data is unavailable or insufficient.

## Top 3 Risks

1. **<Risk>** — <why it matters, evidence, affected scope>
2. **<Risk>** — ...
3. **<Risk>** — ...

## Top 3 Positive Signals

1. **<Signal>** — <evidence and why it matters>
2. **<Signal>** — ...
3. **<Signal>** — ...

## Recommended Actions

| Priority | Owner | Action | Evidence / Success condition |
| --- | --- | --- | --- |
| IMMEDIATE | ... | ... | ... |
| SHORT-TERM | ... | ... | ... |
| MONITOR / ESCALATION | ... | ... | ... |

## Data Sources & Confidence

| Source | Scope queried | Pages / completion | Confidence or gap |
| --- | --- | --- | --- |
| Noma inventory | ... | ... | ... |
| Noma open findings | ... | ... | ... |
| Runtime applications/profiles | ... | ... | ... |
| Noma audit logs | ... | ... | ... |

Separate confirmed Noma evidence, report heuristics, and analyst inference. End with the most material data gap, if any.
```
