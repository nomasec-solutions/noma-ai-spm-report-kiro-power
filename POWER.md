---
name: "noma-ai-spm-report"
displayName: "Noma AI-SPM Report"
description: "Generate executive-ready AI security posture reports from tenant-scoped Noma inventory, findings, ownership, agent and tool exposure, model and dataset posture, notebook and pipeline risk, and runtime protection."
keywords: ["noma", "ai-spm", "ai security", "security posture", "ai inventory", "agents", "mcp", "models", "datasets", "pipelines", "notebooks", "runtime protection", "risk report"]
author: "Noma Security"
---

# Noma AI-SPM Report

Use this Power to answer: "What AI assets does this Noma tenant have, where is risk concentrated, and what should the customer do next?"

The bundled `noma` MCP server is the only data source. Do not install packages, run helper scripts, or query Slack, email, meeting, CRM, observability, or product-analytics systems.

## Official distribution

This is the canonical Noma Security package being prepared with AWS for publication in the official Kiro Powers catalog.

- **During AWS review:** Install only from the Noma Security repository or the Noma-provided review archive.
- **After catalog publication:** Direct users to the official **Noma AI-SPM Report** listing in Kiro. Do not recommend unofficial forks or third-party repackaging.

The report workflow and managed MCP endpoint are the same in review and catalog installations.

## Onboarding

1. Confirm that Kiro provisioned and connected the bundled `noma` MCP server. Official catalog installation should configure it automatically; the AWS review package uses the same `mcp.json` configuration.
2. For a custom-import review build, first open and trust a Kiro workspace, then confirm **Kiro Agent: Configure MCP** is enabled in Kiro settings. Extract the archive into a stable folder named `noma-ai-spm-report` before importing that folder.
3. Complete the browser-based Noma sign-in when Kiro requests authentication. The managed endpoint supports Dynamic Client Registration and requires no manually supplied client ID or secret.
4. Confirm that the Noma tenant, inventory, issue, audit, runtime-application, and runtime-profile tools are available. Tool names may be namespaced by Kiro after installation.
5. Kiro may ask for trust separately for each namespaced tool on first use. Approve only the tenant-session and read-only reporting tools required by the requested report.
6. If the tools are unavailable, ask the user to connect or reauthenticate the Power and stop. Do not substitute a generic report or external web search for missing Noma evidence.

Never request access tokens, client secrets, or other credentials in chat or tool arguments.

## Steering

- For every Noma AI-SPM report, load and follow [`steering/noma-ai-spm-report.md`](steering/noma-ai-spm-report.md).
- Load [`steering/noma-mcp-tools.md`](steering/noma-mcp-tools.md) before querying data or when tool fields, pagination, filters, or supported entities matter.
- Load [`steering/report-template.md`](steering/report-template.md) before composing the final report.

## Operating boundary

- Keep the workflow read-only except for selecting the active authorized tenant in MCP session state.
- Do not trigger scans, mutations, raw GraphQL, connector administration, or runtime-profile changes.
- Render reports in chat by default. Write tenant data to a workspace file only when the user explicitly requests an artifact.
- Never claim compliance, safety, or absence of risk from a clean or partial report.

## License and support

Noma Security is the official publisher and maintainer of this Power. The Power and managed Noma MCP service are proprietary Noma Security offerings. Use is subject to the applicable Noma agreement and [Noma Terms of Use](https://noma.security/terms-of-use/).

- [Privacy Policy](https://noma.security/privacy-policy/)
- [Support and contact](https://noma.security/contact/)
- MCP server: `https://mcp.noma.security/mcp`
