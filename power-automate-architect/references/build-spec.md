# Build specification

Use this to deliver a flow the user can build in the designer without guessing.

## What the designer allows (and what that means for delivery)

- The cloud flows designer (new and classic) lets makers copy and paste actions, including containers such as Scope, Condition, Switch and Apply to each, within a flow and between flows.
- Each card has a Code View showing the definition behind it; treat it as a view for checking, not as an import mechanism.
- Pasting a definition written outside the designer is not documented. So the deliverable is a precise build specification, not paste-ready JSON. When action JSON helps the user compare with Code View, include it in a collapsed section labelled "reference, not paste-tested".
- Some flows cannot be opened in the new designer (for example, flows with the Power Apps V1 trigger, or solution flows that use connections instead of connection references). If the user's flow is one of them, say so.

## Specification format

Follow `assets/flow-spec-template.md`. The essentials:

1. **Header:** flow name, purpose, owner, solution, pattern (instant, event-driven, scheduled, child), maturity.
2. **Trigger:** exact trigger name as shown in the designer, its parameters, trigger conditions (exact expressions), concurrency setting, connection identity, expected volume.
3. **Inputs and outputs:** for app or child flows, the contract.
4. **Actions:** a numbered list in execution order, grouped by scope (Try, Catch, Finally). For each action: display name (renamed), connector and action as shown in the designer, every parameter with its exact value or expression, run-after settings when not default, retry policy when changed, secure inputs/outputs when needed.
5. **Error handling:** what Catch does, who is notified, what the caller receives, how the run ends.
6. **Configuration:** environment variables, connection references, required permissions, licenses.
7. **Tests:** cases including failure, duplicates and loops (see `review-and-testing.md`).
8. **Assumptions and prerequisites.**

## Naming

Follow the project's convention when it has one. Otherwise:

- **Flows:** `[Area] - [What it does] ([trigger type])`, for example `Requests - Notify approver on submission (Automated)`.
- **Actions:** rename every action to say what it does with which data: `Get request item`, `Compose approval message`, `Update request status to Approved`. Generic names like `Compose 3` make expressions and run history unreadable.
- **Variables:** `varRequestId`, `varApprovers`; initialize all variables at the top, before scopes (variables cannot be initialized inside scopes or loops).
- **Scopes:** `Try`, `Catch`, `Finally`, or `Try - Create request` when there are several.
- Use action notes to explain why, not what.

## Example (condensed)

Flow: `Requests - Notify approver on submission (Automated)`

Trigger: SharePoint, When an item is created or modified, site `[env var: Requests site URL]`, list `[env var: Requests list name]`. Trigger condition `@equals(triggerOutputs()?['body/Status/Value'], 'Submitted')`. Concurrency off. Connection: service account (connection reference `cr_SharePoint_Requests`).

Actions:

1. Initialize variable `varRunLink` (String) with the run URL expression from `reliability.md`.
2. Scope `Try`:
   1. `Update request status to In review` (SharePoint, Update item): ID `triggerOutputs()?['body/ID']`, Status `In review`. This moves the item out of the trigger condition, so the flow does not retrigger itself.
   2. `Get requester area` (SharePoint, Get items on the `RequesterAreas` list, maintained by administrators): Filter query `Requester/EMail eq '@{triggerOutputs()?['body/Author/Email']}' and Active eq 1` (person columns are filtered through `/EMail`; confirm against the list), Top count 1. The area used for routing comes from here, never from a field the requester fills in. (Alternative: the requester's department from Office 365 Users, if the directory is kept accurate.)
   3. `Check requester area` (Condition): an area was found and it equals the Area chosen on the request, `@and(greater(length(body('Get_requester_area')?['value']), 0), equals(first(body('Get_requester_area')?['value'])?['Area']?['Value'], triggerOutputs()?['body/Area/Value']))`. If false, go to the error path (Terminate as Failed with "Requester is not authorized for this area").
   4. `Get authorized approver` (SharePoint, Get items on the `Approvers` list, maintained by administrators and not editable by requesters): Filter query `Area eq '@{first(body('Get_requester_area')?['value'])?['Area']?['Value']}' and Active eq 1`, Top count 1.
   5. `Check approver found` (Condition): `@greater(length(body('Get_authorized_approver')?['value']), 0)`. If false, go to the error path (Terminate as Failed with "No authorized approver for this area") so the request is never sent to an unvalidated address.
   6. `Start approval` (Approvals, Start and wait for an approval): type Approve/Reject, first to respond; title `concat('Request ', triggerOutputs()?['body/ID'])`; assigned to `first(body('Get_authorized_approver')?['value'])?['Approver']?['Email']`. The details shown to the approver include only what the decision needs.
   7. `Update request with decision` (SharePoint, Update item): Status `body('Start_approval')?['outcome']`, comments from the first response.
3. Scope `Catch` (run after Try has failed or has timed out):
   1. `Filter failed actions` (Filter array) on `result('Try')`.
   2. `Log failure` (SharePoint, Create item in the log list, readable only by the support team) with a sanitized error record: reference ID, request ID, run link, failed action name, error code and a short summary written by the flow (see `reliability.md`).
   3. `Set request status to Error` (SharePoint, Update item).
   4. `Terminate as failed` (Terminate, Failed, message "Approval flow failed; see log").

Why the approver comes from a separate list: the flow runs with a service account, so it would send whatever address is in the request. If requesters can edit an Approver field on their own item, they could route the approval, and the request details, to anyone. Approvers come from a source that requesters cannot change, or the address is validated against one (an Approvers list, a security group, the requester's manager from Office 365 Users) before anything is sent. The same applies to every value used to choose the recipient: here the Area that selects the approver is checked against the requester's authorized area, so choosing another team's area on the form does not reroute the request.

Assumptions: Status is a single-choice column with values Submitted, In review, Approved, Rejected, Error; Area is a single-choice column; the Approvers list has Area, Approver (person) and Active (yes/no); the RequesterAreas list has Requester (person), Area and Active (yes/no); only administrators can edit both lists. Author is the item's Created By field. Prerequisites: approvals available in the environment (Dataverse), service account with contribute rights on the requests and log lists and read rights on the Approvers and RequesterAreas lists.
