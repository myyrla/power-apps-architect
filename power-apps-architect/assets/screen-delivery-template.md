# [scrScreenName]

**Objective:** what the screen lets the user do.
**Target format:** Code View paste (root container on an empty screen).
**Validation level:** STATIC_REVIEWED (not paste-tested).
**Visual references used:** which images and what was taken from each.

## Interpretation and decisions

- Short summary of the layout and the controls chosen.
- Decisions that change fidelity or behaviour, and why.
- Fidelity matrix highlights: only items that are Approximated, Adapted or Not implemented.

## Prerequisites (must exist before pasting)

| Item | Type | Status |
|---|---|---|
| scrScreenName (empty screen) | Screen | Create |
| nfTheme | Named formula (App.Formulas) | Provided below / already exists |
| colDemo or DataSourceName | Collection / data connection | ... |
| cmpHeader | Component | Import first |

## Assumptions

- Anything not confirmed by the user that the code relies on (column names, versions, rules).

## Screen properties (formula bar)

```powerfx
// scrScreenName.Fill
// scrScreenName.OnVisible
```

## YAML

```yaml
- conRoot:
    Control: GroupContainer@1.5.0
    Variant: ManualLayout
    Properties: {}
    Children: []
```

## Formulas outside the YAML

App.Formulas or App.OnStart additions, with the exact property.

## Where and how to paste

1. Create the screen `scrScreenName` and leave it empty.
2. Add the prerequisites in the order listed.
3. Select the screen in the Tree view and paste the YAML block (Ctrl+V).
4. Set the screen properties above.

## Test procedure

| ID | Action | Expected result |
|---|---|---|
| T1 | Paste the YAML | Hierarchy created with no errors in App Checker |
| T2 | ... | ... |

## Known limitations

- Unverified control versions or properties, delegation limits, features that need a later integration.
