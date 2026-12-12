# Solution architecture

Use this to turn approved requirements into a design that screens and formulas can be built on. Decide the big things once, so that every screen does not reinvent them.

## Contents

1. App type
2. Data source
3. Maturity
4. Logical structure and state
5. Screens and navigation
6. Components
7. Design system and responsiveness
8. Integrations
9. Security and governance
10. Performance
11. ALM
12. Decision records and documents

## 1. App type

Compare only what is relevant to the case:

| Option | Fits when | Watch out for |
|---|---|---|
| Canvas app | Custom UX, mobile or task-focused flows, pixel-level design | More UI to build and maintain, delegation limits per connector |
| Model-driven app | Data-heavy back office on Dataverse, standard forms and views, role-based security | Less visual freedom, needs Dataverse |
| Custom page | Canvas-like page inside a model-driven app | Hybrid ALM and navigation |
| PCF component | A control that no native control provides | Code to maintain, deployment and governance |

Weigh visual flexibility, functional complexity, licensing, security, scale, integrations, governance and maintenance. Recommend and justify; never default by habit.

## 2. Data source

SharePoint lists and Dataverse are not interchangeable:

| Factor | SharePoint lists | Dataverse |
|---|---|---|
| Licensing | Usually covered by Microsoft 365 | Premium for canvas users in most cases (verify current terms) |
| Relationships and integrity | Lookups, limited referential integrity | Real relationships, cascading behaviour |
| Security | List or item permissions | Security roles, record and column level |
| Delegation | Narrower set of delegable functions and column types | Broader delegation |
| Volume and concurrency | Fine for moderate volumes; watch list view threshold and delegation | Designed for larger, relational workloads |
| Audit | Version history | Built-in auditing |

Check current licensing and delegation documentation before recommending, since both change. Collections are never a substitute for a persistent source.

Define preliminary entities, keys, attributes, cardinalities, required and calculated fields, states, history and attachments. Keep confirmed internal names exactly as they are. Separate existing from proposed entities.

## 3. Maturity

Prototype, proof of concept, MVP, staging, production. A prototype can use local collections, labelled as such. Production needs real persistence, authorization at the source, error handling, audit, concurrency handling, deployment strategy, monitoring and recovery. Never present a collection-based demo as production-ready.

## 4. Logical structure and state

Separate concerns within what the platform supports: UI, navigation, state, business rules, data access, integrations, security, error handling, configuration. Do not import patterns that do not exist in Power Fx (there are no classes or services); reuse comes from named formulas, user-defined functions where available, components and consistent conventions.

State choices:

| Mechanism | Use for |
|---|---|
| Named formula (App.Formulas) | Derived values, configuration, design tokens; recalculated automatically |
| Global variable (Set) | State shared across screens that changes through actions |
| Context variable (UpdateContext) | State of one screen: modal open, selected item, filter |
| Collection | Local working sets, demo data, selections, controlled cache |
| Control property | Values another control can read directly |
| Data source | Anything that must survive the session |

For each variable or collection record: name, type, purpose, scope, initial value, origin, who updates it, consuming screens, lifecycle. Avoid globals for values a formula can derive.

## 5. Screens and navigation

For each screen: ID, technical name, display name, objective, related requirements, profiles, features, data read, data written, components, inputs (parameters, variables), outputs, navigation targets.

Define the start screen, main menu, contextual and back navigation, selection state and the access-denied behaviour. Hiding a screen is not security.

## 6. Components

Candidates: side menu, header, footer, KPI card, filter bar, status badge, modal, confirmation, empty state, loading indicator, toast. For each: name, purpose, input properties, output properties, supported behaviour, dependencies, consuming screens, constraints. Confirm custom property and event support in the user's environment; do not invent component events. Do not build components that are used once.

## 7. Design system and responsiveness

Define primary, secondary, accent, background, surface, text, border and semantic colours (success, warning, error, info, disabled), typography scale, spacing scale, radii, control heights, icon sizes, interaction and status states, contrast. Store reusable values as named formulas or theme settings that the environment supports. Classic and modern controls do not share all visual properties.

Responsiveness: target devices, reference resolutions, breakpoints, container behaviour, minimum and maximum widths, scroll regions, how menus, galleries, forms and cards reorganize. Prefer auto-layout containers where they fit; absolute positioning is fine for overlays and specific details, but not as the general strategy for an app that must adapt. Every responsiveness claim needs a test procedure.

## 8. Integrations

For each: ID, objective, source, target, trigger, inputs, outputs, format, authentication, authorization, error handling, retry, idempotency, audit, licensing, owner. Decide synchronous vs asynchronous, and how the app learns about partial failure. Define the flow contract (inputs, outputs, error shape) before the screen calls it.

## 9. Security and governance

Identity (who), authentication (proved how), authorization (allowed to do what, enforced where). Least privilege at the data source. DLP policies and approved connectors. Separate environments. Audit and traceability. No credentials in formulas. List decisions that belong to IT or admins.

## 10. Performance

Consider delegation per connector, record volumes, call frequency, repeated queries, initial load, image processing, gallery complexity, batch operations, cache strategy and on-demand loading. The non-delegable row limit is not the size of the source. Loading the whole source into a collection is not a default fix. Plan to measure with Monitor and App Checker; do not invent metrics.

## 11. ALM

Dev, test and production environments, solutions, environment variables, connection references, versioning, release process, rollback, documentation. Managed vs unmanaged solutions where applicable. Name administrative and licensing dependencies.

## 12. Decision records and documents

Record significant decisions as ADRs: ID, title, context, problem, alternatives, decision, rationale, consequences, risks, dependencies, references, status (PROPOSED, ACCEPTED, REJECTED, SUPERSEDED, NEEDS_VALIDATION), approver. Nothing is ACCEPTED without the user's approval.

For full projects, produce only the documents that earn their place: `ARCHITECTURE.md`, `DATA_MODEL.md`, `SCREEN_MAP.md`, `DESIGN_SYSTEM.md`, `COMPONENTS.md`, `APP_STATE.md`, `INTEGRATIONS.md`, `DECISIONS.md`, `SECURITY.md`, `ROADMAP.md`. Small projects can fold these into one file.

Before handing over to screen generation, confirm that screen hierarchy, naming, globals, named formulas, data sources and types, design tokens, components, navigation and error strategy are defined. Missing pieces become NEEDS_VALIDATION, not guesses baked into YAML.
