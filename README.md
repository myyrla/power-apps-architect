# Power Apps Architect

Two [Agent Skills](https://agentskills.io) for building Microsoft Power Platform solutions with AI agents:

- **`power-apps-architect`** builds complete canvas screens as paste-ready Code View YAML (including from a style image plus business rules), writes and debugs Power Fx, and reviews code with structured reports.
- **`power-automate-architect`** decides where each trigger belongs and what should run in a flow, designs cloud flows with error handling, retries and loop prevention, and reviews flows.

They work on their own and together: when an app needs a flow, the Power Apps skill defines the **app-to-flow contract** (inputs, outputs, mode, errors) and the Power Automate skill designs the flow behind it.

Both are opinionated about one thing above all: **not inventing**. Power Apps and Power Automate fail quietly when a property, control version, column, action or signature is guessed, so the skills make the agent separate confirmed facts from assumptions and report how far the work has actually been validated.

## What they do

| You ask for | You get |
|---|---|
| "Here's a system whose style I like. My app tracks equipment loans: anyone can request, a manager approves, overdue loans turn red" | The screen in that style with your rules applied, as one YAML block plus formulas and fictitious data; the approval and overdue reminders identified as flows, with the contract between app and flows |
| "Build this screen from the attached mockup" | A full control hierarchy as one YAML block to paste on an empty screen, prerequisites, test steps and known limitations |
| "Write App.OnStart / App.Formulas / App.OnError for my app" | Complete global properties with documented variables, collections and design tokens |
| "My gallery doesn't show all records" | A delegation diagnosis for that connector and expression, and a corrected query |
| "Studio rejects this YAML" | A classified diagnosis and the complete corrected YAML |
| "When a request is submitted, the manager must approve, and the requester gets an e-mail" | Where each trigger goes, a build-ready flow specification with Try/Catch, loop prevention and tests |
| "My app times out when it calls the flow" | Why (the 120-second limit), and an asynchronous design with the app and flow changes |
| "Review my App.OnStart" or "Review this flow" | A Markdown report with findings rated by severity and confidence, a fix plan and a test plan |

They reply in the user's language. The Power Apps skill handles en-US and comma-decimal locales (pt-BR and others): `;` and `;;` in the formula bar, en-US separators in serialized YAML.

## Structure

```
power-apps-architect/                 canvas apps
├── SKILL.md
├── references/
│   ├── requirements.md               discovery, IDs, acceptance criteria
│   ├── architecture.md               app type, SharePoint vs Dataverse, state, screens, ADRs
│   ├── foundation.md                 App.Formulas, OnStart, StartScreen, OnError
│   ├── visual-to-screen.md           image or mockup to control hierarchy
│   ├── yaml-code-view.md             Code View vs .pa.yaml, control catalog, paste strategy, paste errors
│   ├── power-fx.md                   locale, scope, delegation, dates, writes, errors, diagnosis
│   ├── data-integration.md           SharePoint types, two-source writes, Dataverse
│   ├── flow-contract.md              when the app needs a flow, the contract, the Power Fx call
│   ├── ui-patterns.md                responsive layouts, menus, modals, dynamic SVG, accessibility
│   └── code-review.md                severity and confidence, verdicts, fix and test plans
└── assets/                           screen delivery, review report, project context, app-flow contract

power-automate-architect/             cloud flows
├── SKILL.md
├── references/
│   ├── architecture.md               flow or not, integration patterns, child flows, approvals, ALM, licensing
│   ├── triggers.md                   trigger catalog, conditions, loops, concurrency, filtering
│   ├── app-flow-integration.md       Power Apps (V2) trigger, response, 120 s, async patterns, breaking changes
│   ├── reliability.md                Try/Catch/Finally, retries, idempotency, logging, limits
│   ├── performance.md                relevant data, anti-patterns, data operations, parallelism
│   ├── expressions.md                safe access, dates and time zones, trigger conditions
│   ├── build-spec.md                 deliverable format, naming, worked example
│   └── review-and-testing.md         review checklist, diagnosis, Flow Checker, static results, test cases
└── assets/                           flow spec, app-flow contract, flow review report
```

Each agent loads only `SKILL.md` when the skill triggers and reads a reference file only when the task needs it.

## Validation honesty

Work is labelled with what has actually been checked. The agents cannot run Power Apps Studio or the flow designer, so anything beyond documentation checks depends on you.

- Power Apps: `DRAFT` → `STATIC_REVIEWED` → `DOCS_CHECKED` → `SCHEMA_CHECKED` → `PASTE_CONFIRMED` → `FUNCTIONALLY_TESTED` → `VISUALLY_VALIDATED` → `PRODUCTION_VALIDATED`
- Power Automate: `DRAFT` → `STATIC_REVIEWED` → `DOCS_CHECKED` → `BUILT` → `CHECKER_CLEAN` → `TEST_RUN_PASSED` → `PRODUCTION_VALIDATED`

Flows are delivered as build specifications rather than paste-ready JSON, because pasting definitions written outside the flow designer is not documented.

## Install

Download `power-apps-architect.zip` and `power-automate-architect.zip` from the [latest release](../../releases/latest), or clone this repository. Each skill is one folder in the open Agent Skills format, containing only Markdown, so the same folders work on every platform below. Install one or both.

| Platform | How to install |
|---|---|
| Claude Code | Copy the folders to `~/.claude/skills/` (all projects) or `.claude/skills/` in a project |
| Claude apps | Upload each zip as a custom skill, if your plan and organization allow it |
| ChatGPT | Add each zip as a skill, where skills are available for your plan |
| OpenAI Codex | Copy the folders to `~/.agents/skills/` or `.agents/skills/` in a project |
| GitHub Copilot (VS Code agent mode, Copilot CLI, cloud agent) | Copy the folders to `.github/skills/` in a repository or `~/.copilot/skills/`; Copilot also reads `~/.claude/skills/` |
| Microsoft 365 Copilot Chat | Upload each zip as a personal skill |
| Copilot Studio | Open the agent, go to Build, then Skills, then Upload a skill, and choose the zip. Requires the new agent experience with an agent on the GitHub Copilot harness |
| Other Agent Skills tools | Put the folders wherever the tool loads skills from |

Upload the zips rather than `SKILL.md` alone: the reference files and templates are what make the skills work. Install both if your apps use flows, so the Power Apps skill can hand flow design to the Power Automate skill.

### What depends on the platform

- **Reading the reference image** needs a model with vision and a place to attach images.
- **Visual preview and file delivery** depend on the visual and file tools each platform offers; without them, results come back in the chat.
- **When a skill triggers** is decided by each platform from the description, so test a typical request where you plan to use it.

## Related tools from Microsoft

- **Canvas apps plugin** (`microsoft/power-platform-skills`): writes `.pa.yaml` through an authoring MCP server and syncs it into a live coauthoring session in Power Apps Studio, with real validation. It needs the .NET SDK, an MCP-capable coding agent, an existing saved app and coauthoring enabled. Use it to apply changes when your environment allows it; use these skills for design, review, debugging and flow architecture without that setup.
- **powercat-overflow** (`microsoft/power-cat-skills`): reviews every cloud flow in an exported solution against Microsoft's coding guidelines. Useful for bulk reviews of existing solutions.

## Getting the best results

1. **Give it a sample from your own Studio.** Control versions vary between tenants. Select a control, right-click, *View code*, *Copy code*, and paste it in the chat. Use a control from a blank test screen or sanitize its formulas first.
2. **Keep a project context file.** Start from `power-apps-architect/assets/project-context-template.md`, using aliases for anything confidential.
3. **Define app-to-flow contracts early.** Use the contract template in either skill before building the screen or the flow.
4. **Report outcomes.** "Pasted fine", "flow ran", or the exact error message all become evidence for the next answer.

## Data handling

The skills work from structure, not from data. Before sending anything to the agent, especially from a company app or flow, remove or replace:

- real people, e-mails, records and attachments;
- tenant IDs, environment IDs, GUIDs, internal domains and URLs;
- confidential names of lists, tables, columns, connections and flows;
- logos, client names and any data visible in screenshots;
- secrets, tokens, keys, connection strings, run histories with personal data and production exports.

When the work needs internal names, use an **alias map**: keep a private table that maps fictitious names (`Requests`, `AuditLog`, `Status`) to the real ones, give the agent only the aliases, and swap them back afterwards. Check your organization's policy on sharing internal systems with AI tools before using real structure.

Both skills are instructed to ask only for structure, never for records or credentials, to avoid repeating sensitive values pasted by mistake, and to use placeholders for environment-specific values.

## Contributing

The most valuable contributions are evidence:

- YAML copied from Studio for controls not yet in the catalog in `power-apps-architect/references/yaml-code-view.md` (ComboBox, Form, modern controls, Table, charts, component definitions), with the control version, the date and whether the paste worked.
- Confirmed behaviour of triggers, connectors and limits that differ from what the Power Automate references say.

Please remove any company data, names and e-mails before submitting.

## Disclaimer

All names, data and examples are generic and fictitious. The examples were not executed while the skills were written; treat them as starting points and test in a development environment.

Not affiliated with or endorsed by Microsoft. Power Apps, Power Fx, Power Automate, Dataverse and SharePoint are trademarks of Microsoft Corporation.

## License

MIT
