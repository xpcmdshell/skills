# Graphics, SVGs, Diagrams, and Slide Visuals Antislop

Load this reference when authoring, modifying, or critiquing custom SVGs, diagrams, brand marks, illustrations, presentation slides, static visual graphics, or selecting generated images. Apply these rules alongside the core catalog in `../SKILL.md`.

## Custom SVGs, Icons, and Brand Marks

| Avoid | What to do instead | Narrow exception |
| --- | --- | --- |
| **Crude LLM-sketched SVGs and geometric drift** (primitive blob mascots with dot eyes, wobbling bezier joints, mismatched stroke weights, inconsistent radii, or Corporate Memphis limb-error figures) | Use clean geometric primitives for diagrams and schematics, a vetted icon library for UI icons, or real photography/commissioned artwork for figurative illustration. Do not ship hand-coded SVG scenes pretending to be illustrations. | Intentional geometric schematics (automata, charts, UI wireframes, clean geometric marks) constructed on a strict coordinate grid with uniform stroke weights. |
| **Marks that fail the 24px and monochrome test** (3D bevels, micro-highlights, inner shadows, and multi-stop gradients that collapse at favicon size) | Design marks and custom icons in flat, high-contrast vector shapes that stay recognizable at 24px and in one color. | Rich editorial illustrations or full-bleed hero artwork that never serves as an icon or logo mark. |
| **Keyword-matched "icon soup" and the Lucide five** (defaulting to `Sparkles`, `Zap`, `Shield`, `Check`, `BarChart3`, `Lightbulb`, or `Handshake` matched by surface word instead of concept) | Choose icons only when they speed up visual scanning, and match each glyph to the concrete action or structure. Omit icons when labels already carry the meaning cleanly. | Standard UI affordances (search, close, settings, warning) where users expect familiar glyphs. |
| **Gradient orbs and recycled industry motifs** (blue-purple-teal swirl orbs, hexagons for tech, shields for finance, flames for fitness, low-poly geometric animal heads) | Derive marks and visual motifs from a concrete attribute of the actual product or subject, or use clean typographic wordmarks when no original mark exists. | Explicitly requested brand identity or existing company mark. |
| **Mockup-only brand delivery** (presenting a logo only as a glossy raster render on a fake storefront or embossed card with no clean vector) | Deliver flat, clean vector assets (`SVG`) with explicit light/dark and monochrome lockups before creating any contextual mockup. | None. |

## Slides, Diagrams, and Static Visual Layouts

| Avoid | What to do instead | Narrow exception |
| --- | --- | --- |
| **Accent color meaning two things** (using the same accent hue for both a positive headline metric and a warning/error step in a diagram) | Give the accent color one job per slide or diagram. Keep secondary structure, context, and non-focal elements neutral, and use distinct semantic cues when indicating errors. | Explicit multi-series charts with a labeled legend where color encodes data series. |
| **Too many text levels and saying it twice** (headline + subtitle that restates the headline + card title + body + explanatory caption all repeating one point) | State each idea once in the slot that does the most work. Limit a slide or visual block to a clear headline, one focal visual or claim, and at most one supporting line; move extra context to speaker notes or body prose. | Dense reference sheets or comparison matrices intentionally built for offline lookup. |
| **Competing second headlines and equal-weight flatness** (two lines at headline size, or 3 to 4 stats/bullets/cards set at identical size and weight so nothing leads the eye) | Pick one dominant element per frame and make it unmistakably larger, heavier, or more isolated. Demote supporting stats and items into a quieter secondary tier. | True peer tables or side-by-side A/B comparisons where equal weight is the point. |
| **Static buttons nobody can press** (drawing clickable-looking tabs, toggle switches, or pill filters inside a static slide or diagram with only one state active) | State the active condition as plain text (e.g., `Billed monthly`), or show all relevant states side by side if comparing them is the point. | Annotated UI walkthroughs documenting an actual interactive control in the product. |
| **Callouts disagreeing with screenshots** (labeling a callout `"Smart routing"` beside a product screenshot whose UI says `"Rules"`) | Match every callout, caption, and diagram label verbatim to the actual text shown in the screenshot or interface. | Explaining a conceptual umbrella term while explicitly quoting the on-screen label. |
| **Uniform slide grammar and rigid template grids** (every slide resolving to 3 equal icon cards, 6-word Title Case titles, identical margins, or `Intro / Problem / Solution / Benefits / Conclusion` boilerplate) | Vary layout to match each beat's content (full-bleed diagram, single large figure, comparison table, real screenshot, code walkthrough) and break the grid for emphasis. | Strict corporate slide templates mandated by the user. |
| **Decorative corner HUD chrome on static visuals** (fake frame markers, corner brackets, serial labels like `FIG // 04 - ACTIVE`, or edge readouts that carry no data) | Keep frame edges clean. Include figure numbers or captions only when referenced in surrounding prose. | Real engineering drawings, CAD plates, or technical figures that require grid/scale coordinates. |
| **Decorative charts with fabricated or placeholder data** (invented round percentages, unsourced trend curves, or unreplaced `Platform X` / `20XX` labels) | Plot only verified data with clear units and sources. If data is illustrative, label it explicitly as an illustrative example rather than presenting fake precision. | Explicit wireframes where placeholder status is visibly marked. |

## Generated Images and Asset Selection

When sourcing or reviewing generated photography, avatars, or illustrations to place in a design, reject assets that show these durable tells:

- **Color and finish tells:** persistent warm yellow/sepia wash ("piss filter"), unmotivated blockbuster teal-and-orange grading, uniformly hyper-saturated scenes with no quiet regions, or waxy poreless skin.
- **Subject and anatomy tells:** recurring generic "same face" across multiple avatars, hands failing under physical interaction (gripping objects, interlaced fingers), cloned or smeared background crowds, melted earrings/glasses/jewelry, and hair fusing into the background.
- **Scene logic and secondary detail tells:** garbled background signage or book spines, shadows pointing in conflicting directions, reflections that disagree with the room/subject, misaligned window grids or stairs to nowhere, and uniform fake bokeh with no optical depth falloff.

## Graphics and Deck Audit

Before shipping custom SVGs, diagrams, or slide visuals:

1. **Check the focal point and accent count:** Confirm each graphic or slide has one dominant element, one headline tier, and one clear role for the accent color.
2. **Cut duplication and dead chrome:** Delete subtitles that restate headlines, labels that name the obvious, fake unclickable tabs/buttons, corner HUD labels, and keyword-matched filler icons.
3. **Verify asset craft at target scale:** Inspect custom SVGs at both full size and small sizes (24px to 48px for icons/marks) for stroke consistency, alignment, and legibility; inspect any generated images at zoom for background text, reflections, shadows, and hands.
4. **Match copy to visuals:** Verify every diagram label and screenshot callout uses the exact terms shown in the underlying product or data.
