# YAML and Code View

Use this to generate, update or repair screens and components as YAML for Power Apps Studio, and to diagnose paste errors.

## Contents

1. Formats and what the documentation says
2. Evidence order
3. Structure of Studio YAML
4. Control catalog
5. Example hierarchy
6. Paste strategy
7. Writing rules
8. Updating existing YAML
9. Diagnosing paste errors
10. Pre-delivery checklist

## 1. Formats and what the documentation says

| Format | What it is | Use |
|---|---|---|
| Power Fx (formula bar) | Formulas typed in Studio, in the maker's locale | Global properties, single properties |
| Code View YAML | What Studio produces with Copy code / View code on a control | Copy and paste controls between screens and apps |
| `.pa.yaml` | Source files inside an extracted `.msapp` (`\Src`), one per screen and component plus `App.pa.yaml` | Reviewing changes and Git integration; read-only |
| `.fx.yaml` | Earlier experimental format used by `pac canvas unpack` | Retired |

From the official pages (Code View page last updated 2026-11-30; re-check, this area changes often):

- Code View copies the selected control **and all its children**. Pasting creates a new control. Studio validates the code before creating the control, and recommends using YAML that Studio generated.
- The App object cannot be copied, pasted or viewed in Code View. Code cannot be edited inside the Code View pane.
- The browser must grant clipboard access; the first paste triggers a permission prompt.
- `.pa.yaml` files are read-only: edits are ignored and may be lost, and they are not used when the app loads. External editing and merging go through Power Platform Git integration. A static schema exists at `https://raw.githubusercontent.com/microsoft/PowerApps-Tooling/refs/heads/master/schemas/pa-yaml/v3.0/pa.schema.yaml` and is marked as in active development.
- Controls are versioned with `Control: Name@version`; without a version the latest is used. Variants are simplified and not every control needs one.
- Code copied in the retired early-preview format cannot be pasted.

Consequence: generate YAML in the shape Studio produces today, prefer the user's own Studio copies as ground truth, and never tell the user to edit `.pa.yaml` files to change the app.

## 2. Evidence order

1. Current YAML copied from the user's own Studio.
2. Official schema and documentation.
3. Official Microsoft samples.
4. Code previously confirmed in the same environment (PASTE_CONFIRMED).
5. Verifiable community examples.
6. Proposals marked as unverified.

When documentation and the user's samples disagree, look at control version, control type, format, enabled features and possible staleness of the reference before choosing. When the format for a needed control family is unconfirmed, ask for one sample: "Select a [gallery] in your app, right-click, View code, Copy code, paste it here." Do not ask for samples already in the conversation.

## 3. Structure of Studio YAML

