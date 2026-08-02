# Noma AI-SPM Report - Official Kiro Power Candidate

**AWS publication review package**  
**Prepared:** July 28, 2026  
**Publisher:** Noma Security  
**Repository:** https://github.com/nomasec-solutions/noma-ai-spm-report-kiro-power  
**Managed MCP endpoint:** https://mcp.noma.security/mcp

## Publication objective

Noma Security is working with AWS to make **Noma AI-SPM Report** available as an official Kiro Power. This package is the canonical publication candidate for AWS technical, security, product, and catalog review.

The target outcome is an official Noma-authored listing in Kiro's Powers catalog that gives users a single trusted installation path. Catalog installation will provision the managed Noma MCP connection and reporting guidance together; the user will only need to complete browser authentication.

**Current status:** Complete candidate package, ready for AWS review. It is not yet represented as an approved catalog listing. During review, evaluators can import the official Noma repository or the included ZIP. After approval, public instructions should point users to the official Kiro catalog listing rather than sideloading.

## Executive overview

The Noma AI-SPM Report Power gives Kiro an on-demand, tenant-scoped AI security posture reporting capability. It answers three practical questions:

1. What AI assets does the selected Noma tenant have?
2. Where is exposure concentrated across those assets?
3. What should security and engineering teams do next?

The Power combines Kiro steering with Noma's managed remote MCP server. In the target official experience, a user discovers the Noma-published Power in Kiro, selects **Install**, completes browser authentication, and asks for an AI-SPM report. Kiro then queries authorized Noma data, follows pagination, evaluates coverage and confidence, and produces an executive-ready report with evidence-backed actions.

## Why this is a strong Kiro and AWS use case

- **Dynamic expertise:** Kiro activates the Power when users ask about Noma, AI-SPM, AI inventory, posture, agents, MCP, models, datasets, notebooks, pipelines, or runtime protection.
- **Managed integration:** The Power connects to Noma's hosted Streamable HTTP MCP endpoint; it does not install or execute a local MCP package.
- **AgentCore-backed service:** The customer MCP path uses CloudFront, Amazon Bedrock AgentCore Gateway, an authenticated request interceptor, and an AgentCore Runtime running the Noma FastMCP server.
- **Enterprise identity and tenancy:** Browser OAuth establishes the user identity. The runtime resolves authorized tenant membership and enforces the active tenant for every business query.
- **Actionable output:** The result is not a raw data dump. It includes overall status, seven posture dimensions, metrics, risks, positive signals, prioritized actions, and explicit data-confidence notes.

## User experience

### Target official catalog experience

1. Open Kiro's Powers catalog and select the official **Noma AI-SPM Report** listing published by Noma Security.
2. Select **Install**. Kiro loads `POWER.md` and configures the bundled `noma` MCP endpoint.
3. Complete browser authentication with the user's Noma account.
4. Ask: `Generate a complete Noma AI-SPM report for my active tenant.`
5. The Power confirms tenant scope, retrieves Noma data, and returns the report in chat. It writes a Markdown artifact only when explicitly requested.

### AWS review path before publication

Import `https://github.com/nomasec-solutions/noma-ai-spm-report-kiro-power` as a custom Power, or unpack the included `noma-ai-spm-report-power.zip` and import its folder. This path exists only for review and pre-publication validation; the target public experience is the official catalog listing.

No API keys, client secrets, package installation, Slack, email, CRM, meeting intelligence, observability, or product-analytics dependency is required.

## Data and capabilities

The report uses the following curated Noma MCP capabilities:

| Capability | Data used in the report |
| --- | --- |
| Tenant session | Authorized tenant discovery and active-tenant selection |
| AI inventory | Agents, toolsets, models, datasets, notebook files, and pipeline jobs |
| Posture findings | Open findings, severity, policy, affected resource, risk, impact, remediation, and environment |
| Ownership | Owner coverage for entity types whose public query returns owners |
| Runtime protection | AI-DR applications, assigned profile IDs, profile metadata, detectors, and channels |
| Audit activity | Optional actor, action, product-area, event-type, and date context |

The Power follows cursor pagination and states whether each population is complete. It uses exact counts only for complete populations and labels unsupported or unavailable data as a coverage gap rather than zero.

## Report output

Every report provides:

- An overall status: `CRITICAL`, `NEEDS ATTENTION`, or `HEALTHY`.
- Seven scored dimensions: Inventory Coverage; Findings and Exposure; Ownership and Accountability; Agent and Tool Surface; Model and Dataset Posture; Notebook and Pipeline Posture; Runtime Protection.
- Executive metrics and an inventory overview.
- The top three risks and top three evidence-backed positive signals.
- Five to seven prioritized actions with an owner role, evidence, and success condition.
- A source and confidence appendix covering filters, pages retrieved, completeness, and material gaps.

The Power never treats a clean partial sample as healthy and never claims compliance, safety, or absence of risk.

