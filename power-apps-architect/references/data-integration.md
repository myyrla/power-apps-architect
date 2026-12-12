# Data integration

Use this with `power-fx.md` whenever a formula reads or writes SharePoint, Dataverse or calls Power Automate. List and column names below are generic placeholders. Confirm every name, type and structure in the user's environment before writing real code.

## SharePoint column types

Confirm internal names, required flags, single vs multiple selection and the exact structure the connector returns before writing. Display names are not internal names.

| Column type | Read | Write | Notes |
|---|---|---|---|
| Single choice | `ThisItem.Status.Value` | `{ Status: { Value: drpStatus.Selected.Value } }` | Multi-choice is a table, not a record |
| Person (single) | `.DisplayName`, `.Email` | A person record from the column's `Choices()` or a combo box bound to it | An e-mail alone is not always enough to write |
| Lookup | `.Value`, `.Id` | Record with `Id` and `Value` | Confirm single vs multiple |
| Number | Number | Number | Keep numeric for delegation |
| Date / Date and time | Date or DateTime | `Today()` / `Now()` | The column's time zone setting matters |
| Yes/No | Boolean | Boolean | |
| Image | Size properties such as `.Full`, `.Large` | Not through a plain Patch in most cases | Confirm the structure first |
| Attachments | Table | Through a form's attachments card | Patch does not write attachments; use a form or a flow |

Dropdown bound to a choice column: Items `Choices(Requests.Status)`, read `drpStatus.Selected.Value`.

Current user as a person value (validate a blank result and that the user is returned by the people search):

```powerfx
LookUp(Choices(Requests.AssignedTo), Lower(Email) = Lower(User().Email))
```

Before `Launch` on a URL that comes from data, validate the scheme and that the destination is an approved one.

## Reading one record

```powerfx
Set(varRecord, LookUp(Requests, ID = varRecordId))
```

Confirm `varRecordId` is set and numeric, and handle "lookup failed" separately from "no record found". Call `Refresh(Requests)` first only when fresh data is required; it costs a round trip and does not protect against concurrent edits.

## Writing to two sources

A common need is to update a record and also write a related row (an audit log, a comment, a line item). Recommended sequence: validate input, confirm the record still exists, prepare values, write the main record, confirm the result, write the related row with the saved record's ID, handle partial failure, refresh what the screen shows, tell the user what actually happened.

Two `Patch` calls are not a transaction. Decide up front how a missing related row is detected and recovered (retry, operation ID, a flow), and how duplicates are prevented.

Illustrative; requires existing lists and columns, and testing:

```powerfx
IfError(
    Set(varSaved, Patch(Requests, varRecord, { Status: { Value: drpStatus.Selected.Value } })); true,
    Notify("The request could not be saved.", NotificationType.Error); false,
    IfError(
        Patch(AuditLog, Defaults(AuditLog), { RequestID: varSaved.ID, ChangedAt: Now() }); true,
        Notify("Request saved, but the audit entry failed.", NotificationType.Warning); false,
        Notify("Request saved.", NotificationType.Success); true
    )
)
```

How it reads: if the main write fails, stop with an error. Only if it succeeds, write the related row; a failure there gives a warning, not a false success. Do not re-run the main write blindly after the second one fails, and do not show `FirstError.Message` to end users. Check permissions, concurrency and delegation separately.

## Dataverse

Do not reuse SharePoint structures for Dataverse: choices, lookups (relationships), owners, security roles, and record and column security work differently. Confirm table and column logical names, choice values and relationship names from the user's environment or the documentation before writing formulas, and recommend a Dataverse specialist for modelling decisions.

## Power Automate

Before calling a flow from the app, confirm: the real flow name, trigger type, inputs in order with types, response contract, permissions, licensing and expected duration. Handle success, failure, empty response, timeout and invalid data. Starting a flow is not the same as the flow succeeding. Never invent a flow's signature, and never run flows while writing code.

## Things to verify before relying on them

ComboBox writes to person and lookup columns, native forms against complex columns, component definitions, attachments outside a form, and reading binary files through an Image control all vary by control version and connector; get a working sample or test in a development environment first. File signature prefixes (Base64 headers) do not prove a file's full type or absence of malware.
