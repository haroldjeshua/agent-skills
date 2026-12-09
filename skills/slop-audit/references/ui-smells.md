# LLM UI smells

Eight patterns that show up when an interface is assembled from remembered "modern software" cues instead of from the product. They are diagnostic, not a design standard: a monospace label, a purple button, or a badge is not slop on its own. A cluster in one view with no job is.

Use this alongside [interface.md](interface.md). That file holds the general tells for type, composition, color, and copy; this file adds the specific LLM clusters and their exceptions. Prose mechanics stay in `unslop`. The judgment about whether an unconventional direction is right for this product stays with `/design-against-the-average`.

The test underneath all eight is the motivated move: does the element orient the user, communicate state, or reduce friction? If it only announces that the maker knew how to make it, delete it. The usual sources are convergence on a remembered template, flamboyance rewarded by quick review, and implementation context leaking into user-facing copy. Use those to explain a pattern, not to convict a single element.

## 1. Monospace eyebrows and tactical furniture

**Looks like:** a tiny, tracked-out uppercase mono label above most headings or cards — `01 — FUNCTION, NOT FORM // ACTIVE | 37 UNITS`, `// SYSTEM STATUS: OPTIMAL` — often with a code comment, a divider, and an index that nothing references.

**Why it may be problematic:** it manufactures technical credibility. The label usually restates the heading in weaker words, and mono plus caps slows reading. It is the general eyebrow, caps-as-texture, and mono-overuse tell deployed as a costume.

