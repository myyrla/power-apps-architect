# Contract: [app] calls [flow]

**Purpose:** what the app needs the flow to do.
**Mode:** synchronous (result in seconds) / fire and forget / asynchronous with status record
**Maximum expected duration:** [seconds] (must stay well under 120 s if synchronous)
**Trigger:** When Power Apps calls a flow (V2)

## Inputs (passed by position, in this order)

| # | Name | Type (text, yes/no, number, date, e-mail, file) | Required | Validation in the flow |
|---|---|---|---|---|
| 1 | | | | |
| 2 | operationId | text | yes | GUID from the app; used to detect repeats |

Tables or records are sent as JSON text (`JSON(...)` in the app, Parse JSON in the flow).

## Outputs (Respond to a Power App or flow)

| Name | Type | Meaning |
|---|---|---|
| status | text | `ok` or `error` |
| message | text | Safe message the app can show |
| | | |

## Errors

| Situation | status | message shown | Flow run ends as |
|---|---|---|---|
| Invalid input | error | | Failed / Succeeded |
| Downstream failure | error | | Failed |
| Timeout risk | | (asynchronous design instead) | |

## Side effects and repeats

- Records created or changed:
- Messages sent:
- Safe to call twice with the same operationId: yes / no (how)

## Connections and permissions

- Connections used and whose identity:
- What the app user must be allowed to do:

## Power Fx call

```powerfx
Set(varFlowResult, FlowName.Run(arg1, arg2, GUID()))
```

## Change rules

Adding inputs, adding a connector, changing connections or removing outputs breaks published app versions: change a copy (Save As), point the app to it, publish, then retire the old flow.
