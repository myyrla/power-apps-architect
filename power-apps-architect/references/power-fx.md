# Power Fx

Use this for formulas: logic, CRUD, queries, validation, dates, indicators, error handling, performance and diagnosis. For SharePoint, Dataverse and Power Automate specifics, also read `data-integration.md`.

## Contents

1. Locale and separators
2. Where the formula lives
3. Types and blank values
4. Scope
5. State
6. Queries, search and delegation
7. Dates and deadlines
8. Indicators
9. Validation and formatting
10. Writes and forms
11. Errors
12. ForAll, Concurrent and concurrency
13. Named formulas and user-defined functions
14. Diagnosing a formula
15. Tests and delivery

## 1. Locale and separators

| Element | en-US formula bar | Comma-decimal locales (pt-BR, es-ES, fr-FR, de-DE...) |
|---|---|---|
| Argument separator | `,` | `;` |
| Action chaining | `;` | `;;` |
| Decimal | `1.5` | `1,5` |
| Named formula separator in App.Formulas | `;` | `;;` |

Same formula in both:

```powerfx
// en-US
Set(varBusy, true); Notify("Saving", NotificationType.Information); Set(varBusy, false)
```

```powerfx
// pt-BR
Set(varBusy; true);; Notify("Saving"; NotificationType.Information);; Set(varBusy; false)
```

Convert by structure, not by search and replace: commas and semicolons inside string literals, JSON or format strings (`"#,##0.00"`) must stay as they are. Serialized YAML is a separate target; see `yaml-code-view.md`.

The examples in this skill use en-US formula-bar syntax.

## 2. Where the formula lives

Identify control, version and property before writing. Behaviour properties (OnSelect, OnChange, OnVisible, OnStart, OnSuccess, OnFailure) accept actions; data properties (Items, Text, Default, Visible, DisplayMode, Fill, X, Y, Width, Height) must stay declarative. Confirm the property exists on that control.

## 3. Types and blank values

Text, Number, Decimal, Boolean, Date, DateTime, Time, Color, Record, Table, Blank, Error, GUID, plus connector types: choice, multi-choice, person, lookup, attachments, Dataverse choices and relationships. Same-named types differ between sources.

Blank, empty text, empty table, zero, false and error are different. Use `IsBlank` for values, `IsEmpty` for tables, `IsBlankOrError` when both apply. Keep dates and numbers in their types for comparison, persistence and delegation; convert to text only for display.

## 4. Scope

`Self`, `Parent` (immediate parent only), `ThisItem` (inside a gallery template or form card), `ThisRecord` (inside record-scoped functions), `As` aliases for nested record scopes, `With` for intermediate values, and the disambiguation operator `[@Name]`. Example of an alias:

```powerfx
AddColumns(colOrders As o, CustomerName, LookUp(colCustomers As c, c.ID = o.CustomerID).Name)
```

Avoid circular references between controls.

## 5. State

| Need | Mechanism |
|---|---|
| Value derivable from others | Named formula or a control property |
| Shared across screens, changed by actions | `Set` |
| Local to a screen (modal open, selected item, filter) | `UpdateContext` |
| Working set of records | Collection |
| Across sessions | Data source |

Opening a modal from a gallery item:

```powerfx
UpdateContext({ locModalOpen: true, locSelected: ThisItem })
```

Remember that OnVisible reruns on every navigation; do not reset user state there unintentionally.

## 6. Queries, search and delegation

Local search on a collection:

```powerfx
With(
    { term: Lower(Trim(txtSearch.Text)) },
    Sort(
        Filter(colRecords, IsBlank(term) || term in Lower(Coalesce(Title, ""))),
        DueDate,
        SortOrder.Ascending
    )
)
```

Dependencies: collection `colRecords` with `Title` and `DueDate`, control `txtSearch`. This is fine locally. Pointed at SharePoint, `in` and `Lower` on a column are not delegable, so results silently cap at the non-delegable row limit.

Delegation rules of thumb:

- Delegation depends on the connector, the function, the operator, the column type and the whole expression. Check the connector's delegation table instead of judging by function name.
- Raising the data row limit is not a fix, and the limit is not the size of the source.
- Loading the whole source into a collection is not a default fix.
- Prefer delegable filters on indexed columns, `StartsWith` instead of `in` where the connector delegates it, and server-side views or flows for heavy aggregation.
- `AllItemsCount` on a gallery counts loaded items, not the remote total; `FirstN` limits what is shown.
- Avoid computing the same query in both `Items` and another property; reference the control or a named formula.

Optional filters must not change results when unset: `(IsBlank(drpStatus.Selected) || Status.Value = drpStatus.Selected.Value)`.

## 7. Dates and deadlines

```powerfx
If(IsBlank(ThisItem.DueDate), Blank(), DateDiff(Today(), ThisItem.DueDate, TimeUnit.Days))
```

- Handle blank dates before calculating.
- A month is `DateAdd(date, n, TimeUnit.Months)`, never 30 days.
- Business days need an agreed calendar; do not assume holidays are excluded.
- Consider time zones, date-only vs date-time columns, month and year rollover, leap years.

