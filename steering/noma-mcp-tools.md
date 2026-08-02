# Noma MCP tool and field map

Tool names may have a Kiro server or target prefix. Match the suffixes below.

## Tenant session

- `get_active_tenant`
- `list_available_tenants`
- `set_active_tenant(tenant_id)` — session selection only

## Inventory

Use `get_inventory(inventory_type, asset_id?, take=25, cursor?)`.

| Type | Useful report fields |
| --- | --- |
| `agent` | ID, name, description, type, vendor, version, pipeline instance, environment, created time, owners, hostname/endpoint metadata |
| `toolset` | ID, name, kind, vendor, type, status, executor type, version, address/repository when returned, owner, pipeline instance, environment, timestamps, metadata |
| `model` | ID/origin ID, name, type, source, kind, framework, version, license, deployed state, owners, tags, timestamps, environment |
| `dataset` | ID/origin ID, name, kind, license, description, timestamps, environment; owner is not returned by the current query |
| `notebook_file` | ID, name, path, link, timestamps, parent notebook instance, owners, environment |
| `pipeline_job` | ID/origin ID, name, kind, description, active state, creator, timestamps, parent pipeline instance, owners, environment |

`notebook` is accepted as an alias, but write `notebook_file` in reports.

## Findings

Use `get_issues(resource?, resource_type?, owner?, environment_id?, status?, last_seen?, take=25, cursor?)`.

Useful fields include ID, URL, title, policy ID, severity, status, description, remediation, environment, potential impact, risks, target resource type, typed target resource, and mapped framework metadata.

- `status` is an array when supplied. For open findings, pass `status=["OPEN"]`; never pass the scalar string `status="OPEN"`.
- `status` and `environment_id` are server-side filters.
- `resource`, `resource_type`, `owner`, and `last_seen` filter only each returned page. Do not use one filtered page for complete counts.
- For a complete report, page through open issues and group/filter locally.

## Runtime protection

- `list_runtime_applications(profile_id?)` — application IDs and assigned protection profile IDs
- `list_runtime_profiles` — profile metadata, default state, sensitivity, latency, and timestamps
- `get_runtime_profile(profile_id)` — detector and channel settings

An absent profile ID is reportable. Do not assume that a non-null profile is effective without inspecting relevant profile settings when the conclusion depends on them.

## Audit activity

Use `get_audit_logs(filters?, take=25, cursor?)` only when relevant. Filters include actor email, action display name, product category, event type, and created-at dates.

Audit events describe activity; they are not posture findings and do not prove remediation.

## Pagination and completeness

1. Request `take=100`.
2. Read `pageInfo.hasNextPage` and `pageInfo.endCursor`.
3. Continue with the cursor until `hasNextPage` is false.
4. Record pages retrieved and whether each population is complete.

Use `summary.total` as a cross-check where returned. Never substitute a total for the records needed to calculate ownership, exposure, or concentration.

## Unsupported claims

The current MCP surface cannot list notebook instances, pipeline instances, pipeline secrets, pipeline users, individual tools, or software dependencies as standalone inventory. These may appear as issue target types. It also cannot trigger scans, mutate Noma configuration, or run raw GraphQL.
