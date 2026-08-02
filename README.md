# Noma AI-SPM Report for Kiro

This repository contains Noma Security's official candidate package for the **Noma AI-SPM Report** Kiro Power. It connects Kiro to Noma's managed, tenant-scoped MCP endpoint and generates executive-ready AI security posture assessments from authorized Noma data.

The package is being reviewed with AWS for publication in the official Kiro Powers catalog. Until that listing is approved, AWS reviewers can import this public repository as a custom Power.

## Install for AWS review

1. In Kiro, open **Powers** and select **Add Custom Power**.
2. Choose **Import from GitHub** and enter:

   ```text
   https://github.com/nomasec-solutions/noma-ai-spm-report-kiro-power
   ```

3. Complete browser authentication with a Noma account.
4. Start a fresh Kiro session and ask:

   ```text
   Use the Noma AI-SPM Report Power and generate the complete executive-ready AI-SPM report for my active tenant. Follow pagination to exhaustion, include coverage and confidence, list the Noma MCP data sources used, and do not use external web search.
   ```

No local package, API key, client secret, or third-party data integration is required. The bundled [`mcp.json`](mcp.json) contains only Noma's public managed endpoint.

## What the Power reports

- AI inventory across agents, toolsets, models, datasets, notebook files, and pipeline jobs
- Open posture findings and exposure concentration
- Ownership and accountability coverage
- Agent and MCP tool surface
- Model, dataset, notebook, and pipeline posture
- AI-DR runtime application and protection-profile coverage
- Overall status, seven posture dimensions, prioritized risks, positive signals, recommended actions, and data-confidence notes

The workflow is read-only except for selecting the user's active authorized tenant in MCP session state.

## Repository layout

```text
POWER.md                         Power metadata, onboarding, and guardrails
mcp.json                         Managed Noma MCP endpoint configuration
steering/                        Reporting workflow, tool map, and report template
docs/                            AWS publication overview in Markdown, DOCX, and PDF
examples/                        Synthetic sample report in Markdown, DOCX, and PDF
dist/noma-ai-spm-report-power.zip  Shareable Power archive
SHA256SUMS.txt                   Checksums for review artifacts
```

## AWS review materials

- [Publication candidate overview](docs/Noma-AI-SPM-Official-Kiro-Power-Candidate-Overview.md)
- [Synthetic sample AI-SPM report](examples/Noma-AI-SPM-Sample-Report.md)
- [Power instructions](POWER.md)

The sample is entirely fictional and contains no customer data.

## Distribution and support

Noma Security is the publisher and maintainer. After catalog publication, users should install the official **Noma AI-SPM Report** listing directly from Kiro rather than third-party forks.

- [Privacy Policy](https://noma.security/privacy-policy/)
- [Terms of Use](https://noma.security/terms-of-use/)
- [Support and contact](https://noma.security/contact/)

The Power and managed Noma MCP service are proprietary Noma Security offerings. Use is subject to the applicable Noma agreement and Noma Terms of Use.
