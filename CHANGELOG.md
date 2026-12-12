# Changelog

## 1.2.2 (2026-12-12)

- Power Automate: values that select a recipient (area, category, cost center) are validated against what the requester is authorized for. The approval example now takes the requester's area from an admin-maintained list and stops if the area on the request does not match.

## 1.2.1 (2026-12-12)

- Power Automate: approvers and other recipients must come from an authorized source the requester cannot edit, or be validated against one; the worked example now reads approvers from an admin-maintained list and stops if none is found. Added to the rules, the approvals guidance and the review checklist.
- Both skills: logs and notifications use a sanitized error record (reference ID, step, error code, error kind, short summary, record ID), never raw error messages, request bodies or record contents.
- Project context template: the alias mapping table was removed; the mapping to real names stays in a separate private file that is never shared.

## 1.2.0 (2026-12-12)

- New skill `power-automate-architect`: whether something belongs in a flow, integration patterns, trigger catalog and trigger conditions, loop prevention, concurrency, flows called from Power Apps (V2 trigger, response, 120-second limit, asynchronous patterns, breaking changes), Try/Catch/Finally, retries, idempotency, logging, limits, performance, expressions, build specifications, reviews and testing.
- `power-apps-architect`: new section and reference for when the app needs a flow, with the app-to-flow contract template and the Power Fx call; hands flow design to `power-automate-architect` when available.
- README: both skills, structure, install, related Microsoft tools.

## 1.1.2 (2026-12-12)

- Data handling: the skill asks only for structure, never for records or credentials, does not repeat sensitive values pasted by mistake, uses placeholders for environment-specific values, and reproduces only the layout and style of screenshots.
- README and project context template: what to remove before sharing, and an alias map for confidential names.

## 1.1.1 (2026-12-12)

- README: install steps for Claude Code, Claude apps, ChatGPT, OpenAI Codex, GitHub Copilot, Microsoft 365 Copilot Chat and Copilot Studio, plus what depends on each platform.

## 1.1.0 (2026-12-12)

- Fast path: a style image plus business rules goes straight to the full screen YAML, with formulas, fictitious data and assumptions, without approval stops.
- Optional visual preview built from the same plan as the YAML.
- README: comparison with Microsoft's canvas apps plugin.

## 1.0.0 (2026-12-11)

- First public version: one routing skill with nine reference files and three templates.
- Focus on building canvas screens as paste-ready Code View YAML, Power Fx development and technical code review, with supporting guidance on app foundation, data integration, requirements and architecture.
- Fully generic: no organization-specific patterns, names, rules or data.
