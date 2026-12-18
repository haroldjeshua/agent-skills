# Layout principles

The detailed principles behind [SKILL.md](../SKILL.md). Read the section you are working in; the numbers are starting points drawn from the source reference, qualified below for the project's own system.

**Provenance.** Adapted from Isaac, ["Layout & Composition in Design"](https://x.com/isaacdsign/article/2132899493947269622) (2026). The author's own caveat governs everything here: none of the numbers are set in stone, they are the values used most of the time, and breaking a rule the right way is part of design. Values are in px; on iOS read pt, on Android dp — the proportions are the same.

**How to use a number.** Take it as the first value to try, then adjust for the project's tokens, density, and content. Scale whole sets proportionally (halve for a dense interface, double for a roomier one) rather than mixing absolutes from different densities. Where the project already has a scale or token names, map these values onto it — `space-4`, `space-8`, `space-16` — instead of importing a second system.

## 01 Spacing

### Use a short scale with growing jumps

- **Starting point:** multiples of 4, but only a short list: `4, 8, 12, 16, 24, 32, 48, 64, 96, 128`.
- **Why:** the perceptual difference between 4 and 8 is large; between 64 and 68 it is negligible. Small steps matter at small sizes, big steps at large ones.
- **Act:** if a value feels too tight, jump to the next step on the list (24 → 32) rather than adding 4.
- **Exception:** the project's existing scale wins. Extend it at the size you need instead of importing this list wholesale.

### Know where each step belongs

| Step | Where it goes |
| --- | --- |
| 4–8 | Inside a component: icon next to label, label above its input |
| 12–24 | Between related items: form fields, list items, cards |
| 32–48 | Between groups: sections of a form, blocks of content |
| 64–128 | Between page sections; roughly half that on a phone |

### Keep related things closer

- **Rule:** an element must sit closer to what it belongs to than to anything else — a label 8px from its input and 24px from the field above it reads correctly; equal gaps on both sides do not.
- **Group rule:** the space between groups should be at least double the space inside them. This single ratio does most of the work of making structure legible.
- **Act:** check with the labels covered. If you cannot tell which input a label belongs to, the proximity is wrong, whatever the numbers say.

### Pad at least as much as you gap

- **Rule:** container padding should be at least as large as the gaps between the items inside it. Items 16px apart belong in a card padded at least 16px.
- **Starting point:** card padding 16–24px on mobile, 24–32px on desktop.

### Separate with space first

Three separators, in order of preference, one per boundary:

1. **Space** — usually enough on its own.
2. **A subtle background difference** — when space is not enough.
3. **A border or divider** — when one is actually needed.

Avoid using two at once for the same boundary: a divider on the edge of an already-different-coloured section, or a border around a card that already has its own background. The tell catalog for when separators stack into decoration is `slop-audit` → effect stacking.

## 02 Widths and grids

Not everything should stretch to fill the screen. Most things read and work better with a limit.

### Give everything a max width

Starting points by content type:

| Content | Starting max width |
| --- | --- |
| Body text | 600–700px at 16–18px type (roughly 60–75 characters a line) |
| Forms | 400–560px |
| Dialogs | up to 560px |
| Page content | 1200–1280px, centred |
| Sidebars | a fixed 240–280px |

- **Qualifications:** let the content argue otherwise. A dense data tool, a media surface, or a wide table may legitimately exceed these; a narrow measure for long-form reading is a typography decision, so check `better-typography` for the measure itself. A form wider than its longest field usually invites over-long input — size fields to the information they hold (section 04).
- **Act:** state the constraint and its reason ("text capped at ~65 characters for reading") so the next person can change it deliberately.

### Use a column grid where the content is grid-like

- **Starting point:** 12 columns on desktop, 8 on tablet, 4 on mobile. Twelve splits cleanly into halves, thirds, quarters, and sixths with no awkward remainder.
- **Margins and gutters:** 16px side margins on phones, 24–32px on tablets; gutters 16px on mobile, 24px on desktop.
- **Qualification:** adopt a column grid only where the layout is genuinely columnar — marketing pages, dashboards of peer panels — and only if the project does not already have a grid or framing system. Do not force twelve columns onto prose, forms, or a single-task screen; there, the max-widths above and the spacing scale carry the structure. Let content and density set the proportions a grid expresses.

### Recompose for small widths; do not just shrink

- **Starting point:** below roughly 600px, switch to one column, keep 16px side margins, make the main button full width, and cut section spacing by about half. Check screens at phone (~390px), tablet (~768px), and desktop (~1440px) widths.
- **Qualifications:** those widths are test points, not mandated breakpoints. Breakpoints belong where the content stops fitting in the project's own layout — collect them from the project, and test both sides of each one. A sidebar that squeezes the content below readable width should stack above it, not shrink.
- **Act:** at each width, ask what the person does here and compose for that: order by priority, full-width primary actions where reaching matters, no content hidden or type shrunk merely to fit.

## 03 Alignment

A few small alignment faults make an otherwise good layout feel messy. Alignment is the cheapest composition fix there is.

### Align to the reading start by default

- **Rule:** start-aligned text is easiest to read because every line begins in the same place. Centre-align only short, standalone text — a hero headline, an empty state, a brief message.
- **Limit:** once text runs past two or three lines, switch to start alignment.
- **Qualification:** "left" means the reading start: in a right-to-left layout that is the right edge. Use logical properties where the stack supports them.

### Count your edges

- **Act:** draw a vertical line along every start edge on the screen. Each extra line is another edge the eye must follow; the fewer lines, the calmer the screen.
- **Fix:** consolidate anchors — form labels, fields, and the submit button share one edge; card titles, body, and actions share one; section headings and their content share one. An edge that exists for no grouping reason is a defect to remove, not a style to keep.

### Right-align numbers in tables

- Text columns align to the reading start; number columns align to the reading end, so ones, tens, and hundreds line up for comparison.
- Headers follow the alignment of their own column.
- Keep the same number of decimal places down a column, use tabular figures where the font supports them, and avoid centred numbers. The type mechanics live in `better-typography`.

### Align by eye where geometry lies

- Mathematical centring often looks wrong: a play triangle in a circle sits optically right slightly right of centre; a button with a leading icon usually wants less padding on the icon side than the text side (16px against 24px is a reasonable first try).
- **Rule:** if it looks off, it is off, even when the numbers say otherwise. Adjust optically and move on; the craft detail is in `better-ui`.

## 04 Components

### Touch targets

- **Starting point:** anything tappable gets at least a 44×44px target, even when the icon inside is 20px — the surplus can be invisible padding. Keep at least 8px between targets so neighbours are not hit by mistake.
- **Qualification:** platform guidance sets the floor — Apple recommends 44pt, Google 48dp — and the project's accessibility standard may set a stricter one. Follow the stricter. Dense desktop interfaces driven by a pointer are the project's call to make explicitly, with `better-ui` and the accessibility standard as reference, not a silent exception.

### Buttons

- **Starting point:** side padding roughly double the vertical — 12px vertical, 24px horizontal — and a short height scale used everywhere: 32px small, 40px default, 48px large.
- **Act:** buttons and inputs that sit side by side share a height. On touch surfaces the target still reaches the platform minimum even when the visible button is shorter.
- **Qualification:** scale the set proportionally for density (6/12 in a dense UI, 24/48 in a roomier one); keep the 2:1 side-to-vertical ratio and the single height scale.

### Forms in one column

- One column is easier to follow: the eye travels down instead of jumping between columns.
- Labels above their fields, 4–8px from the field; 16–24px between fields; 32–48px between field groups (contact details, then payment).
- Size each field to the information it holds — a postcode does not need the width of a street address. Short fields such as expiry date and security code may share a row.
- Put the primary button directly below the last field, aligned to the reading-start edge of the fields; full width on a phone usually works better.
- **Exception:** a genuinely parallel, dense form — filters, bulk entry, a spreadsheet-like tool — may justify columns. That is a task decision; make it on purpose and keep the density consistent.

### Nested corner radii

- **Rule:** the inner radius is the outer radius minus the gap between them. A card at 24px radius with 8px of padding holds an image at 16px. Equal radii on nested elements make the corner gap look wider on the diagonal and read as a craft defect.
- The law, its derivation, edge cases, and CSS mapping live in `surface-consistency`; apply the formula here and follow that skill for the exceptions.

## 05 Hierarchy

A good layout makes it obvious what matters most and where to look next.

### One primary action — by default

- **Starting point:** one main action per screen, usually a filled button. Everything else reads as secondary: outlined, lighter, or plain text. Two equal-weight buttons force a stop-and-decide moment.
- **Qualification:** where the interface genuinely requires several equally important actions — a destructive confirmation, a multi-action dialog, an editor toolbar — do not manufacture a false hierarchy. Differentiate by grouping, order, and consequence instead, and let the copy carry the difference. The judgment call belongs with `/design-against-the-average` when the framing itself is in question.

### Restrain containers

- A page and a card is usually enough structure. Card-in-card-in-card is chrome replacing hierarchy: the eye meets boxes before content.
- Inside a container, structure with space, a divider, or a small heading instead of another box.
- **Exception:** a container is the right object when it is a real, manipulable surface — a sheet, a dialog, a kanban tile, a product card — or encodes elevation. `slop-audit` carries the tell and its exceptions.

### The blur test

Blur the design until the text is unreadable, or squint at it. The first thing noticed should be the most important thing on the screen. If three elements compete, promote one and tone the others down — by size, weight of fill, or position — then blur again.

### Test with real content

Placeholder text is always the perfect length; real content is not. Test the extremes and decide each case in advance:

- A very long name and a one-word title.
- A missing photo and a broken or slow image.
- Zero items and a thousand.
- Titles truncated after a set number of lines where the design calls for it; images held to fixed aspect ratios (1:1, 4:3, 16:9) so rows of different photos still line up.

A layout that only works at average content lengths does not work yet.

## Cheat sheet (adapted)

- Scale (starting point): 4, 8, 12, 16, 24, 32, 48, 64, 96, 128 — jumps grow with size.
- Inside a component 4–8; related items 12–24; groups 32–48; page sections 64–128 (about half on mobile).
- Space between groups at least double the space inside them.
- Padding at least as large as the gaps inside; cards 16–24 mobile, 24–32 desktop.
- Separate with space first, then background, then border — one separator per boundary.
- Max widths: text 600–700, forms 400–560, dialogs up to 560, page 1200–1280, sidebars 240–280.
- Grid, where content is columnar: 12 desktop / 8 tablet / 4 mobile; margins 16 phone, 24–32 tablet; gutters 16–24.
- Small widths: recompose to one column, full-width primary action, halved section spacing; breakpoints from the content, tested either side.
- Text start-aligned past two or three lines; tables: text start, numbers end, headers match their column.
- Icon buttons: optical padding over equal padding (16 icon side, 24 text side as a first try).
- Touch targets at least 44×44 (platform guidance may require more), 8px minimum between targets.
- Buttons: side padding double the vertical; heights 32 / 40 / 48; equal height to inputs beside them.
- Forms: one column; labels 4–8 above fields; 16–24 between fields; 32–48 between groups; field widths sized to their content.
- Nested radius = outer radius − gap. Full treatment in `surface-consistency`.
- One primary action by default; at most two levels of nested container before structure should become space.
- Blur test for hierarchy; extremes test for content.

## Source audit

What happened to each part of the original reference when adapted for this repository.

| Source material | Disposition |
| --- | --- |
| 4-point scale and where each step goes | Kept, contextual. Subordinate to the project's existing scale and tokens |
| Proximity, group-gap doubling, padding ≥ gaps | Kept as rules of thumb |
| Separate with space, then background, then border | Kept; stacked separators cross-referenced to `slop-audit` effect stacking |
| Figma number variables and 8px big-nudge tip | Omitted as tool-specific; generalised to mapping the scale onto project tokens |
| Max-width starting points | Kept, qualified by content type and density; text measure deferred to `better-typography` |
| 12-column grid, margins, gutters | Qualified. A starting grid for genuinely columnar layouts with no existing system, never a default imposition |
| Below 600px recomposition; check 390 / 768 / 1440 | Qualified. Recomposition kept; widths demoted to example test points, breakpoints derived from content and project |
| Left-align, count edges, right-align numbers, align by eye | Kept. "Left" generalised to reading start for RTL; optical detail deferred to `better-ui` |
| 44px tap targets, 8px separation | Qualified by platform guidance (Apple 44pt, Google 48dp) and the project's accessibility standard |
| Button padding and heights, side-by-side equal heights | Kept, with proportional scaling for density stated |
| One-column forms and field spacing | Kept, with dense parallel forms as a stated exception |
| Nested radius = outer − padding | Kept as a one-line rule; derivation and exceptions owned by `surface-consistency` |
| One primary action per screen | Qualified. Default, not a law; genuinely multi-action interfaces differentiate by grouping and consequence |
| Restrain nested containers | Kept; real elevation/manipulable surfaces excepted, tell owned by `slop-audit` |
| Blur test, real-content extremes, fixed image ratios | Kept as validation steps |
| Closing note on scaling all values up or down | Kept as the governing qualification for every number above |
| Article imagery and social chrome | Omitted; no explanatory job in a skill reference |