What Studio-generated YAML typically looks like (confirm against a copy from the user's own Studio):

- Controls are list items keyed by name, with `Control`, optional `Variant`, `Properties` and `Children`.
- Every property value is a formula that starts with `=`, including literals: `Text: ="Overview"`, `X: =24`.
- Multi-line formulas use a block scalar `|-` with the formula starting with `=` on the first line.
- Serialized formulas use en-US separators (`,` between arguments, `;` between chained actions, `.` for decimals) even when the maker's Studio uses another locale. Verify with the user's copy before relying on it.
- Whole-screen YAML starts with a `Screens:` root, then the screen name, its `Properties` and `Children`. Pasting that envelope is not documented as supported, so the default strategy below pastes a root container instead.

## 4. Control catalog

Control versions as they appeared in Studio output around late 2026. Versions differ between tenants and releases, so treat this as a starting point, prefer the user's own samples, and record confirmed versions in the project context file.

| Control and version | Variant | Common properties |
|---|---|---|
| GroupContainer@1.5.0 | ManualLayout | Fill, DropShadow, Width, Height, X, Y, RadiusTopLeft, BorderColor |
| GroupContainer@1.5.0 | AutoLayout | LayoutDirection, LayoutOverflowY, LayoutAlignItems, PaddingRight |
| Label@2.5.1 | | Text, Font, Size, Color, AutoHeight, Role, VerticalAlign |
| Image@2.2.3 | | Image, AccessibleLabel, OnSelect, ImagePosition, TabIndex |
| Classic/TextInput@2.3.2 | | Default, HintText, DelayOutput, Mode, MaxLength, OnChange |
| Classic/Button@2.2.0 | | Text, OnSelect, DisplayMode, HoverFill, RadiusBottomRight |
| Gallery@2.15.0 | Vertical, Horizontal | Items, TemplateSize, TemplatePadding, WrapCount, ItemAccessibleLabel, Selectable, ShowScrollbar |
| Rectangle@2.3.0 | | Fill, Height, Width, Visible |
| Attachments@2.3.0 | | Items, MaxAttachmentSize, MaxAttachments, OnAddFile (standalone use outside a form is experimental) |
| ModernDatePicker@1.0.2 | | DefaultDate, StartDate, EndDate, Format, ContentLanguage, Placeholder, OnChange; SelectedDate read from other controls |
| Classic/Icon@2.5.0 | | Icon, Color, OnSelect, AccessibleLabel |
| Classic/DropDown@2.3.1 | | Items, Items.Value, Default, AllowEmptySelection; Selected.Value read from other controls |
| CanvasComponent | | ComponentName plus the component's own contract |

Not in this catalog: ComboBox, native Form, modern Button and Text, modern Table, charts, and component definitions. For those, get a sample first or mark the code as unverified.

## 5. Example hierarchy

Illustrative example (not paste-tested). One manual root container holding a header label, a search box, a vertical gallery bound to a demo collection, and a button that opens a modal through a context variable.

```yaml
- conRoot:
    Control: GroupContainer@1.5.0
    Variant: ManualLayout
    Properties:
      Width: =Parent.Width
      Height: =Parent.Height
      Fill: =nfTheme.Background
    Children:
      - lblTitle:
          Control: Label@2.5.1
          Properties:
            Text: ="Records"
            Role: =TextRole.Heading1
            Size: =20
            Color: =nfTheme.TextPrimary
            X: =24
            Y: =16
            Width: =Parent.Width - 48
            Height: =40
      - txtSearch:
          Control: Classic/TextInput@2.3.2
          Properties:
            HintText: ="Search by title"
            DelayOutput: =true
            X: =24
            Y: =64
            Width: =Min(400, Parent.Width - 48)
            Height: =40
      - galRecords:
          Control: Gallery@2.15.0
          Variant: Vertical
          Properties:
            Items: |-
              =With(
                  { term: Lower(Trim(txtSearch.Text)) },
                  Sort(
                      Filter(colDemo, IsBlank(term) || term in Lower(Coalesce(Title, ""))),
                      DueDate,
                      SortOrder.Ascending
                  )
              )
            TemplateSize: =68
            ItemAccessibleLabel: =ThisItem.Title
            X: =24
            Y: =116
            Width: =Parent.Width - 48
            Height: =Parent.Height - 196
          Children:
            - lblRecordTitle:
                Control: Label@2.5.1
                Properties:
                  Text: =ThisItem.Title
                  Color: =nfTheme.TextPrimary
                  X: =16
                  Y: =8
                  Width: =Parent.TemplateWidth - 32
                  Height: =28
            - lblRecordDue:
                Control: Label@2.5.1
                Properties:
                  Text: ="Due " & Text(ThisItem.DueDate, "dd/mm/yyyy")
                  Color: =nfTheme.TextSecondary
                  Size: =11
                  X: =16
                  Y: =36
                  Width: =Parent.TemplateWidth - 32
                  Height: =24
      - btnNew:
          Control: Classic/Button@2.2.0
          Properties:
            Text: ="New record"
            OnSelect: |-
              =UpdateContext({ locModalOpen: true });
              Notify("Form opened", NotificationType.Information)
            X: =24
            Y: =Parent.Height - 64
            Width: =160
            Height: =40
```

Dependencies of this example: `nfTheme` (see `foundation.md`), collection `colDemo` with `Title` and `DueDate`, and a modal that reads `locModalOpen`. The search is a local filter on a collection; against SharePoint it must be re-evaluated for delegation (`in` is not delegable there).

## 6. Paste strategy

Goal: the fewest paste operations, each one complete and working.

Default delivery for a screen:

1. **Screen properties** (Fill, OnVisible, OnHidden) as separate formula-bar code, since the screen itself is not pasted.
2. **One YAML block** with a single root container holding the entire hierarchy. The user creates an empty screen with the given name, selects it in the Tree view and pastes.
3. **External prerequisites** listed before the YAML: data connections, globals in App.Formulas or OnStart, components to import, media to upload, other screens referenced by `Navigate`.

Split into more blocks only when a confirmed limitation forces it, and say exactly where each block goes. Do not promise that a paste creates data connections, flows, permissions, components, media or whole apps.

## 7. Writing rules

- Unique control names across the screen (and across the app, since names are global).
- Spaces only, never tabs; consistent indentation; no duplicate keys or properties.
- Every property value starts with `=`; strings inside formulas use double quotes.
- Use `|-` for multi-line formulas and keep the formula's own line breaks meaningful.
- No YAML anchors, aliases or custom tags.
- Only properties confirmed for that control and version; no CSS-like inventions.
- `Parent` means the immediate parent; inside a gallery template, controls use `Parent.TemplateWidth`, `Parent.TemplateHeight` and `ThisItem`. Moving a control to another container changes what `Parent` means.
- Prefer named formulas and tokens over repeated literals.

## 8. Updating existing YAML

Read the whole code first: controls, hierarchy, properties, formulas, events, variables, collections, data sources, components, business rules, known issues. Apply only the requested change, keep names (renaming breaks references), return the complete updated YAML and a short change list: added, changed, removed (with reason), preserved. Regression checks are static unless the user tests.

## 9. Diagnosing paste errors

Ask for, or use: the exact error message, the full code pasted, the line or control named, the paste target, and the control version if shown.

| Class | Look at |
|---|---|
| YAML syntax | Indentation, tabs, list markers, colons in unquoted values, block scalars |
| Schema | Root shape, missing `Control`, wrong nesting of `Properties` and `Children` |
| Version | `Control: Name@version` not known in the tenant |
| Property | Property not supported by that control or version |
| Type | Value type wrong for the property (text where a number or enum is expected) |
| Power Fx | Function, argument, scope, separator |
| Dependency | Variable, collection, screen, component or data source missing |
| Format | Old early-preview code, `.pa.yaml` content, or screen envelope pasted |

State whether the cause is confirmed or a hypothesis; when several are possible, rank them and give a quick test that separates them (for example, paste one child control alone). Fix minimally, keep everything else, and return the full corrected YAML. Do not swap versions at random, and do not repeat a fix the user already reported as failing; treat the error as new evidence. After two failed attempts on the same control, stop guessing and ask for a Studio-generated sample of that control.

## 10. Pre-delivery checklist

Format and target confirmed; hierarchy consistent; indentation and unique names; types, versions, properties confirmed or flagged; formulas checked for syntax, scope, types and separators; every referenced variable, collection, named formula, data source, column, component, screen and media item listed as existing or prerequisite; navigation, filters, validation, data operations, states and error handling present; responsiveness and accessibility considered; complete code; paste location and order; test steps; limitations; honest validation level.
