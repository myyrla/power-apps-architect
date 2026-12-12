# Power Apps Architect

An [Agent Skill](https://agentskills.io) that helps AI agents build complete Microsoft Power Apps canvas screens as paste-ready Code View YAML, write and debug Power Fx, and review code with structured reports. It also covers app foundation, SharePoint and Dataverse data patterns, requirements and architecture.

It is opinionated about one thing above all: **not inventing**. Power Apps fails quietly when a property name, control version, column or separator is guessed, so the skill makes the agent separate confirmed facts from assumptions and report how far the code has actually been validated.

## What it does

| You ask for | You get |
|---|---|
| "Here's a system whose style I like. My app tracks equipment loans: anyone can request, a manager approves, overdue loans turn red" | The screen built in that style with your rules applied, delivered straight away as one YAML block plus the formulas and fictitious data it needs, and an optional visual preview |
| "Build this screen from the attached mockup" | A visual analysis, a full control hierarchy as one YAML block to paste on an empty screen, prerequisites, test steps and known limitations |
| "Write App.OnStart / App.Formulas / App.OnError for my app" | Complete global properties with documented variables, collections and design tokens |
| "Save this record and log the change to an audit list" | A Patch flow that never shows success before it is confirmed and handles partial failure |
| "My gallery doesn't show all records" | A delegation diagnosis for that connector and expression, and a corrected query |
| "Studio rejects this YAML" | A classified diagnosis (syntax, schema, version, property, type, Power Fx, dependency, format) and the complete corrected YAML |
| "Review my App.OnStart" | A Markdown report with findings rated by severity and confidence, a fix plan and a test plan |

It replies in the user's language and handles both en-US and comma-decimal locales (pt-BR and others): `;` and `;;` in the formula bar, en-US separators in serialized YAML.

## How it compares to Microsoft's canvas apps plugin

Microsoft publishes an official canvas apps plugin (`microsoft/power-platform-skills`) that writes `.pa.yaml` through an authoring MCP server, validates it and syncs it into a live coauthoring session in Power Apps Studio. If your environment allows it, that plugin gives you real validation instead of copy and paste.

This skill is for the cases where that setup is not available or not wanted:

| | This skill | Microsoft's plugin |
|---|---|---|
| Setup | None; works in any chat with the skill installed | .NET SDK, an MCP-capable coding agent, an existing saved app, coauthoring enabled and Studio left open |
| Delivery | YAML you paste in Code View, plus formulas for global properties | Changes applied to the app in the coauthoring session |
| Validation | Static review; you confirm the paste | Validated by the authoring server |
| Also covers | Code reviews with reports, Power Fx debugging, paste-error diagnosis, requirements and architecture | Building and editing apps, adding data sources |

The two can be used together: this skill for design, review and debugging, the plugin to apply changes when it is available.

## Validation honesty

Generated code is labelled with what has actually been checked:

`DRAFT` → `STATIC_REVIEWED` → `DOCS_CHECKED` → `SCHEMA_CHECKED` → `PASTE_CONFIRMED` → `FUNCTIONALLY_TESTED` → `VISUALLY_VALIDATED` → `PRODUCTION_VALIDATED`

The agent cannot run Power Apps Studio, so anything past `DOCS_CHECKED` depends on you pasting and testing.

## Structure

```
power-apps-architect/
├── SKILL.md                         routing and rules that apply to every task
├── references/
│   ├── requirements.md              discovery, IDs, acceptance criteria
│   ├── architecture.md              app type, SharePoint vs Dataverse, state, screens, ADRs
│   ├── foundation.md                App.Formulas, OnStart, StartScreen, OnError
│   ├── visual-to-screen.md          image or mockup to control hierarchy
│   ├── yaml-code-view.md            Code View vs .pa.yaml, control catalog, paste strategy, paste errors
│   ├── power-fx.md                  locale, scope, delegation, dates, writes, errors, diagnosis
│   ├── data-integration.md          SharePoint types, two-list writes, Dataverse, Power Automate
│   ├── ui-patterns.md               responsive layouts, menus, modals, dynamic SVG, accessibility
│   └── code-review.md               severity and confidence, verdicts, fix and test plans
└── assets/
    ├── screen-delivery-template.md
    ├── review-report-template.md
    └── project-context-template.md
```

The agent loads only `SKILL.md` when the skill triggers and reads a reference file only when the task needs it.

## Install

The skill is the `power-apps-architect` folder. Download `power-apps-architect.zip` from the [latest release](../../releases/latest), or clone this repository. It follows the open [Agent Skills](https://agentskills.io) format and contains only Markdown, so the same folder works on every platform below.

| Platform | How to install |
|---|---|
| Claude Code | Copy the folder to `~/.claude/skills/` (all projects) or `.claude/skills/` in a project |
| Claude apps | Upload the zip as a custom skill, if your plan and organization allow it |
| ChatGPT | Add the zip as a skill, where skills are available for your plan |
| OpenAI Codex | Copy the folder to `~/.agents/skills/` or `.agents/skills/` in a project |
| GitHub Copilot (VS Code agent mode, Copilot CLI, cloud agent) | Copy the folder to `.github/skills/` in a repository or `~/.copilot/skills/`; Copilot also reads `~/.claude/skills/` |
| Microsoft 365 Copilot Chat | Upload the zip as a personal skill |
| Copilot Studio | Open the agent, go to Build, then Skills, then Upload a skill, and choose the zip. Requires the new agent experience with an agent on the GitHub Copilot harness |
| Other Agent Skills tools | Put the folder wherever the tool loads skills from |

Upload the zip rather than `SKILL.md` alone: the reference files and templates are what make the skill work.

### What depends on the platform

- **Reading the reference image** needs a model with vision and a place to attach images.
- **Visual preview and file delivery** depend on the visual and file tools each platform offers; without them, the YAML comes back in the chat.
- **When the skill triggers** is decided by each platform from the description, so test the same request (an image plus business rules) where you plan to use it.

## Getting the best results

1. **Give it a sample from your own Studio.** Control versions vary between tenants. Select a control, right-click, *View code*, *Copy code*, and paste it in the chat. One sample per control family is enough. Use a control from a blank test screen or sanitize its formulas first (see Data handling).
2. **Keep a project context file.** Start from `assets/project-context-template.md` with your data sources, screens, globals and design tokens, using aliases for anything confidential.
3. **Tell it the outcome of every paste.** "Pasted fine" or the exact error message both become evidence for the next answer.

## Data handling

The skill works from structure, not from data. Before sending anything to the agent, especially from a company app, remove or replace:

- real people, e-mails, records and attachments;
- tenant IDs, environment IDs, GUIDs, internal domains and URLs;
- confidential names of lists, tables, columns, connections and flows;
- logos, client names and any data visible in screenshots;
- secrets, tokens, keys, connection strings and production exports.

When the code needs internal names, use an **alias map**: keep a private table that maps fictitious names (`Requests`, `AuditLog`, `Status`) to the real ones, give the agent only the aliases, and swap them back before pasting. Check your organization's policy on sharing internal systems with AI tools before using real structure.

The skill itself is instructed to ask only for structure, never for records or credentials, to avoid repeating sensitive values you paste by mistake, and to reproduce only the layout and style of screenshots, never their content.

## Contributing

The most valuable contribution is evidence: YAML copied from Studio for controls not yet in the catalog in `references/yaml-code-view.md` (ComboBox, Form, modern controls, Table, charts, component definitions), with the control version, the date and whether the paste worked. Please remove any company data, names and e-mails before submitting.

## Disclaimer

All names, data and examples are generic and fictitious. The examples were not executed while the skill was written; treat them as starting points and test in a development environment.

Not affiliated with or endorsed by Microsoft. Power Apps, Power Fx, Power Automate, Dataverse and SharePoint are trademarks of Microsoft Corporation.

## License

MIT
