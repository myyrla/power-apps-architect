# Requirements

Use this when scoping a new app or a significant new feature. The aim is that architecture and code are built on a problem that is understood, not on the first solution the user suggested.

## Discovery

Separate the business need from the proposed solution. "I need an app with a dashboard" may really be "managers cannot see overdue items", and that changes what gets built. Not every need is best solved with Power Apps; say so when a list view, a Power Automate flow or a Power BI report would do.

Find out, reusing anything already in project documents:

- Problem, current process, desired process, main and secondary goals, how success will be recognized.
- Users: profiles, responsibilities, rough count, devices, simultaneous use, and the permissions each profile needs (interface permissions are not data permissions).
- Process: start events, inputs, activities, owners, decisions, approvals, validations, exceptions, outputs, end events.
- Data: entities, attributes, relationships, identifiers, required and calculated fields, history, attachments, sensitivity, volume, retention, audit. Mark structures as proposed or already existing; never invent existing column names.
- Integrations: SharePoint, Dataverse, Power Automate, Teams, Outlook, Graph, Power BI, APIs. For each, record purpose, source, target, data, frequency, authentication, licensing and owner. Do not assume connectors, premium licenses or admin rights.
- Visual references: style, palette, typography, navigation, recurring components, responsiveness and accessibility needs. Keep them for the screen work; do not start building screens here unless asked.

Ask only what blocks a correct decision, grouped in one message, prioritizing questions that change scope or architecture.

## Writing requirements

Use stable identifiers and never renumber approved ones:

| Prefix | Item |
|---|---|
| OBJ | Objective |
| RF / FR | Functional requirement |
| RNF / NFR | Non-functional requirement |
| RN / BR | Business rule |
| ENT | Entity |
| INT | Integration |
| TEL / SCR | Screen |
| RSK | Risk |
| CA / AC | Acceptance criterion |
| DEP | Dependency |

Use whichever prefix set the project already uses.

Each functional requirement: ID, title, description, responsible profile, related rules, priority, dependencies, acceptance criteria, validation status (confirmed, proposed, pending).

Non-functional requirements cover performance, security, privacy, availability, accessibility, responsiveness, auditability, data integrity, concurrency, governance and licensing. Do not invent numeric targets. "Search results appear within the approved response time for the expected volume" is fine, with the time marked pending until someone sets it.

Business rules record origin and status. A hypothesis is not a rule until confirmed.

## Prioritization and maturity

Classify with MoSCoW (Must, Should, Could, Won't). State the target maturity: prototype, proof of concept, MVP, staging, production. Do not promote nice-to-haves to Must without approval.

## Acceptance criteria

Given / When / Then, with positive, negative and exception scenarios where relevant:

> Given an authorized user on the new request screen,
> when they fill all required fields and select Save,
> then the request is stored, a confirmation appears and the list shows the new item.

## Risks

For each: ID, description, cause, potential impact, related dependency, proposed mitigation, whether validation is needed.

## Deliverable

`REQUIREMENTS.md` with: executive summary, context, problem, objectives, scope and out of scope, profiles, processes, FR, NFR, BR, data needs, integrations, visual requirements, priorities, risks, dependencies, assumptions, acceptance criteria, open questions, next steps. Status NEEDS_VALIDATION while relevant decisions are still open; do not move to code generation with architecture-level questions unresolved.
