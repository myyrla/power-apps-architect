# Automation architecture

Use this to decide whether something should be a cloud flow at all, which pattern fits, and how the pieces are organized.

## Contents

1. Flow, app, or something else?
2. Integration patterns
3. Choosing the trigger family
4. Splitting work: child flows and modular flows
5. Approvals
6. Solutions, environments and identity
7. Licensing and DLP checks
8. Decision record

## 1. Flow, app, or something else?

Keep flows for orchestration, not heavy processing. Microsoft's guidance is that embedding complex business logic in cloud flows makes them slow and hard to debug, maintain and scale.

| Need | Usually belongs in |
|---|---|
| Validation the user must see immediately, simple calculations, UI state | The app (Power Fx) |
| Rules that must hold no matter which app or user changes the data | The data source (Dataverse business rules or plug-ins, SharePoint column validation) or an event-driven flow |
| Sending e-mail or Teams messages, approvals, creating files, calling other systems, elevated permissions the user does not have | A cloud flow |
| Work that takes longer than 120 seconds | An asynchronous flow (never a synchronous call from the app) |
| Large data transformation (thousands of rows, Excel imports, ETL) | A dataflow, orchestrated by a flow if needed |
| Heavy computation or custom code | Azure Functions or a custom connector, called from a flow |
| Interaction with desktop or legacy UI | A desktop flow, triggered from a cloud flow |

If the honest answer is "the app can do this with one Patch", say so; an extra flow adds latency, licensing questions and another thing to maintain.

## 2. Integration patterns

From Microsoft's integration patterns for cloud flows:

| Pattern | Trigger | Use when | Watch out for |
|---|---|---|---|
| Instant | A user action in an app or a button | Data or an action is needed on demand | Not truly instant; show progress and give feedback; many simultaneous users can strain the target system |
| Event-driven | A record change, an e-mail, a file | A business process should react to changes wherever they come from | Loops where the flow retriggers itself; bursts of notifications; throttling |
| Scheduled consolidation | Recurrence | Data from several systems is combined and real time is not required | Runs overlapping when a run lasts longer than the interval; volume growing unexpectedly |
| Service-oriented | Many small flows across systems | Several systems and processes interact | Monolithic flows on one side, over-centralized "do everything" flows on the other |
| Data synchronization | Record updates | Two stores must stay aligned | Power Automate is asynchronous and does not guarantee real-time sync; set expectations early |

## 3. Choosing the trigger family

| Question | Leads to |
|---|---|
| Does a person in an app start it and wait for a result? | Power Apps (V2) trigger with a Respond to a Power App action (see `app-flow-integration.md`) |
| Should it happen whenever the data changes, even outside the app? | Automated trigger on the data source (SharePoint, Dataverse) with trigger conditions |
| Should it run at a time or interval (reminders, overdue checks, digests)? | Recurrence |
| Does a decision by a person gate the next step? | Approvals inside whichever flow owns the process |
| Is the same logic needed by several flows? | Child flow (manually triggered, in a solution) |
| Does an external system need to call it? | HTTP request trigger, secured with Microsoft Entra ID |

Details, configuration and loop prevention are in `triggers.md`.

A common, robust combination for request-and-approve processes: the app writes the record (Patch), an event-driven flow reacts to the new or changed record and runs the approval, a scheduled flow handles reminders and overdue items. The app does not wait for any of it, and the process works even if the record is changed outside the app.

## 4. Splitting work: child flows and modular flows

- Use child flows for logic reused by several flows (getting approvers, writing an audit entry, formatting a notification). Create parent and child flows directly in the same solution so they can share connection references.
- Keep each flow focused on one responsibility. Avoid a single flow with dozens of Switch branches; call a child flow from each branch instead, which also reduces skipped actions.
- A child flow must respond within 120 seconds or its caller times out; for longer work use an asynchronous response (see `reliability.md`).

## 5. Approvals

- Actions: Start and wait for an approval (simplest), or Create an approval plus Wait for an approval when the flow must do something in between.
- Types: Approve/Reject with everyone must approve, Approve/Reject with first to respond, custom responses waiting for all or for one, and sequential approvals.
- Approvers answer from Outlook, a Teams adaptive card or the Power Automate action center.
- Approvals need a Dataverse database in the environment; in a non-default environment it is provisioned on first use, and the first person to run an approval flow there must be an environment admin.
- A run, including pending approvals, can last at most 30 days; after that pending steps time out. Design reminders, escalation and what happens on timeout.
- Take approvers from a source the requester cannot change (an approvers list only admins edit, a security group, the manager from the directory), or validate the address against it before sending; the flow's service connection would otherwise send to any address typed into the request. Validate the values that select the approver too (area, category), against what the requester is authorized for.
- Record the decision, the approver and the comments in the data source, not only in the run history, which is retained for 30 days.

## 6. Solutions, environments and identity

- Build production flows inside solutions. Solution-aware flows get connection references, environment variables, versioning and run history stored in Dataverse, and can be deployed through pipelines.
- Connection references let one reference be updated instead of every action when a connection changes.
- Environment variables hold values that differ per environment (site URLs, list names, endpoints). Secrets go in Azure Key Vault, referenced through environment variables.
- Microsoft's ALM recommendations: edit only in development, deploy managed solutions to test and production, route every production change through ALM, and have service principals own production flows.
- State whose identity each connection uses: the maker, a service account, or (for flows called from apps) the app user. This decides permissions, audit trails and licensing.

## 7. Licensing and DLP checks

Flag these for the user to confirm with their admin rather than deciding them:

- Microsoft 365 plans cover standard connectors only; premium connectors (including HTTP, Dataverse in most cases, custom connectors) need a premium license. Flows triggered from a Power Apps app can be covered by the app's license in some cases; check the current Power Platform Licensing Guide.
- Process (per-flow) licenses raise limits and allow premium connectors regardless of the user's license, but the flow must be in a solution.
- Request limits and retry defaults differ by license profile (see `reliability.md`).
- DLP policies classify connectors as Business, Non-business or Blocked and prevent mixing groups in one flow. A policy change can suspend existing flows within 24 hours, and a violation in a child flow suspends the parent.

## 8. Decision record

For each significant decision, record: context, options considered, decision, reasons, consequences (licensing, limits, maintenance), and status (proposed, accepted after the user's approval, superseded).
