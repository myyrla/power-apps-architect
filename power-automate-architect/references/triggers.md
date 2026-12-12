# Triggers

Use this to choose, configure and constrain the trigger of a flow. Most flow problems in production (runs that should not happen, loops, floods, missed events) start here.

## Contents

1. Trigger catalog
2. Polling vs webhook behaviour
3. Trigger conditions
4. Preventing loops
5. Concurrency control
6. Filtering at the trigger
7. Checklist per trigger

## 1. Trigger catalog

| Trigger | Starts when | Typical use | Notes |
|---|---|---|---|
| When Power Apps calls a flow (V2) | An app calls `FlowName.Run(...)` | Actions the app needs now | Typed inputs; see `app-flow-integration.md`. The V1 trigger is legacy and cannot be opened in the new designer |
| SharePoint: When an item is created | A list item is created | React to new requests | |
| SharePoint: When an item is created or modified | Creation and every later modification | React to status changes | Prone to loops if the flow updates the same item |
| SharePoint: When an item or a file is modified | Modification in a list or library | Detect which columns changed | Exposes Trigger Window Start and End tokens for Get changes for an item or a file (properties only); versioning must be on |
| SharePoint: When an item is deleted / When a file is deleted | Deletion | Clean-up, audit | Getting the deleted item's properties requires a site collection admin connection |
| SharePoint: For a selected item / For a selected file | A user runs it from the list | Manual actions on one item | Only flows in the default environment appear in the SharePoint menu |
| SharePoint: When a file is created (properties only) / created or modified (properties only) | Library changes | Document processes | Returns custom properties only; the "in a folder" variants are deprecated |
| Dataverse: When a row is added, modified or deleted | Row changes | Event-driven processes on Dataverse | Use Change type, Select columns and Filter rows (OData) to limit runs |
| Recurrence | A schedule | Reminders, overdue checks, digests, consolidation | Interval from 60 seconds to 500 days; runs can overlap if one lasts longer than the interval |
| Manually trigger a flow | Another flow (child flow) or a user | Reusable logic | Child flows should live in the same solution as their parents |
| When an HTTP request is received | An external call | Integrations | Premium; secure it with Microsoft Entra ID and restrict who can call it |
| Approvals | (action, not a trigger) | Human decisions | See `architecture.md` |

SharePoint list flows work only with generic lists and generic document libraries; custom list templates (Announcements, Contacts, Tasks) are not supported. A SharePoint change usually starts a run within minutes, and several changes may be grouped into later runs, so do not promise real-time reactions.

## 2. Polling vs webhook behaviour

- **Polling triggers** check the service periodically. When a flow is turned off and on again, a polling trigger resumes from where it stopped, so a backlog of old events can run all at once. To discard the backlog, copy the flow, delete the original and use the copy.
- **Webhook triggers** receive notifications. While the flow is off, events are not received, so events during that time are skipped.

Tell the user which behaviour applies before they pause a production flow.

## 3. Trigger conditions

A trigger condition is an expression that must be true for a run to start. It is set in the trigger's Settings, under Trigger conditions. Prefer it over a Condition action at the top of the flow: a Condition action still starts (and counts) a run for every event.

Examples (SharePoint, adapt the column internal names; the user must confirm them):

```
@equals(triggerOutputs()?['body/Status/Value'], 'Submitted')
```

```
@not(equals(triggerOutputs()?['body/Editor/Email'], 'automation-account@contoso.com'))
```

```
@and(equals(triggerOutputs()?['body/Status/Value'], 'Approved'), empty(triggerOutputs()?['body/ProcessedOn']))
```

Several conditions in separate rows are combined with AND. For OR, write one expression with `or(...)`.

For Dataverse, prefer the trigger's Filter rows property (OData), for example `statuscode eq 1`, plus Select columns so only changes to relevant columns start the flow.

When a trigger condition is wrong the flow simply never runs, with no failed run to look at. Test conditions with a few real cases and document them in the specification.

## 4. Preventing loops

A loop happens when a flow changes the item or row that triggers it. Options, strongest first:

1. **Do not write back to the triggering item** when the update can go elsewhere (a log list, a related record).
2. **State-based trigger condition:** run only when the item is in the state the flow handles (for example Status equals Submitted), and have the first action move it to another state (In progress), so the flow's own update does not match the condition.
3. **Marker field:** a column the flow sets (ProcessedOn, LastProcessedVersion) and the trigger condition checks.
4. **Identity check:** exclude changes made by the flow's own connection account (works only when that account is used for nothing else).
5. **Change detection:** with When an item or a file is modified, use Get changes for an item or a file (properties only) with the trigger window tokens and continue only if the relevant columns changed.

Concurrency control set to 1 does not fix a loop; it only makes the repeated runs sequential. A Terminate action inside the flow also does not prevent the run from starting.

## 5. Concurrency control

- Off by default: a trigger starts as many runs in parallel as events arrive.
- Turn it on and set the degree of parallelism (1 to 100) when runs must not overlap (counters, sequence numbers, updates to the same record, systems that cannot handle parallel calls). Extra runs queue.
- Once turned on, trigger concurrency control cannot be turned off; removing it means creating a new flow. Microsoft recommends leaving the default and, when needed, applying it to a small dedicated flow (for example a child flow).
- Concurrency control does not make a non-idempotent flow safe; design for repeats as described in `reliability.md`.

## 6. Filtering at the trigger

Process only what is needed:

- SharePoint: "Limit columns by view" on the trigger or Get items, Filter query (OData) and Top count on actions.
- Dataverse: Filter rows, Select columns, Row count, and Expand query instead of nested loops.
- A flow that stays above its throughput limit is slowed down, and if it stays above it for 14 days it is turned off.

## 7. Checklist per trigger

For every flow, the specification states:

- The trigger and why it is the right one.
- What starts a run, expected volume and frequency.
- Trigger conditions or filters, with the exact expressions.
- How loops are prevented, if the flow writes to the source it listens to.
- Concurrency setting and why.
- Whose connection the trigger uses.
- What happens to events while the flow is off (polling or webhook).
