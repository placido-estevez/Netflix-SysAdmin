# Limitations

This artifact is intentionally bounded.

## Direct gaps

- It does not demonstrate direct production administration of Google Workspace, Slack, Zendesk, or Workato.
- It does not prove production-grade Python, Go, Java, or Node.js application ownership.
- It does not implement MCP, RAG, or a real LLM integration.
- It does not call AWS or Netflix services.
- It does not include live IAM, SSO, IGA, PAM, or SaaS integrations.

## What it does demonstrate

- Static, auditable engineering-operations thinking.
- Workflow automation design.
- API and evidence-packaging logic.
- IAM/AuthZ decision modelling.
- Observability and incident triage structure.
- AI-assisted documentation and validation boundaries.

## Recommended next hardening

1. Add a small Node.js or Python CLI that validates the JSON files and prints a GO/NO-GO report.
2. Add unit tests for policy decisions and incident severity mapping.
3. Add GitHub Actions for JSON validation and static HTML linting.
4. Add a second demo focused on prompt-injection guardrails and context-window management.
