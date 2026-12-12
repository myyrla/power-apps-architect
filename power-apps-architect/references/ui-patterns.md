# UI patterns

Generic layout and visual recipes for canvas screens. Every number below is a placeholder: take real values from the project's design tokens and test on the target widths.

## Tokens first

Drive layout from named formulas instead of literals, so every screen reacts to the same breakpoints and spacing:

```powerfx
nfBreakpoints = { Compact: 640, Medium: 1024 };
nfSpacing = { XS: 4, S: 8, M: 16, L: 24, XL: 32 };
nfIsCompact = App.Width < nfBreakpoints.Compact;
nfIsMedium = App.Width < nfBreakpoints.Medium;
```

Adjust the breakpoints to the devices in the requirements; Fluent 2's breakpoint guidance is a reasonable starting reference.

## Choosing the layout model

| Situation | Use |
|---|---|
| Content that flows and should scroll | Vertical auto-layout container, `LayoutOverflowY.Scroll` |
| Rows of equal or proportional items | Horizontal auto-layout container with `FillPortions` |
| Overlays, badges, precise alignment | Manual container with formulas for X, Y, Width, Height |
| Repeated records | Gallery (vertical, horizontal or wrapped) |

Absolute positioning is fine inside a manual container; it becomes a problem when it is the whole screen's strategy and the app must adapt to several widths.

## Common screen regions

**Header.** Fixed height container with title (`Role: Heading1`), optional breadcrumb or back icon, and actions aligned right. On compact widths, collapse secondary actions into an overflow menu.

**Navigation.**
- Side menu whose width depends on the breakpoint, for example `If(nfIsMedium, 64, 240)` (icons only vs icons with labels), plus an optional user toggle stored in a variable.
- Items generated from a table in a gallery, so adding a page is one row:

```powerfx
Table(
    { Label: "Home", Key: "home", Icon: Icon.Home },
    { Label: "Requests", Key: "requests", Icon: Icon.DocumentWithContent },
    { Label: "Settings", Key: "settings", Icon: Icon.Settings }
)
```

  OnSelect: `Switch(ThisItem.Key, "home", Navigate(scrHome), "requests", Navigate(scrRequests), "settings", Navigate(scrSettings))`. Active item: highlight when `ThisItem.Key = varActiveNav`. Every referenced screen must exist.
- Bottom action bar on phone layouts: N equal regions with `Width: Parent.Width / N` and `X: Parent.Width / N * index`, each with an icon, a label and an accessible label.

**Content area.**
- Two panels side by side on wide screens, stacked on compact ones: width `If(nfIsCompact, Parent.Width - 2 * nfSpacing.L, (Parent.Width - 3 * nfSpacing.L) / 2)`, and position the second panel from the first one's X, Y, Width and Height. Base calculations on the parent's effective width, not the screen's.
- KPI cards in a wrapped gallery: `WrapCount: If(Self.Width >= 900, 4, 2)` and a gallery height that follows the number of rows.
- Lists whose rows reflow: `TemplateSize: If(Self.Width >= 700, 64, 104)` with labels that move to a second line on narrow widths.

**Tables.** A header row of labels plus a gallery whose columns use proportional widths (`Parent.TemplateWidth * 0.3`) and the same proportions in the header. Avoid fixed X coordinates when widths are dynamic. Consider the modern Table control when its feature set is enough and it is available in the tenant.

**Forms.** Group fields in a vertical container, show required markers and inline validation messages, keep primary and secondary actions in a fixed footer, and disable the primary action while saving.

**Modal.** A full-size overlay `Fill: RGBA(0, 0, 0, 0.4)` that also blocks clicks to controls behind it, a centred panel (`X: (Parent.Width - Self.Width) / 2`, `Y: (Parent.Height - Self.Height) / 2`), visibility from a context variable, and a clear close or cancel action. One modal can serve several purposes with a mode variable (confirm, discard, info). Test keyboard focus and Escape-like behaviour.

**Bottom sheet.** A panel anchored to the bottom with an overlay and a close action, for phone layouts.

## Dynamic SVG

Progress bar in an Image control (formula-bar syntax, en-US):

```powerfx
"data:image/svg+xml;utf8," & EncodeUrl(
    "<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 300 10'>" &
    "<rect width='300' height='10' rx='5' fill='#E5E7EB'/>" &
    "<rect width='" & Text(300 * Min(1, Max(0, ThisItem.Percent)), "0.000", "en-US") & "' height='10' rx='5' fill='#2563EB'/>" &
    "</svg>"
)
```

Force `en-US` number formatting inside SVG, since a comma decimal breaks the attribute. Use single quotes inside the SVG so the Power Fx string needs no escaping.

Donut chart: circles with `pathLength='100'`, one `stroke-dasharray` per segment and a cumulative `stroke-dashoffset`. Handle a total of zero (empty ring plus "no data"), show a legend with values, and put the values in `AccessibleLabel`. SVG is for display; interactive elements stay as real controls.

## Interface states

Plan loading, empty, error, ready and no-access states, and keep "no data" separate from "query failed". A search with no results is its own state. Give each a message and, where useful, an action (retry, clear filters).

## Accessibility

Use `AccessibleLabel`, `ItemAccessibleLabel`, `Role` on headings and `TabIndex` where the control supports them. Never communicate status by colour alone; pair colour with text or an icon. Keep text contrast at WCAG AA or better. Test long text, focus order, overlapping controls and narrow widths. Fixed heights combined with `AutoHeight` and fixed positions need visual checks.
