---
name: layout-composition
description: Deliberate interface composition — spacing, widths and grids, alignment, component proportions, and visual hierarchy. Use when designing or refining a page, screen, form, card, dashboard, or dialog layout, or when spacing, grouping, alignment, responsive composition, or hierarchy needs establishing or feels off. For diagnosing generated-looking surface tells use slop-audit; for judging concept, direction, or genericness use design-against-the-average.
---

# Layout & composition

Composition is the set of decisions about what sits where, how close together, how wide, and in what order the eye travels. This skill makes those decisions deliberately while designing or refining an interface, in the project's existing system. It improves composition; it does not produce mechanically uniform interfaces.

The detailed principles, starting measurements, exceptions, and examples live in [references/layout-principles.md](references/layout-principles.md). Every number there is a starting point to adapt, never a universal rule.

## Boundaries

- `/slop-audit` diagnoses surface quality problems and names the tell, evidence, and fix. If an audit table already exists for this surface, read it rather than re-running the diagnosis here.
- `/design-against-the-average` judges whether the framing, direction, and level of craft fit this product, audience, and moment. It hands the decision back; it does not lay out the interface.
- Detail owned elsewhere stays there: the concentric-radius law in `surface-consistency`, optical-alignment and hit-area craft in `better-ui`, text measure and tabular figures in `better-typography`. This skill sets the layout structure and points to the owner rather than restating the detail.

## Workflow

### 1. Inspect the existing system first

Read the interface in scope and the project's tokens, spacing scale, breakpoints, radius scale, and component inventory before changing anything. Note what already works and is marked to preserve.

**Completion:** the project's existing scale and conventions are named, or their absence is stated. No new scale has been introduced where a coherent one exists.

### 2. Map relationships and hierarchy

List the elements in priority order: what is primary, what supports it, what is detail. Group elements by relationship — things that belong together sit closer than anything else. Name the primary action, or record that the interface genuinely requires several equally important actions and how they will be differentiated.

**Completion:** every element has a group and a priority; the primary-action question is answered explicitly, not assumed.

### 3. Establish widths and structure

Set content constraints before decoration: a maximum width for body text, forms, dialogs, and page content, and a grid or column structure only where the content is genuinely grid-like. Let content and information density determine proportions and breakpoints — breakpoints belong where the content stops fitting, not at device widths borrowed from another project. Starting numbers and the grid example are in the reference, section 02.

**Completion:** each content type has a width constraint with a reason tied to its content; no column grid has been forced onto prose, forms, or dashboards it does not fit.

### 4. Set spacing and alignment

Work from the project's scale: tight inside components, wider between related items, wider again between groups and sections, with each step up noticeably larger than the one before. Keep the space between groups at least double the space inside them, and pad containers at least as much as the gaps inside them. Separate with space first, then a subtle background difference, then a border — one separator per boundary. Align to as few edges as possible; align text to the reading start by default and numbers to the reading end in tables. Reference, sections 01 and 03.

**Completion:** proximity alone shows the grouping without reading the labels; the edge count is minimal for the content; every boundary uses a single separator.

### 5. Size components proportionally

Shape buttons, forms, and containers to the same rhythm: side padding roughly double the vertical on buttons, equal heights where controls sit side by side, one column for forms with field widths sized to the information they hold, and nested radii that share a centre. Touch-target size follows the platform and the project's accessibility standard. Reference, section 04, with the radius law itself in `surface-consistency`.

**Completion:** component sizes derive from the scale and from each other; no control relies on its visible glyph alone for its hit area where touch matters.

### 6. Re-compose responsively, do not shrink

At narrow widths, recompose rather than scale: stack to one column where the content asks for it, make the primary action full width where that helps the task, and reduce section spacing. Derive the changeover from the content and the project's breakpoints, then check the result at the widths the project supports, phone included.

**Completion:** each width band reads as a composition for that width, not a squeezed desktop; nothing is hidden or shrunk merely to make it fit.

### 7. Validate with real content, then review

Test the extremes the placeholder hid: the longest name, the one-word title, the missing image, zero items, and a thousand. Decide the truncation and fixed-ratio rules before they are needed. Run the blur test — blurred or squinted at, the first thing noticed should be the most important thing on the screen. Then review the whole for consistency, readability, and whether the spacing says where to slow down and where to move quickly.

**Completion:** every extreme has a decided behaviour; the blur test passes; a final pass confirms nothing outside the requested scope was redesigned.

## Operating constraints

- Extend the project's tokens and scale. A coherent existing scale outranks any number in the reference.
- Scale the starting numbers proportionally up or down for denser or roomier interfaces; keep the ratios, not the absolutes.
- Use optical judgment where equal spacing or exact centring looks wrong; if it looks off, it is off.
- Vary rhythm by role — tighter for related items, wider between distinct ideas — rather than applying one gap everywhere.
- Keep one primary depth and emphasis device per surface where possible; containers earn their place by doing work spacing cannot.
- Stay inside the requested scope. Do not redesign or refactor neighbouring surfaces unprompted.

## Reference

- [Layout principles](references/layout-principles.md) — spacing, widths and grids, alignment, components, and hierarchy: starting measurements, when each applies, exceptions, worked examples, and a source-disposition table recording what was adapted, qualified, or omitted from the original reference.
