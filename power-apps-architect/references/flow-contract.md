# App and Power Automate

Use this when a requirement needs a cloud flow. This file covers the app side: deciding whether a flow is needed, the contract, and the Power Fx call. Flow design itself (triggers, error handling inside the flow, retries, limits) belongs to the `power-automate-architect` skill when it is available.

Power Fx examples use en-US formula-bar syntax; convert separators for comma-decimal locales.

## Does the app need a flow?

| Requirement | Approach |
|---|---|
| Validation, calculations, saving records the user may edit | The app (Power Fx, Patch, forms) |
| E-mail, Teams messages, approvals, documents, calls to other systems | A flow |
| Work that can take more than about a minute | An asynchronous flow; the app never waits for it |
| Rules that must hold even when data changes outside the app | An event-driven flow on the data source (the app just writes the data) |
| Actions needing permissions the user does not have | A flow using a service connection, with input validation inside the flow |
| Reminders and overdue checks | A scheduled flow |

Prefer "the app writes the record, an event-driven flow reacts" for processes such as request and approval: the app stays fast, and the process works no matter where the record was changed. Use a flow called from the app when the user needs a result now.

## The 120-second rule

An app call to a flow times out after 120 seconds with a `ResponseTimeout` error. Choose the mode before building:

- **Synchronous:** the flow responds with a result in seconds.
- **Fire and forget:** the flow responds at once (or the app ignores the result) and keeps working.
- **Asynchronous with status:** the flow responds with an operation ID, keeps working, and writes status and result to a record the app reads.

## The contract

Write it first, with `assets/app-flow-contract-template.md`: purpose, mode, inputs in order with types and validation, outputs (always a `status` and a safe `message`), error behaviour, maximum duration, connections and identity, side effects, and whether calling twice is safe (pass an operation ID from `GUID()`).

The trigger is "When Power Apps calls a flow (V2)" with typed inputs (text, yes/no, number, date, e-mail, file); the response is "Respond to a Power App or flow" with typed outputs. Records and tables travel as JSON text: `JSON(...)` in the app, `ParseJSON(...)` for returned JSON.

## The call in the screen

Inputs are passed **by position**, in the order of the trigger's inputs.

```powerfx
UpdateContext({ locBusy: true });
IfError(
    Set(varFlowResult, RequestNumberFlow.Run(txtTitle.Text, Value(txtAmount.Text), GUID()));
    If(
        varFlowResult.status = "ok",
        Notify("Request " & varFlowResult.requestnumber & " created.", NotificationType.Success),
        Notify(varFlowResult.message, NotificationType.Error)
    ),
    Notify("The request could not be sent. Try again later.", NotificationType.Error)
);
UpdateContext({ locBusy: false })
```

In the YAML, the button's `DisplayMode` uses `locBusy` to prevent double clicks, and a spinner or label shows the busy state. Confirm in Studio the exact output names (IntelliSense shows them, typically lowercase) and how optional inputs are passed.

## Prerequisites to list in the delivery

- The flow exists, is turned on, has the Power Apps (V2) trigger, and was added to the app through the Power Automate pane.
- The maker adding it has access to the flow and permission on all its connections.
- After any change to the flow, refresh it in the app's Power Automate pane.
- For a published app, flow changes that add inputs, add or change connections, or remove outputs break old app versions: change a Save As copy, point the app to it, publish, then retire the old flow.

## Security

Arguments sent from the app are visible as network traffic. The flow must validate them and must not trust the app to decide permissions or recipients. Hiding the button is not security.
