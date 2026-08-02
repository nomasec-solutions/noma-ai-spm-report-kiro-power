# Noma AI-SPM Report: Acme Financial Services

> **Synthetic sample output.** This report demonstrates the expected result of running the Noma AI-SPM Report Kiro Power. Acme Financial Services, every asset, finding, identifier, count, and conclusion below are fictional. No customer data was used.

**Scope:** Active tenant `Acme Financial Services (Synthetic)`; all four environments; all supported inventory types; open findings; runtime applications and profiles  
**Generated:** July 28, 2026 at 15:30 IDT (12:30 UTC)  
**Coverage:** Complete point-in-time snapshot. All cursor-paginated inventory and open-finding populations were retrieved. Runtime application and profile lists were complete. Audit activity was not requested.

## Overall Status: 🔴 CRITICAL

Noma evidence shows one open critical finding on a production MCP toolset and five open high-severity findings across agent, model, notebook, and pipeline resources. Two of 12 runtime applications have no assigned protection profile, including the production customer-support assistant. Inventory coverage is complete and 90.5% of ownership-eligible assets have a known owner, but the exposed tool surface and production runtime gap require immediate action.

## Executive Metrics

| Metric | Value | Assessment |
| --- | ---: | --- |
| Total inventoried assets | 268 | Complete across six supported inventory types |
| Open critical / high findings | 1 / 5 | Immediate remediation required |
| Assets with known owners | 218 / 241 (90.5%) | 23 ownership gaps; datasets excluded |
| Agents / toolsets | 18 / 31 | One production MCP toolset has a critical finding |
| Deployed models | 13 / 42 | One deployed model has a high finding |
| Active pipeline jobs | 41 / 54 | Four active jobs are ownerless |
| Runtime applications with profiles | 10 / 12 (83.3%) | Two applications are unassigned |

## Dimension Status

| Dimension | Status | Evidence |
| --- | --- | --- |
| Inventory Coverage | 🟢 Healthy | All pages completed for agents, toolsets, models, datasets, notebook files, and pipeline jobs across four environments. |
| Findings & Exposure | 🔴 Critical | 23 open findings include one critical and five high-severity findings; eight findings affect `prod-agentcore`. |
| Ownership & Accountability | 🟡 Needs Attention | 23 of 241 ownership-eligible assets lack a known owner, including four active pipeline jobs and one high-risk toolset. |
| Agent & Tool Surface | 🔴 Critical | A production remote MCP toolset exposes broad execution capability and has no owner; three agents share the affected pipeline instance. |
| Model & Dataset Posture | 🟡 Needs Attention | One deployed model has unverified provenance and license metadata; nine datasets have unknown license values. |
| Notebook & Pipeline Posture | 🟡 Needs Attention | A notebook file has a high secret-exposure finding, and four active pipeline jobs are ownerless. |
| Runtime Protection | 🔴 Critical | Two runtime applications have no profile assignment, including one production customer-facing assistant. |

## Inventory Overview

| Asset type | Count | Operational signal | Owner coverage |
| --- | ---: | --- | ---: |
| Agent | 18 | 12 production, 6 non-production | 17 / 18 |
| Toolset | 31 | 12 MCP, 11 platform-native, 8 API/plugin | 26 / 31 |
| Model | 42 | 13 deployed | 39 / 42 |
| Dataset | 27 | 9 have unknown license metadata | Not returned by current dataset query |
| NotebookFile | 96 | Derived from 11 notebook instances | 88 / 96 |
| PipelineJob | 54 | 41 active; derived from 9 pipeline instances | 48 / 54 |
| **Total** | **268** | Four connected environments | **218 / 241 eligible** |

| Environment | Assets | Open findings | Critical / High |
| --- | ---: | ---: | ---: |
| `data-science-prod` | 91 | 7 | 0 / 2 |
| `prod-agentcore` | 78 | 8 | 1 / 2 |
| `ml-platform-prod` | 63 | 6 | 0 / 1 |
| `sandbox` | 36 | 2 | 0 / 0 |

Asset concentration is highest in `data-science-prod` (34.0%). The 96 `NotebookFile` records map to 11 parent `NotebookInstance` values returned on those files; notebook instances were not queried as a standalone inventory type. Pipeline-instance coverage was derived in the same way from jobs, agents, and toolsets.

## Findings & Exposure

| Severity | Open findings | Primary affected resources |
| --- | ---: | --- |
| Critical | 1 | Toolset |
| High | 5 | Runtime application, NotebookFile, Model, PipelineJob, Agent |
| Medium | 11 | Toolset, Dataset, NotebookFile, PipelineJob |
| Low | 6 | Mixed inventory |

### Highest-impact findings

