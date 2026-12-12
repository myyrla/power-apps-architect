# App foundation

Use this before building screens, so that every screen shares the same state, tokens, navigation and error handling instead of redefining them.

Examples use en-US formula-bar syntax. For comma-decimal locales, convert with the table in `power-fx.md`.

## Responsibilities of the global properties

| Property | Responsibility | Do not use it for |
|---|---|---|
| App.Formulas | Declarative definitions: named formulas, configuration, design tokens, derived tables; user-defined functions and types where available | Actions (Set, Patch, Navigate) |
| App.OnStart | Behavioural initialization that genuinely must run once: identity lookups, seeding demo data, initial state | Loading every data source, business rules that belong to screens |
| App.StartScreen | Choosing the first screen, possibly from `Param()` | Reading variables or collections set in OnStart; authorization |
| App.OnError | Observing unhandled errors: notify, trace | Recovering or undoing failed operations; replacing local error handling |
| Screen.OnVisible / OnHidden | Per-screen loading and cleanup | One-time initialization (they run on every navigation) |

Do not assume OnStart finishes before the first screen renders. Check the current documentation on non-blocking OnStart behaviour for the user's app settings.

Select only the pieces the requirements justify; none of them is mandatory for every app.

## Example foundation (demo data, fictitious)

App.Formulas:

```powerfx
nfTheme = {
    Primary: ColorValue("#2563EB"),
    Background: ColorValue("#F3F4F6"),
    Surface: ColorValue("#FFFFFF"),
    TextPrimary: ColorValue("#111827"),
    TextSecondary: ColorValue("#6B7280"),
    Border: ColorValue("#E5E7EB"),
    Success: ColorValue("#15803D"),
    Warning: ColorValue("#B45309"),
    Error: ColorValue("#B91C1C")
};
nfSpacing = { XS: 4, S: 8, M: 16, L: 24, XL: 32 };
nfBreakpointCompact = 850;
nfDemoSeed = Table(
    { Code: "DEMO-01", Title: "Sample record A", DueDate: Date(2027, 1, 15) },
    { Code: "DEMO-02", Title: "Sample record B", DueDate: Date(2027, 3, 2) }
);
nfTracking = AddColumns(colDemo As r, DaysLeft, If(IsBlank(r.DueDate), Blank(), DateDiff(Today(), r.DueDate, TimeUnit.Days)));
```

App.OnStart:

```powerfx
Set(varAppState, "Loading");
Set(varUserEmail, IfError(Lower(Trim(User().Email)), Blank()));
Set(varUserId, IfError(User().EntraObjectId, Blank()));
ClearCollect(colDemo, nfDemoSeed);
Set(varAppState, If(IsBlank(varUserEmail) || IsBlank(varUserId), "IdentityFailed", "Ready"))
```

App.StartScreen:

```powerfx
If(!IsBlank(Param("recordId")), scrDetail, scrHome)
```

`scrHome` and `scrDetail` must exist. StartScreen picks a screen; it does not authorize anything.

App.OnError:

```powerfx
With(
    { errorId: Text(GUID()) },
    Notify("Unexpected error. Reference: " & errorId, NotificationType.Error, 15000);
    Trace(
        "Unhandled app error",
        TraceSeverity.Error,
        { ErrorId: errorId, Source: FirstError.Source, Observed: FirstError.Observed }
    )
)
```

Trace does not guarantee persistent retention unless the app is connected to a telemetry sink. Never trace secrets or unnecessary personal data. Critical operations still need local `IfError` handling.

Notes:

- A named formula that derives from a collection (`nfTracking` above) recalculates when the collection changes; confirm the behaviour in the user's Studio version before relying on it in production logic.
- `User().EntraObjectId` is a stable identifier; e-mail addresses can change and should not be treated as immutable keys.
- Reseeding collections in OnStart is acceptable for demos only; never reuse it in a way that clears or overwrites real data.

## Loading pattern for data-heavy screens

Model the screen with an explicit state variable (for example `Loading`, `Ready`, `Empty`, `Error`, `NoAccess`) and keep search or filter state separate from it, so the UI can show the right message for each case. When loading happens in several steps, run each step only if the previous one succeeded; on failure, log a reference ID with context, discard partial data if it would mislead, and switch to the error state. Clear temporary data in OnHidden only when keeping it would cause stale results.

## Documenting globals

For every variable: name, expected type, purpose, scope, initial value, origin, who updates it, consuming screens, lifecycle. For every collection: name, purpose, record structure and column types, origin, how it is loaded and updated, lifecycle, sync needs, limits. Record whether data is fictitious.

Do not create two variables for the same purpose. Before removing or renaming one, find every reference.

## Identity and profiles

Use only identity attributes the app needs and that the function or connector actually returns. Distinguish identification, authentication and authorization. A profile variable can drive the UI, but the permission must be enforced in the data source. Without confirmed authorization, default to the least privileged experience. Hard-coded lists of e-mails in formulas are acceptable only in local demos.

## Environment configuration

Data sources, connection references, environment variables, URLs and flow references can differ between dev, test and production. Prefer supported mechanisms (environment variables, solutions) over hard-coded values. Never embed credentials.

## Handover to screen generation

Before screens are generated, list: available variables, collections, named formulas, design tokens, shared components, screen technical names, data sources and types, parameters, navigation rules, interface states, loading strategy, error strategy and external dependencies. State what the pasted YAML will create (controls) and what must already exist (screens, data connections, components, globals, flows, permissions), and the minimal order of implementation.
