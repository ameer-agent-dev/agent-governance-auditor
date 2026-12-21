# Stack-Specific Governance Checklist

Use this reference during Step 2 to match findings to concrete patterns in each stack.

## 1. n8n Workflow JSON

- **Pillar 1 (Permission Walls):** Inspect AI Agent sub-nodes and connected tool nodes. Flag if Gmail `Send`, Slack `Post`, HTTP `DELETE/PUT`, or database `UPDATE/DELETE` nodes are wired to an agent meant to draft or triage.
- **Pillar 2 (Credentials):** Check credential names across nodes. Flag reused personal/admin credentials across unrelated production workflows, hardcoded Bearer tokens in HTTP Request headers, or missing environment separation.
- **Pillar 3 (PII Egress):** Trace fields entering LLM/AI nodes (`OpenAI`, `Anthropic`, `Gemini`, `AI Agent`). Flag raw `email`, `phone`, `address`, `ssn`, or full CRM records passed without a prior `Code` or `Set` redaction node.
- **Pillar 4 (Observability & Owner):** Check for a workflow sticky note naming an `Owner`, an Error Trigger / execution log branch recording `input -> decision -> action` (sanitized), and a stated log retention window.
- **Pillar 5 (HITL):** Verify Wait/Webhook approval nodes before external sends/writes, and check whether approval outcomes (`approved / edited / rejected`) are logged.

## 2. MCP Servers (FastMCP / TypeScript MCP SDK)

- **Pillar 1 (Permission Walls):** Annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`) are advisory only. Flag any server that relies on annotations or tool descriptions instead of server-side auth/scope checks or separate read-only vs. write server profiles.
- **Pillar 2 (Credentials):** Verify OAuth/API tokens are scoped to least privilege, injected via environment/secrets manager (never committed or logged), and isolated per blast-radius tier.
- **Pillar 3 (PII Egress):** Check tool return payloads for raw PII or secrets leaked back into model context. Require allowlist field projection instead of returning full database rows.
- **Pillar 4 (Observability & Owner):** Check for middleware logging caller identity, tool name, sanitized argument summary, decision/allow status, and side-effect outcome with retention bounds.
- **Pillar 5 (HITL):** Flag destructive or external-facing tools that lack elicitation, confirmation tokens, or dry-run preview modes.

## 3. Python / LangGraph / Cloudflare Agents SDK

- **Pillar 1 (Permission Walls):** Verify tools bound to the model (`bind_tools`, `create_deep_agent`, `@callable`) exclude destructive operations when draft-only, and enforce authorization in application/tool code rather than system prompts.
- **Pillar 2 (Credentials):** Check Wrangler bindings/secrets or Python `.env` usage; flag overly broad API keys shared between read-only agents and write workers.
- **Pillar 3 (PII Egress):** Check for deterministic pre-model middleware or state-preprocessing nodes that scrub/tokenize PII before external provider calls.
- **Pillar 4 (Observability & Owner):** Check for structured tracing (`diagnostics_channel`, LangSmith/OTel, or JSONL audit logger) capturing `input -> state decision -> tool action` with sanitized payloads and a named owner in README/metadata.
- **Pillar 5 (HITL):** Inspect LangGraph `interrupt` or Agents SDK `needsApproval` flows. Flag missing replay/idempotency protection on resume and missing approve/edit/reject counters (trigger spot-audit if 10+ consecutive runs show 100% unedited approvals).

## 4. Gemini `SKILL.md` Packages

- **Pillar 1 (Permission Walls):** Verify an explicit Role Contract, Authority Rung (e.g., `Draft Only`), and Tier 1 Guard Disclosure stating prompt rules are not a security lock.
- **Pillar 2 (Credentials):** Confirm zero embedded API keys, tokens, or private URLs in `SKILL.md` or `references/`.
- **Pillar 3 (PII Egress):** Check for a pre-paste PII redaction notice when the skill processes private client messages, logs, or prospect data.
- **Pillar 4 (Observability & Owner):** Check for owner/version metadata and explicit verification/audit output fields for any skill that drives external actions.
- **Pillar 5 (HITL):** Confirm explicit human approval gates before any skill update, external post, message send, or file overwrite.

## Severity Classification Guide

- **Critical:** Active secret exposure, unguarded destructive/send tool on a draft-only agent, or raw high-risk PII sent directly to external models with zero redaction.
- **High:** Shared admin credentials across blast-radius tiers, missing HITL gate on external side effects, missing run-level audit logging on production write agents, or 100% unedited approval rubber-stamping over 10+ runs.
- **Medium:** Missing named owner documentation, unbounded log retention, missing dry-run/idempotency notes, or incomplete `SKILL.md` guard disclosures.