1. **`NOMA-AISPM-1042` - Remote MCP toolset permits broad execution without an accountable owner (Critical)**  
   **Target:** Toolset `support-agent-tools` in `prod-agentcore`  
   **Evidence:** `kind=MCP`, `executorType=REMOTE`, `status=ACTIVE`, owner empty; shared by three production agents.  
   **Risk and impact:** A compromised or manipulated agent could invoke a broad tool surface with unclear accountability and a production blast radius.  
   **Remediation returned by Noma:** Assign an accountable owner, restrict the exposed tools to the minimum required set, validate tool authorization, and retest the toolset before re-enabling broad access.

2. **`NOMA-AISPM-0987` - Production AI application has no runtime protection profile (High)**  
   **Target:** Runtime application `customer-support-assistant` in `prod-agentcore`  
   **Evidence:** The application record has no `profileId`; the application is customer-facing.  
   **Risk and impact:** Prompt attacks, sensitive-data leakage, and unsafe responses may not be evaluated by the configured AI-DR controls.  
   **Remediation returned by Noma:** Assign an approved production profile and validate the required detector and response-channel configuration.

3. **`NOMA-AISPM-1019` - Potential credential material in a notebook artifact (High)**  
   **Target:** `NotebookFile` `/experiments/churn_eval.ipynb` in `data-science-prod`  
   **Evidence:** Open secret-exposure finding; file is owned and was modified 18 days ago.  
   **Risk and impact:** Credential reuse or notebook sharing could expose access to downstream data or model services.  
   **Remediation returned by Noma:** Revoke and rotate the affected credential, remove it from current and historical notebook content, and replace it with the approved secret provider.

4. **`NOMA-AISPM-0951` - Deployed model provenance and license are unverified (High)**  
   **Target:** Model `claims-triage-bert-v3` in `ml-platform-prod`  
   **Evidence:** `isDeployed=true`; source is external; license value is unknown; owner is present.  
   **Risk and impact:** The organization may be unable to validate supply-chain integrity or acceptable production use.  
   **Remediation returned by Noma:** Verify the source artifact and license, record the approved provenance, and redeploy from the trusted registry.

5. **`NOMA-AISPM-1033` - Active training pipeline has no owner (High)**  
   **Target:** `PipelineJob` `nightly-fraud-retrain` in `data-science-prod`  
   **Evidence:** `isActive=true`; creator is a service identity; owners list is empty.  
   **Risk and impact:** Security findings and operational changes may have no accountable responder for a production model pipeline.  
   **Remediation returned by Noma:** Assign a service owner and escalation group, then review the job's data, model-output, and secret access.

Finding URLs are intentionally omitted from this synthetic sample. A live Power run includes returned Noma URLs when available.

## Ownership & Accountability

Ownership is known for 218 of 241 assets whose current Noma inventory schema exposes owner data. The 23 gaps comprise one agent, five toolsets, three models, eight notebook files, and six pipeline jobs. Four of the six ownerless pipeline jobs are active, and the critical `support-agent-tools` toolset has no owner. Dataset ownership is not scored because the current dataset inventory query does not return an owner field.

The immediate accountability gap is concentrated in production rather than evenly distributed: 14 of the 23 ownerless assets are in `prod-agentcore` or `data-science-prod`.

## Agent & Tool Surface

The tenant has 18 agents from four vendors and 31 toolsets:

- 12 toolsets are MCP-based; seven are remote and five are local/platform-managed.
- 11 toolsets are platform-native and eight are API or plugin integrations.
- 27 toolsets are active, three are inactive, and one is deprecated.
- Three production agents share the pipeline instance associated with `support-agent-tools`.
- Five toolsets have no accountable owner; two of those are active in production.

The critical concern is not the presence of MCP itself. It is the combination of a remote active toolset, broad capability, shared production use, and missing accountability.

## Model & Dataset Posture

Thirteen of 42 models are deployed. Twelve deployed models have known owners; `claims-triage-bert-v3` has an owner but carries the high provenance/license finding. Framework and source metadata are present for 39 models, while three legacy models have incomplete framework metadata.

The tenant has 27 datasets across the four environments. Eighteen have a known license value and nine report an unknown license. No critical finding targets a dataset, but two medium findings concern retention metadata. Dataset ownership is not assessed because it is unavailable from the supported inventory query.

## Notebook & Pipeline Posture

Noma returned 96 `NotebookFile` records associated with 11 parent notebook instances. Eight files are ownerless, and six files have not been modified for more than 90 days. The 90-day stale threshold is a report heuristic, not a Noma policy. The highest-risk notebook is `/experiments/churn_eval.ipynb`, which carries the open high secret-exposure finding.

Noma returned 54 `PipelineJob` records associated with nine pipeline instances. Forty-one jobs are active. Six jobs lack owners, including four active jobs; `nightly-fraud-retrain` carries the open high finding. No unsupported standalone inventory listing was inferred for `NotebookInstance` or `PipelineInstance`.

## Runtime Protection

