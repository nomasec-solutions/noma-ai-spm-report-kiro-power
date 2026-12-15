# AGENTS.md

Rules for every AI coding agent working in this repository.

## No sensitive data in PRs, commits, or comments

Never put sensitive data in pull request titles, descriptions, or comments, in commit messages, or in issue text. That covers:

- secret values, tokens, passwords, and keys
- cloud account IDs, and ARNs or URLs that contain them
- internal IPs and hostnames
- customer and tenant names
- personal emails, and Slack or Okta user IDs
- raw logs or command output that contain any of the above

Refer to them by name instead: the secret's name or secrets-manager path, the environment alias (such as `prod` or `dev`), or a ticket or PR number. If a secret name or path contains a customer or tenant name, do not state it either: describe the secret generically or use the ticket number.

PR bodies are visible to everyone with repo access, get copied into Slack, Jira, and review bots, and GitHub keeps their edit history, so a leak cannot be fully removed.
