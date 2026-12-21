# agent-governance-auditor

[![skills.sh](https://skills.sh/b/ameer-agent-dev/agent-governance-auditor)](https://skills.sh/ameer-agent-dev/agent-governance-auditor)

A pre-production governance auditor for AI agents and automations. Paste an n8n workflow JSON, an MCP server schema or codebase, a Python, LangGraph, or Cloudflare agent repo, or a `SKILL.md` file, and it checks five concrete safety pillars before you ship.

## What It Checks

Every audit runs against the same five pillars:

1. **Hard permission walls:** Flags destructive, write, send, or delete tools attached to read-only or draft-only agents. It doesn't treat system-prompt wording ("only draft") or advisory tool annotations as real enforcement.
2. **Credential and blast-radius scoping:** Catches shared admin keys, hardcoded secrets, and missing separation between `readonly-prod`, `draft-only`, and `dev` credentials.
3. **PII and data egress boundaries:** Traces raw emails, phone numbers, client names, financial records, or tokens heading to external LLM calls or third-party webhooks without deterministic pre-call redaction.
4. **Run-level observability and ownership:** Checks for a named human owner, sanitized `input -> decision -> action` run logs, and bounded retention.
5. **HITL approval-fatigue checks:** Reviews human-in-the-loop gates and approval logs for missing external-action gates, missing `approved / edited / rejected` tracking, or 100% unedited rubber-stamping across 10 or more runs.

Output is a severity-ranked report (`Critical`, `High`, `Medium`) with exact node, tool, or file citations and minimal remediation fixes. Any pillar whose underlying config or log wasn't supplied is marked `NOT INSPECTED` so nothing passes silently.

## When to Use (and Skip)

- **Use it** before deploying an n8n workflow, MCP server, LangGraph or Cloudflare agent, or acting skill to production, or during a routine governance review.
- **Skip it** for general web-app OWASP code reviews, open-source license audits, or building new workflows from scratch.

## Install

Install with the skills CLI in Claude Code, Cursor, Codex, Gemini CLI, OpenCode, or Antigravity:

```bash
npx skills add ameer-agent-dev/agent-governance-auditor
```

Preview discovered metadata before installing:

```bash
npx skills add ameer-agent-dev/agent-governance-auditor --list
```

You can also use it directly in chat by pasting `SKILL.md` and `references/governance-checklist.md` along with the workflow JSON, tool schema, or agent code you want audited.

## Included Files

- `SKILL.md`: Core 5-pillar audit workflow, untrusted-data boundary, severity report format, and completion checklist.
- `references/governance-checklist.md`: Stack-specific checks for n8n JSON, FastMCP and TypeScript MCP servers, Python / LangGraph / Cloudflare Agents SDK, and Gemini `SKILL.md` packages.
- `LICENSE`: MIT License.

## License

MIT License. See [LICENSE](LICENSE).
