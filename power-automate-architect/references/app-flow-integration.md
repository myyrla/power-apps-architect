# Flows called from Power Apps

Use this whenever a canvas app calls a flow. Define the contract first, then build the flow, then write the Power Fx call. Power Fx examples use en-US formula-bar syntax; convert separators for comma-decimal locales (`;` between arguments, `;;` between actions).

## Contents

1. Synchronous or asynchronous?
2. The contract
3. Trigger and response
4. Calling the flow from Power Fx
5. Long-running work
6. Changing a flow that a live app uses
7. Connections and security
8. Common errors

## 1. Synchronous or asynchronous?

An app waiting for a flow's response times out after 120 seconds (error `ResponseTimeout`). Decide up front:

| The app needs | Design |
|---|---|
| A result in a few seconds (a generated number, a lookup in another system, a file URL) | Synchronous: Respond to a Power App or flow returns the result |
| Only to start a process (notify, approve, generate documents) | Fire and forget: the flow responds immediately (or the app does not use the result) and keeps working |
| A result that may take longer than about a minute | Asynchronous: respond with a job ID immediately, continue processing, write status and result to a data source the app reads |
| The process to happen whenever the data changes, not only from this app | No app call: the app writes data, an event-driven flow reacts |

Never design a synchronous call whose normal duration is close to 120 seconds; connector latency varies and it will fail intermittently.

## 2. The contract

Write the contract before either side is built. Use `assets/app-flow-contract-template.md`. It fixes:

- flow name and purpose;
- mode (synchronous, fire and forget, asynchronous with status);
- inputs in order, with type, required or optional, and validation rules;
- outputs with type and meaning, including a status and a user-safe message;
- error shape: how failure is reported to the app;
- maximum expected duration;
- whose connections the flow uses;
- side effects (records created, e-mails sent) and whether a repeated call is safe.

## 3. Trigger and response

- Trigger: **When Power Apps calls a flow (V2)**. Inputs are typed (text, yes/no, file, e-mail, number, date) and can be marked optional. A file input is optional by default; the others are required by default.
- Response: **Respond to a Power App or flow**, with typed outputs (text, yes/no, file, e-mail, number, date).
- Tables and records do not map to a single typed input or output. Send them as JSON text: in the app use `JSON(...)`; in the flow use Parse JSON. To return a table, return JSON text and use `ParseJSON(...)` in the app.
- Always return a status (for example `ok`, `error`) and a message the app can show, even when the flow succeeded, so the app never has to guess.
- Actions after the response keep running: the flow can respond early and continue.

Error handling around the response:

- Put the work in a Try scope.
- Respond with `status = ok` after Try succeeds.
- In a Catch scope configured to run when Try fails or times out, respond with `status = error`, a safe message and a reference ID, log a sanitized error record (see `reliability.md`), and end the run as Failed with Terminate so monitoring sees it.

Without the Catch response, the app receives a generic failure and the user sees no useful message.

## 4. Calling the flow from Power Fx

Add the flow in Studio through the Power Automate pane (Add a flow). The flow must have a Power Apps trigger, and the maker needs access to it and to its connections. Inputs are passed **by position**, in the order defined in the trigger; reordering trigger inputs breaks existing calls.

Synchronous call with error handling (illustrative; names come from the contract):

```powerfx
UpdateContext({ locBusy: true });
IfError(
    Set(varFlowResult, RequestNumberFlow.Run(txtTitle.Text, Value(txtAmount.Text)));
    If(
        varFlowResult.status = "ok",
        Notify("Request " & varFlowResult.requestnumber & " created.", NotificationType.Success),
        Notify(varFlowResult.message, NotificationType.Error)
    ),
    Notify("The request could not be sent. Try again later.", NotificationType.Error)
);
UpdateContext({ locBusy: false })
```

Notes to confirm in Studio rather than assume:

- Output names appear in the result record with the casing Studio shows in IntelliSense (typically lowercase).
- How optional inputs are passed (typically a record as the last argument) depends on the trigger definition; check the signature Studio shows.
- After editing the flow in Power Automate, refresh it in the app's Power Automate pane, or the app may call an outdated definition.

Disable the button while `locBusy` is true to reduce double submissions, and remember that this protects only the client: the flow still needs to be safe to run twice (see `reliability.md`).

## 5. Long-running work

Asynchronous status pattern:

1. App calls the flow with the inputs and a client-generated operation ID (`GUID()`), so a retry can be detected.
2. The flow creates a status record (operation ID, Pending), responds immediately with the operation ID, then continues.
3. The flow updates the status record to Succeeded or Failed with a result or message.
4. The app shows progress and reads the status record (Refresh on a timer, or on user action) until it is final.

For flows called by other flows, a child flow can respond asynchronously: in the Response action settings, turn on Asynchronous response; the caller receives 202 Accepted and a Location URL to check progress. This uses the HTTP request trigger and the Response action, which are premium.

## 6. Changing a flow that a live app uses

Changes that commonly break existing app versions: adding a new input, adding a connection to a connector not used before, changing a connection, removing an output from the response. Other changes still require refreshing the flow in the app.

Safe process for a published app:

1. Save As a copy of the flow and change the copy.
2. Point the app to the new flow, test, publish.
3. After all users have the new app version, turn off or delete the old flow.

In development, edit directly, then remove and re-add (or refresh) the flow in Studio and save.

## 7. Connections and security

- The V2 trigger supports embedded connections and invoker (run-only user) connections; changing between them requires refreshing or re-adding the flow in the app.
- Arguments sent from the app are visible as network traffic, so the flow must validate them: types, ranges, allowed values, and that the caller may act on the record. Never let the app decide who receives sensitive data without the flow checking it.
- Everyone who adds the flow to the app needs permission on all connections used by the flow.

## 8. Common errors

| Error | Usual cause | Fix |
|---|---|---|
| ResponseTimeout | Synchronous run longer than 120 seconds | Respond earlier, go asynchronous, or optimize |
| InvokerConnectionOverrideFailed | Flow changed to a new connection, app has old metadata | Remove and re-add the flow in the app, save, republish |
| ConnectionAuthorizationFailed | The maker lacks permission on a connection used by the flow | Authorize all connections for the person adding the flow |
| WorkflowTriggerIsNotEnabled | Flow is turned off | Turn it on and test |
| MissingConnectionReference / NotAllowedConnectionReference | Connection references not supplied after deployment | Re-add the flow in the source environment, republish, re-import the solution |
