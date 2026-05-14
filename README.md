# Netflix Engineering Operations Portfolio Demo

Static, self-contained proof artifact for the Netflix **Systems Administrator 4, Engineering Operations** application.

This repository demonstrates how identity-driven engineering operations can reduce toil through workflow automation, API/integration thinking, evidence packaging, IAM/AuthZ models, observability, and AI-assisted documentation.

## What this demonstrates

- Workflow automation and reduce-toil thinking for enterprise SaaS and IAM operations.
- API/integration modelling with sanitized workflows and no private client data.
- IAM/AuthZ patterns: RBAC, SCIM, SAML/OIDC, ABAC/PBAC, PDP/PEP-style decision thinking.
- Evidence-grade engineering operations: runbooks, KPI dashboards, traceability, GO/NO-GO gates.
- AI-assisted documentation and validation discipline without hidden prompts, telemetry, or secrets.

## What this does not claim

- No Netflix internal systems or data are used.
- No production customer data, hostnames, domains, credentials, or secrets are included.
- This is not a backend service and does not call any live API.
- This is not proof of direct Google Workspace, Slack, Zendesk, or Workato production administration.
- Tool-specific gaps remain intentionally visible where experience is adjacent rather than direct.

## How to run

Open `index.html` locally in a browser.

The demo is intentionally static. It has no package manager, no build step, no external dependencies, no analytics, and no network requirement. If local browser restrictions prevent JSON fetches from `file://`, the page uses embedded fallback data while the `/data/*.json` files remain available for audit.

## Repository structure

```text
README.md
index.html
data/workflows.json
data/policies.json
data/incidents.json
docs/Netflix-alignment.md
docs/security.md
docs/limitations.md
```

## Evidence mapping

| Netflix signal | Demo surface |
|---|---|
| Reduce toil / workflow automation | `data/workflows.json`, Workflow cards |
| SaaS / enterprise service ownership | Runbook-style operating model and service boundaries |
| API integrations | API/integration patterns and evidence checkpoints |
| Monitoring / alerting | Incident and observability dataset |
| IAM/AuthZ protocols | Policy decision model with RBAC, ABAC/PBAC, SCIM/SAML/OIDC framing |
| GenAI tooling | AI-assisted documentation and validation workflow, with boundaries |

## Author

Plácido Estévez — Enterprise Identity & SaaS Automation Engineer