Date pickers with limits: compute the minimum and maximum from the business rule (for example, "not before tomorrow, at most N months after the reference date"), validate that the minimum is not after the maximum and that a date was actually picked, and take N from an approved rule rather than guessing it.

```powerfx
With(
    { minDate: DateAdd(Today(), 1, TimeUnit.Days), maxDate: DateAdd(Today(), nfMaxMonths, TimeUnit.Months) },
    !IsBlank(dtpDate.SelectedDate) && dtpDate.SelectedDate >= minDate && dtpDate.SelectedDate <= maxDate
)
```

## 8. Indicators

Confirm the business definition: numerator, denominator, unit, period, filters, grouping, blank handling, source, refresh frequency. Handle zero denominators explicitly and distinguish "no data" from zero:

```powerfx
With(
    { total: CountRows(colRecords), done: CountIf(colRecords, Status = "Done") },
    If(total = 0, Blank(), done / total)
)
```

Local aggregates (`GroupBy`, `AddColumns`, `CountRows`, `CountIf`) over an incomplete local set are not global metrics. Keep demo indicators labelled as such.

## 9. Validation and formatting

Format checks: use the predefined patterns where they fit, and a regular expression only when the format is a confirmed rule of the project.

```powerfx
IsMatch(Trim(Coalesce(txtEmail.Text, "")), Match.Email)
```

Display formatting: `Text(dateValue, "[$-en-US]mm/dd/yyyy")`, `Text(dateValue, "[$-pt-BR]dd/mm/yyyy")`, `Text(number, "#,##0.00", "pt-BR")`. Validate required fields, types, ranges, duplicates and rules before persisting. Never make logic depend on the wording of a displayed message.

## 10. Writes and forms

Before any write, confirm data source, target record, identifier, columns, types, required fields, rules and permissions. Specific patterns for SharePoint and two-list writes are in `data-integration.md`.

- Create: `Patch(Source, Defaults(Source), {...})` or `SubmitForm`.
- Update: identify the record unambiguously (by ID), patch only changed fields.
- Delete: confirm the rule; prefer logical deletion or inactivation when history matters; ask for confirmation in the UI.
- Capture the returned record when later steps need it: `Set(varSaved, Patch(...))`.
- Several `Patch` calls are not a transaction.

Forms: use `NewForm`, `EditForm`, `ViewForm`, `SubmitForm`, `ResetForm`, `Form.Valid`, `Form.Error`, `Form.LastSubmit`. Put success messages and navigation in `OnSuccess`, error handling in `OnFailure`; code right after `SubmitForm` cannot rely on the save having completed. Keep the user's input on failure.

## 11. Errors

Tools: `IfError`, `IsError`, `IsBlankOrError`, `Error`, `Errors(source)`, `FirstError`, `AllErrors` (inside IfError fallbacks and App.OnError), `Notify`, App.OnError. Distinguish validation, type, connection, authorization, persistence, integration, business and unexpected errors.

- Do not continue dependent actions after a failed step.
- Never show success before the result is confirmed.
- Restore loading or disabled states after failure.
- Do not show raw `FirstError.Message` to end users. Show a friendly message with a reference ID (`GUID()`), and record only a sanitized entry: reference ID, error kind, screen and action, and a short summary written by the app. Never write the raw message, record contents, e-mails or URLs to logs or traces, because logs are usually readable by more people than the data itself.
- App.OnError observes; it neither prevents nor rolls back.

## 12. ForAll, Concurrent and concurrency

`ForAll` does not guarantee order; avoid remote lookups inside it and avoid relying on side effects between iterations; define how partial failures are detected. `Concurrent` only for independent operations that do not share variables or depend on each other's results; do not promise speedups without measurement.

Concurrency scenarios to consider: two users editing one record, double-clicking Save, repeated operations, lost connection, partial writes, records changed externally. A disabled button reduces double submits on the client; it does not protect the server. Use unique keys or validation at the source and an operation identifier when duplicates matter.

## 13. Named formulas and user-defined functions

Use named formulas for constants, configuration, design tokens and derived tables. Check the current status and syntax of user-defined functions and user-defined types in the documentation before using them; they have been released in stages and may need a setting. Do not invent their syntax, and give a fallback when they may be unavailable.

## 14. Diagnosing a formula

Collect: exact error message, full formula, control, property, locale, data source, expected vs observed behaviour. Classify: syntax, separators, arguments, type, scope, reference, property, delegation, permission, connection, rule, configuration, unavailable feature. Separate confirmed causes from hypotheses, rank them, propose a test that tells them apart, and return the complete corrected formula. Never repeat a fix the user already said did not work.

## 15. Tests and delivery

Test cases: ID, precondition, input, action, expected result, acceptance criterion. Cover normal flow, empty and invalid values, limits, missing and duplicate records, connection failure, insufficient permission, write failure, simultaneous operations, unexpected returns, navigation, interface states.

Deliver: objective, screen, control, property, dependencies, complete code, exact location, short technical explanation, validation level, test steps, expected result, limitations. For a change: problem, change made, preserved behaviour, impact, full updated code.