The review bundle also includes `Noma-AI-SPM-Sample-Report.pdf` and its Markdown source. The sample shows the expected end-to-end Power output using an explicitly fictional tenant and synthetic evidence; it contains no customer data.

## Architecture

```text
Kiro + Noma Power
        |
        | Streamable HTTP MCP + browser OAuth
        v
CloudFront / mcp.noma.security
        |
        v
Amazon Bedrock AgentCore Gateway
  - JWT authorizer
  - request identity interceptor
        |
        v
Amazon Bedrock AgentCore Runtime
  - FastMCP server
  - tenant/session resolution
        |
        +--> DynamoDB active-tenant state
        +--> Secrets Manager managed tenant credentials
        +--> SSM identity configuration
        |
        v
Noma Platform API - tenant-scoped data
```

The downloadable Power contains only configuration and steering. All service execution and tenant-data access occur through Noma's managed MCP endpoint.

## Security and privacy model

- The bundled `mcp.json` contains only the public managed endpoint; it contains no credential or secret.
- The endpoint supports OAuth Dynamic Client Registration and authorization code flow with PKCE.
- The AgentCore gateway validates the inbound identity and scope before the request reaches the runtime.
- The runtime resolves only tenants authorized for the signed-in user.
- Tenant selection is stored in runtime-owned session state and does not mutate Noma customer data.
- Business tools are read-only. The Power cannot invoke raw GraphQL, trigger scans, change findings, administer connectors, or mutate runtime profiles.
- Tokens, managed tenant credentials, and raw identity-provider claims are not returned to Kiro.
- Report data remains in the conversation unless the user explicitly requests a workspace artifact.

## Power package

```text
POWER.md
mcp.json
steering/
  noma-ai-spm-report.md
  noma-mcp-tools.md
  report-template.md
```

- `POWER.md` defines discovery keywords, onboarding, safety boundaries, publisher, privacy, and support metadata.
- `mcp.json` configures `https://mcp.noma.security/mcp` with no secrets and no automatic tool approvals.
- `steering/noma-ai-spm-report.md` defines the end-to-end report workflow and scoring rules.
- `steering/noma-mcp-tools.md` documents the supported tool and field surface, pagination, and unsupported claims.
- `steering/report-template.md` standardizes the executive output.

## Validation performed

- Power metadata, internal references, and package structure validated.
- MCP JSON parsed and compared with the expected managed endpoint configuration.
- ZIP integrity and root layout verified.
- Noma OAuth protected-resource and authorization-server metadata reached successfully.
- Repository test suite: 22 tests passed.
- Ruff static checks passed.
- Git whitespace and patch checks passed.

## AWS publication readiness and requested collaboration

### Candidate readiness

- Canonical Noma-owned source repository and publisher metadata are present.
- `POWER.md`, remote `mcp.json`, steering guidance, privacy, terms, and support information are packaged.
- The MCP endpoint is managed, authenticated, tenant-scoped, and read-only for report operations.
- No local runtime, API key, package installation, or third-party data integration is required.
- Review archive, checksums, evaluation prompts, and architecture/security documentation are included.
- A polished synthetic sample report is included so reviewers can evaluate the output before connecting a Noma tenant.

### Requested AWS/Kiro review

1. Validate the official catalog installation and activation experience.
2. Validate remote MCP OAuth discovery, browser authentication, and tool availability in Kiro.
3. Review the Power metadata, discovery keywords, security boundary, privacy, support, and publisher presentation.
4. Confirm catalog eligibility and any remaining visual, legal, or technical submission requirements.
5. Publish the Power as the official Noma Security listing and coordinate launch timing with Noma.

## Suggested AWS evaluation prompts

```text
Generate a complete Noma AI-SPM report for my active tenant. Follow all pages and show coverage confidence.
```

```text
Assess our agent and MCP tool surface. Highlight open findings, owner gaps, and concentrated exposure by environment.
```

```text
Report model, dataset, notebook, and pipeline posture, then give me the five highest-priority actions.
```

```text
Review AI-DR application-to-profile coverage and explain any runtime protection gaps visible through Noma.
```

## Distribution and support

- **Target distribution:** Official **Noma AI-SPM Report** listing in Kiro's Powers catalog
- **Publisher and maintainer:** Noma Security
- **AWS review import:** `https://github.com/nomasec-solutions/noma-ai-spm-report-kiro-power`
- **AWS review archive:** `noma-ai-spm-report-power.zip` in this package
- **Privacy:** https://noma.security/privacy-policy/
- **Terms:** https://noma.security/terms-of-use/
- **Support:** https://noma.security/contact/

The Power and managed Noma MCP service are proprietary Noma Security offerings and are subject to the applicable Noma agreement. Until AWS approves publication, describe this package as an **official Kiro Power candidate**, not as an already published catalog Power.
