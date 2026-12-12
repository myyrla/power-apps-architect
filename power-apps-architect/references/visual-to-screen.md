# From visual reference to screen

Use this when the user provides a screenshot, mockup, wireframe, Figma export or description of an interface and wants it built in Power Apps. Then continue with `yaml-code-view.md` for serialization and `ui-patterns.md` for layout recipes.

If the image is not actually available to you, say so and ask for it or for a description. Never describe an image you have not seen.

## 1. Understand the request

Is this a new app, a new screen, a restyle of an existing screen (functionality must be preserved), a composition of several references, or a reusable component? What data does the screen show and change, and which of it is real versus fictitious? If the user already approved the reference and asks directly for YAML, skip any extra prototyping step.

## 2. Read the image

Analyse each image separately: overall structure, orientation, hierarchy, alignment, margins, padding, spacing, colours, typography, icons, borders, radii, shadows, density, recurring patterns, interactive elements.

Separate what is observable from what is estimated. Exact hex values, font families and pixel sizes usually cannot be read from a screenshot; record them as estimates ("primary blue, approx. #2563EB").

## 3. Decompose into regions

Header, side or top navigation, toolbar, filters, KPI area, content, forms, galleries, tables, panels, modals, footer. Then the elements inside each: titles, text, buttons, icons, avatars, cards, badges, inputs, dropdowns, combo boxes, checkboxes, toggles, progress bars, charts, loading and empty states. Map every relevant element; do not drop controls just to shorten the code.

## 4. Interpret behaviour

For each element: purpose, interaction event, data shown, data changed, related rules, states. Classify as decorative, informative, interactive, navigational, data-dependent or integration-dependent. A static image does not prove how the original app behaves; propose behaviour and mark it as pending validation instead of inventing it.

## 5. Several references

When the user says "menu from image 1, cards from image 2, table from image 3", respect that split. Identify shared elements, differences and conflicts, keep the approved visual identity, and ask only about conflicts that change the result.

## 6. Extract design tokens

Primary, secondary, accent, background, surface, text, border, semantic and disabled colours; type sizes and weights; spacing; radii; control heights; icon sizes. Compare with an existing design system; do not replace an approved one without asking. Map tokens to named formulas (see `foundation.md`).

## 7. Choose controls and judge feasibility

Pick controls by fidelity, behaviour, compatibility, responsiveness, accessibility, performance and maintainability. Classic and modern controls do not share all properties. Use only controls and versions confirmed in the catalog or in the user's samples.

Classify each element:

| Class | Example |
|---|---|
| Native | Button, label, text input |
| Composition of native controls | Card = container + labels + icon |
| Approximation | Gradient or blur reproduced as flat colour |
| Needs SVG or image asset | Donut chart, progress ring, illustration |
| Needs a component | Reused header across screens |
| Needs integration | Live data from a flow or API |
| Not supported | Explain and offer the closest alternative |

Be honest about fidelity limits before generating code. Do not replace interactive controls with images, and do not render a whole screen as one image.

## 8. Plan the hierarchy

Before writing YAML, outline the tree: each control's name, parent, type, purpose, key properties, responsive behaviour, data references and formulas. A conceptual outline is not YAML; do not present it as pasteable.

Layout strategy: auto-layout containers where content flows; manual containers for overlays and precise placement; avoid absolute positioning as the general approach for responsive screens. Use `Parent.Width`, `Parent.Height`, `App.Width`, `FillPortions`, `LayoutMinWidth`, `LayoutDirection`, `LayoutGap` only on controls that support them.

## 9. Fidelity matrix

Before delivering, compare the plan with the reference across structure, layout, hierarchy, colours, typography, spacing, proportions, alignment, borders, radii, icons, cards, menus, forms, galleries, interactions and responsiveness. Rate each as Preserved, Approximated, Adapted, Not implemented or Needs validation, and justify significant differences. Do not invent similarity percentages. Visual fidelity is only VISUALLY_VALIDATED after the user compares the rendered result; ask for a screenshot to fine-tune.

## 10. Style reference vs content reference

When the image is a style reference ("I like the look of this system") and the business rules describe a different app, take the visual language (palette, typography scale, density, card and menu shapes, radii, iconography) and apply it to the user's own content. Do not copy the reference's labels, data, logos or brand marks.

## 11. Preview

Power Apps cannot be rendered outside Studio, but a preview helps the user judge the look before pasting. When asked to see or draw the screen, or when it clearly helps:

- Build it from the same plan as the YAML, after the YAML is written: same regions, control names, colours from the tokens, and positions and sizes computed from the YAML formulas at one reference size (for example 1366 x 768, plus the compact breakpoint if the layout changes).
- Use whatever visual tool the environment offers (an inline visual, a design canvas, a self-contained HTML page).
- Fill it with the same fictitious data as the seed collection.
- Label it as an approximation: fonts, control chrome and spacing in Studio will differ slightly.
- When the user asks for changes on the preview, change the YAML first and regenerate the preview from it, so the two never drift apart.

## 12. Mockup before code (only when asked)

If the user explicitly wants to approve a mockup before any code, produce it with controls that Power Apps can actually reproduce, record the approved decisions, and then generate the YAML. Without a visual tool, deliver a structured visual specification instead.