**Verify in context:** count how many headings carry one. Check whether the numbers or status words are referenced anywhere. Read the label without the heading: does it add metadata a person scans by? See [interface.md](interface.md#eyebrow-and-numbering-chrome), [caps as texture](interface.md#caps-as-texture), and [monospace overuse](interface.md#monospace-overuse) for the general tells.

**Remediation:** delete the eyebrow and let the heading carry the section. If there is real metadata, make it a usable tag or move it into the page hierarchy. Keep numbering only where order matters or the numbers are cited.

**Exceptions:** genuine terminal output, serial numbers, log lines, and referenced steps or legal numbering. A short tracked caps label that encodes category or status in a dense scanning UI can be correct. A mono face used for code, IDs, or tabular data is doing its job, not smelling.

## 2. Context leakage in copy and headers

**Looks like:** the UI explaining its own implementation, brief, or prompt — "Built with Hugo. Written from Neovim.", "100% client-side processing", "One campus. One app.", "Real services, no mocks.", "Your upload is in the queue" on a static view, or a database value exposed as a label (`relation: known` becomes "Save 3 contacts as known people"). Check the exceptions before flagging a claim the user actually needs.

**Why it may be problematic:** the maker's context has replaced the user's task. The tool describes how it was built rather than what it lets someone do, and internal state or architecture appears where no one asked for it.

**Verify in context:** read each string as the person using the tool would, and ask what decision or action it changes for them. Separate a real user-facing fact — "Files stay on your device" on a privacy-sensitive product — from a build detail that merely sounds reassuring, such as "Built with modern React hooks".

**Remediation:** rewrite toward the person's task, or delete the string. Move implementation notes to documentation, code comments, or an engineering-facing view where they have an audience.

**Exceptions:** privacy, security, offline, and compliance claims are legitimate when they answer a question the user actually has. Status reflecting a real user-facing process, such as "Syncing 3 items", is information rather than leakage. Internal tools may surface infrastructure deliberately when their operators need it.

## 3. Pulsing badges and fake telemetry

**Looks like:** a pulsing green or blue dot, or an `ACTIVE` / `VERIFIED` / `LIVE` / `SYSTEM READY` pill attached to something that is always that way — a profile that is active whenever logged in, an internal logo that is "verified", a static page that is "synced".

**Why it may be problematic:** it borrows the language of live monitoring for a default state. The animation asks for attention and reports nothing, so the reader learns to ignore the badge, including the ones that matter.

**Verify in context:** does the state actually change, and is there a contrasting state the badge distinguishes? Is motion representing an in-flight process, or only pulsing? Check contrast and `prefers-reduced-motion`. The general emphasis case is in [interface.md](interface.md#tag-and-emphasis-inflation); motion belongs to `review-animations` or `animation-polish`.

**Remediation:** reserve badges for exceptional or changing states with a defined mapping. Use a plain label for a permanent attribute. Animate only for work in progress, and honor reduced motion.

**Exceptions:** a filter, a removable value, or a status with a real mapping is a legitimate pill. A pulse for an active upload, sync, or connection attempt is real telemetry. Operational dashboards may show dense status because that is the task; see [chart and diagram density](interface.md#chart-and-diagram-density).

## 4. Generic purple / aurora aesthetics

**Looks like:** an unprovoked indigo/violet primary (`#6366f1`, `#8b5cf6`), a 135° two-stop gradient, and large blurred gradient "aurora" blobs behind the content; glass blur on surfaces with nothing real behind them.

**Why it may be problematic:** it is the most over-represented template skin, so unrelated products start to look related. Gradients and glow can hurt contrast, and the palette is chosen from memory rather than from the project.

**Verify in context:** compare with the project's tokens and brand. Does the color encode anything? Would the page still hold as flat surfaces? [interface.md](interface.md#gradient-and-glow) has the general tell; `baseline-ui` sets the craft and contrast bar.

**Remediation:** use one deliberate accent grounded in the product's own identity, and prefer a flat, confident surface where a gradient adds no information. If a gradient does real work — data encoding, a brand field, modeled light — keep it and give it a rule.

**Exceptions:** purple is a legitimate brand or domain color. Gradients that encode data or model real depth are functional. The tell is the unmotivated default cluster, not any particular hue or hex value.

## 5. Fingernail cards and card inception

**Looks like:** a curved notch or colored pill tab poking out of a card's top edge ("fingernails"), or cards nested inside cards inside a `repeat(auto-fit, minmax(280px, 1fr))` grid, each with a border, shadow, tight padding, and an icon.

**Why it may be problematic:** containers have replaced hierarchy. Rather than deciding what is primary, the layout wraps every item in the same box at the same weight, so the eye sees chrome before content. The notch is decoration that implies a meaning it does not carry.

**Verify in context:** count nested bordered containers and ask what each does that spacing or a rule would not. Check whether radii share a center ([interface.md](interface.md#concentric-radius)) and whether depth devices are stacking ([interface.md](interface.md#effect-stacking)).

**Remediation:** separate content with space, divider rules, and typographic scale. Make the primary workspace large and asymmetric; keep secondary details compact. Remove the notch unless it is a real affordance, and flatten nesting that only repeats the outer container.

**Exceptions:** a card is the right object when people manipulate it or it genuinely has elevation — a sheet, dialog, kanban tile, or product card. A tab, ribbon, or notch that marks a real state or category with a documented mapping is functional. Parallel data in a catalogue or dashboard may legitimately use a grid.

## 6. Emoji and icon over-decoration

**Looks like:** an emoji prefix on every heading, nav item, and bullet (`🚀 Fast Performance`, `✨ Smart Workflows`, `💡 Pro Tip`), or a mixed icon set where icons decorate rather than clarify.

**Why it may be problematic:** emojis are used as zero-dependency iconography, and because they render in color at differing weights, they fight a consistent visual system. Every item gets the same badge-like prefix, so none of them gains emphasis.

**Verify in context:** is the emoji or icon carrying meaning the text does not, or is it a decoration slot filled on every row? Is there one consistent family and stroke weight? Do not re-audit prose emoji mechanics here; that belongs to `unslop`.

**Remediation:** in UI controls and headings, replace decorative emoji with nothing or with a consistent single-weight icon set used where it adds clarity. Give the icon a functional job — navigation, status, action — and keep one visual language across the product.

**Exceptions:** emoji can be the product's content or voice — chat, social reactions, a consumer app whose identity uses them — and a brand may deliberately use them. An icon is correct when it is a recognized affordance. This entry covers UI decoration only; prose puffery and decorative emoji in writing stay in `unslop`.

## 7. Performative marketing copy

**Looks like:** every screen written like an insecure landing page — "Elevate / Supercharge / Unleash / Streamline" verbs, "It's not just a dashboard — it's your command center", a login screen with four slogans, a hint that repeats its button, or a disabled button labelled with an instruction instead of an outcome.

**Why it may be problematic:** copy performs enthusiasm where the product should explain itself. When the maker does not know what a screen does, the gap fills with corporate optimism and the actual action gets buried.

**Verify in context:** can you name the action and the outcome in plain words? Does the line add a fact, instruction, or constraint, or only restate the label? The general product-voice tell is in [interface.md](interface.md#voice-inflation); prose mechanics go to `unslop`.

**Remediation:** write literal, humble nouns and verbs — "Assign bugs, track progress, ship updates" instead of "Supercharge your team's velocity". Put one clear label on the control and delete the sentence that repeats it. Rename a disabled "Select items to import" to the action it enables once items exist.

**Exceptions:** marketing surfaces, onboarding, and brand voice legitimately persuade, and one tagline can be right on a landing page. The tell is the same register on every utility screen, especially when it hides the next action.

## 8. The second-order "tasteful AI" trap

**Looks like:** the over-correction to a predictable indie aesthetic — a warm oatmeal ground (`#FBF9F5`), a Fraunces/Playfair/Cormorant serif paired with JetBrains Mono, terracotta/clay/sage accents, and decorative `//` slashes on headings.

**Why it may be problematic:** the counter-trend to slop has become its own statistical average. Replacing purple gradients with a cream-and-serif costume is not judgment; it is a different remembered template, and it can be just as wrong for the domain.

**Verify in context:** would this design be at home on an unrelated product in a different medium? Did the direction come from the product, audience, and identity, or from a mood board of "tasteful" sites? The judgment call belongs to `/design-against-the-average`, especially its Edges, Context, and Craft lenses. Do not turn this entry into a banned-font list.

**Remediation:** record that the rationale is missing, then hand the direction question to `/design-against-the-average`. Change nothing unless asked. If the only reason is that the previous look was generic, there is no design reason yet.

**Exceptions:** an editorial product, a heritage brand, or a publication may genuinely want a warm paper-and-serif language. This is a diagnostic for unexamined direction, not a prohibition on serif fonts, cream grounds, or terracotta.

## Source audit

| Source idea | Disposition |
| :--- | :--- |
| Motivated move / filmmaker's rule | Adopted as framing; already the premise of SKILL.md |
| Distributional convergence, RLHF flamboyance, context leakage | Kept as explanations; only context leakage became a standalone tell (2) |
| Monospace eyebrows and tactical furniture | Integrated as (1); overlaps interface.md eyebrow/caps/mono, cross-referenced |
| Context leakage in copy and headers | Integrated as (2); new coverage |
| Pulsing badges and fake telemetry | Integrated as (3); new coverage |
| Generic purple / aurora aesthetics | Integrated as (4); narrowed to the unmotivated default skin, hex values are examples |
| Fingernail cards and card inception | Integrated as (5); notch/tab and grid nesting are the new specifics |
| Emoji and icon over-decoration | Qualified as (6); limited to UI iconography, prose mechanics stay in `unslop` |
| Performative marketing copy | Qualified as (7); UI copy patterns here, general ad-copy prose in `unslop` |
| Second-order "tasteful AI" trap | Integrated as (8) as a diagnostic; judgment delegated to `/design-against-the-average`, taxonomy not copied there |
| Quick checklist table | Rejected; the catalog and triage in SKILL.md already serve that role |
| "Ban emojis entirely", "never animate a badge", "always use neutrals" | Rejected as absolutes; replaced with verification questions and explicit exceptions |
