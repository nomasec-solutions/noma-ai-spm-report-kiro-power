# Noma AI-SPM Report

Build one honest, actionable assessment that answers: "What AI assets does this tenant have, where is risk concentrated, and what should the customer do next?"

Use only the connected Noma MCP server. Do not install packages, run helper scripts, query external systems, or require Slack, email, meeting, CRM, observability, or product-analytics data.

If the Noma tools are unavailable, ask the user to connect or reauthenticate the Power and stop. Do not replace missing Noma evidence with a generic security report.

## 1. Establish scope

- Default to the active tenant, all environments, all supported inventory types, open findings, and a point-in-time snapshot.
- Use a user-supplied environment, owner, resource type, or date scope when provided.
- Use the last 30 days only for optional audit activity unless the user requests another window.
- State the scope and generated timestamp at the top of the report.

## 2. Confirm the tenant

1. Call `get_active_tenant`.
2. If no tenant is active, call `list_available_tenants`.
3. If exactly one tenant is available, call `set_active_tenant` for it.
4. If multiple tenants are available, ask which authorized tenant to use before retrieving platform data.
5. Confirm the selected tenant in the report.

`set_active_tenant` changes session state only. Never request credentials or place secrets in tool arguments or report files.

## 3. Collect Noma data

Read `resource://noma-aispm-mcp-reporting` when the client exposes MCP resources. Then use [noma-mcp-tools.md](noma-mcp-tools.md) as the exact tool and field guide.

For a tenant-wide report:

1. Page through `get_inventory` with `take=100` for `agent`, `toolset`, `model`, `dataset`, `notebook_file`, and `pipeline_job`.
2. Page through `get_issues(status=["OPEN"], take=100)`.
3. Call `list_runtime_applications` and `list_runtime_profiles`. Retrieve individual profiles with `get_runtime_profile` only when detector/channel detail materially affects the assessment.
4. Call `get_audit_logs` only when the user requests change history or when a 30-day operational-activity section would add value.

Follow `pageInfo.endCursor` until `hasNextPage` is false. Prefer complete results; if server limits prevent completion, preserve the partial data and label every affected metric and conclusion as partial.

### Reconciliation gate

Before assigning a verdict or writing any finding count:

1. Count the retrieved finding rows locally by exact returned severity.
2. Confirm that the severity counts sum to the number of retrieved finding IDs.
3. Confirm that the retrieved row count matches `summary.total` when the server returns it and the population is complete.
4. Recompute every executive metric, dimension statement, and positive signal from those reconciled counts.

If any count disagrees, do not choose whichever value sounds plausible. Correct the calculation from the retrieved rows and disclose any unresolved discrepancy.

## 4. Derive health signals

Calculate only metrics supported by returned fields:

- Inventory totals by type, environment, vendor, kind, status, and platform.
- Open findings by severity, policy, resource type, environment, and target asset.
- Ownership coverage for assets that expose owners: agents, models, notebook files, pipeline jobs, and toolsets. Do not score dataset ownership when the returned dataset schema has no owner field.
- Agent and tool surface: agent vendors/types plus toolset kind, vendor, status, executor type, and owner.
- Model posture: deployed state, framework, source, license, environment, owner, and findings.
- Dataset posture: kind, license, environment, timestamps, and findings.
- Notebook and pipeline posture: parent instance, active state, creator/owners, timestamps, and findings.
- Runtime protection: application-to-profile assignment, applications without a profile ID, profile defaults, sensitivity, latency, detectors, and channels when retrieved.
- Freshness only when timestamps exist. Use 90 days as the default stale threshold and label it as a report heuristic, not a Noma policy.

Deduplicate by stable Noma asset or finding ID. Do not infer unsupported joins between entities. Preserve `NotebookFile` versus `NotebookInstance`, `PipelineJob` versus `PipelineInstance`, and `Toolset` versus `Tool`.

An empty runtime-application list proves that no runtime applications were returned or enrolled. It does not by itself prove a one-to-one mapping between every inventoried agent and a runtime application. Phrase agent-level runtime conclusions as a demonstrated-coverage gap unless the application data explicitly maps to those agents.

## 5. Score the assessment

Assign one overall status from the totality of evidence:

- **🔴 CRITICAL:** At least one open critical finding, systemic high-severity exposure across multiple assets or environments, or a material runtime-protection gap affecting known applications.
- **🟡 NEEDS ATTENTION:** Open high/medium findings, meaningful ownership gaps, stale or inactive assets with exposure, risky agent/tool concentration, or incomplete coverage that prevents a healthy conclusion.
- **🟢 HEALTHY:** All relevant pages are complete, no open critical/high findings are present, and no material ownership or runtime-protection gap is visible in the returned data.

Score each report dimension as `🟢 Healthy`, `🟡 Needs Attention`, `🔴 Critical`, or `⚪ Not Assessed`:

1. Inventory Coverage
2. Findings & Exposure
3. Ownership & Accountability
4. Agent & Tool Surface
5. Model & Dataset Posture
6. Notebook & Pipeline Posture
7. Runtime Protection

Give each dimension a one- or two-sentence evidence statement. Do not invent numeric thresholds. A clean partial sample cannot be healthy; mark it `⚪ Not Assessed` or `🟡 Needs Attention` and explain the gap.

## 6. Prioritize findings and actions

Identify:

- Top 3 risks, ranked by severity, blast radius, deployed/active state, and concentration.
- Top 3 positive signals, such as strong ownership coverage, protected runtime applications, no critical/high findings, or broad inventory visibility. Include only evidence-backed positives.
- Five to seven recommended actions with a priority, accountable role, concrete task, and evidence reference.

Use these priorities:

- `IMMEDIATE`: Address now or within 48 hours.
- `SHORT-TERM`: Address within the next one to two weeks.
- `MONITOR`: Track or validate during the next reporting cycle.
- `ESCALATION`: Escalate when the named condition occurs.

Recommendations may propose Noma or customer actions, but this MCP surface is read-only. Never claim that a finding, connector, policy, profile, or tenant object was changed.

## 7. Write the report

Follow [report-template.md](report-template.md). Render the report in chat by default. Save it as Markdown only when the user asks for a file or deliverable.

Make the report executive-readable while retaining verification detail:

- Put the verdict, drivers, and actions before long inventory tables.
- Use exact counts only for complete populations; write `at least N` for partial results.
- Attribute every risk and positive signal to Noma inventory, a Noma finding, a runtime profile, or audit activity.
- Include finding IDs and Noma URLs when returned.
- Call out silence and missing data explicitly. Unsupported or unavailable data is a coverage gap, not a zero.
- Separate Noma evidence from report heuristics and analyst inference.

## Guardrails

- Keep the workflow read-only except for active-tenant session selection.
- Do not trigger scans, mutations, raw GraphQL, connector administration, or runtime-profile changes.
- Do not write raw tenant data to the workspace unless the user requests a report artifact.
- Do not claim compliance, safety, or absence of risk from a clean report.