Ten of 12 runtime applications have an assigned profile ID. The Power retrieved detector and channel detail for the production default profile and the restrictive sensitive-data profile because those settings affected the assessment. Both inspected profiles are active and have configured input and output detection channels.

Two applications have no profile assignment:

- `customer-support-assistant` - production, customer-facing, associated with high finding `NOMA-AISPM-0987`
- `benefits-copilot-staging` - staging, internal evaluation

An assigned profile is evidence of configuration, not proof that every runtime request is protected or that the controls are effective. This report does not claim compliance or absence of risk.

## Top 3 Risks

1. **Broad production MCP exposure without ownership** - `NOMA-AISPM-1042` affects an active remote toolset shared by three production agents, creating a concentrated execution and accountability risk.
2. **Incomplete runtime protection on known applications** - Two of 12 applications have no profile assignment, including a customer-facing production assistant.
3. **Production asset governance gaps** - A notebook credential finding, an unverified deployed model, and four active ownerless pipeline jobs create avoidable supply-chain and response risk.

## Top 3 Positive Signals

1. **Complete supported inventory and finding retrieval** - All pagination completed across six inventory types and open findings, supporting exact point-in-time counts.
2. **Strong, though incomplete, ownership coverage** - 218 of 241 ownership-eligible assets (90.5%) have a known owner.
3. **Most runtime applications have a configured profile** - 10 of 12 applications have an assigned profile, and the two materially relevant profiles inspected contain input and output detector channels.

## Recommended Actions

| Priority | Accountable role | Action | Evidence / success condition |
| --- | --- | --- | --- |
| IMMEDIATE | Agent platform owner | Restrict and reauthorize `support-agent-tools`; assign a named owner before broad access is restored. | `NOMA-AISPM-1042` closed or accepted through the customer's approved exception process; least-privilege tool list verified. |
| IMMEDIATE | AI runtime security owner | Assign and validate an approved production protection profile for `customer-support-assistant`. | Application has the intended `profileId`; detector and response channels are reviewed; `NOMA-AISPM-0987` is resolved. |
| IMMEDIATE | Data science platform owner | Revoke and rotate the notebook credential, remove exposed material, and adopt the approved secret provider. | `NOMA-AISPM-1019` resolved and no affected credential remains valid. |
| SHORT-TERM | Model governance lead | Verify provenance and licensing for `claims-triage-bert-v3` and nine datasets with unknown license metadata. | Model is sourced from the trusted registry; approved license/provenance evidence is recorded. |
| SHORT-TERM | ML platform lead | Assign owners and escalation groups to the four active ownerless pipeline jobs. | Every active production job has a named owner and operational escalation path. |
| SHORT-TERM | AI platform owner | Review the remaining ownerless agents, toolsets, models, notebooks, and pipelines, prioritizing the 14 production gaps. | Ownership coverage reaches the customer-approved target and no critical/high asset is ownerless. |
| MONITOR | AI security program owner | Re-run the Power after remediation and compare open severity, ownership, and runtime-profile coverage. | No open critical findings, no unassigned production applications, and material high findings have documented disposition. |

The Noma MCP surface used for this report is read-only. These are recommended actions; the Power did not change any asset, finding, connector, policy, profile, or tenant configuration.

## Data Sources & Confidence

| Source | Scope queried | Pages / completion | Confidence or gap |
| --- | --- | --- | --- |
| Noma inventory | `agent`, `toolset`, `model`, `dataset`, `notebook_file`, `pipeline_job`; `take=100`; all environments | 6 pages total; complete | High for returned fields. Notebook and pipeline instances were derived from parent fields, not standalone lists. |
| Noma open findings | `status=["OPEN"]`; `take=100`; all environments | 1 page; 23 / 23 complete | High for point-in-time open findings. |
| Runtime applications | All applications | 1 call; 12 / 12 complete | High for application-to-profile assignment. |
| Runtime profiles | Profile list plus detail for two decision-relevant profiles | List complete; 2 profiles inspected in detail | Moderate for tenant-wide detector configuration because other assigned profiles were not expanded. |
| Noma audit logs | Not queried | Not assessed | No change-history or remediation-timing conclusion was made. |

### Evidence boundaries

- **Confirmed synthetic Noma evidence:** Inventory records, open findings, owner fields, application profile assignments, and the two inspected profile configurations described above.
- **Report heuristic:** Notebook files older than 90 days are labeled stale for prioritization.
- **Analyst inference:** Shared use of the critical toolset increases blast radius; unknown provenance/license metadata raises governance risk.
- **Most material data gap:** Detector and channel detail was not expanded for every assigned runtime profile. The report therefore assesses assignment coverage completely but does not claim complete effectiveness coverage.

---

**Sample only - not a customer assessment.** A live Noma AI-SPM Report is tenant-scoped, time-stamped, and based solely on data returned to the authenticated user by Noma's managed MCP service.
