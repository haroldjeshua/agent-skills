# Diagnostic signals

A signal is a question worth asking, not a banned ingredient. One instance usually means nothing; a cluster in the same view is a reason to look harder. Read every entry against the context, audience, intent, and constraints of the work. A signal that survives that reading is a finding. One that does not is taste, and gets dropped.

Use the five lenses in [SKILL.md](../SKILL.md) to decide which signals matter. When you need a named tell with evidence, severity, and a fix, reach for `/slop-audit`; its `interface.md` and `ui-smells.md` carry the fuller catalog for surface patterns. This library is shorter on purpose: it tells you what to notice and what to ask.

`Edges` and `Craft` entries are where distinctiveness lives. `Respect` and `Context` decide whether a familiar pattern is actually wrong here. `Thinking` decides whether any of it deserves changing at all.

Which product, audience, medium, and identity does the design language belong to? Let the five lenses answer; for the named surface cues, see the eighth entry in `slop-audit`'s `ui-smells.md`. This is a judgment, not a list of banned cues.

## Visual signals

### Decorative eyebrow labels · Edges, Respect

- **Looks like:** a small uppercase caption above most headings, often restating them in weaker words — "OUR APPROACH" over "How we work."
- **Why it may indicate generic work:** it manufactures structure. When every section has a label, the labels stop carrying information and become chrome.
- **Ask:** does this label add metadata the heading cannot? What happens if I delete it?
- **Legitimate when:** it encodes category, status, or navigation, especially where people scan or filter by it. Referenced numbering in documentation is a separate case.
- **Consider:** let the heading carry the section; move the metadata into a tag people can use, or into the page hierarchy.

### Excessive rounded containers · Edges, Craft

- **Looks like:** every panel is a large-radius card, nested inside another large-radius card, with tight padding and corners that do not share a centre.
- **Why it may indicate generic work:** the container is the default response to "group things," applied before the grouping has been thought through. Nested curves that miss their concentric relationship look wrong before anyone can name why.
- **Ask:** what does this container do that spacing or a rule would not? Do the inner and outer radii share a centre?
- **Legitimate when:** the surface is a real object with elevation or containment — a sheet, a dialog, a card users manipulate. A consistent radius scale is a system, not a symptom.
- **Consider:** group with space first. If a container stays, set its radius from the inner radius plus the gap and use the project's scale.

### Arbitrary decorative connectors · Edges, Thinking

- **Looks like:** dotted lines, arrows, glowing nodes, and connector rails between sections that encode no relationship and lead nowhere.
- **Why it may indicate generic work:** it borrows the language of systems diagrams to imply structure that is not there. The viewer spends effort tracing a line that means nothing.
- **Ask:** what relationship does this line represent? Would the reader still understand without it?
- **Legitimate when:** the connection is real — a process step, a data flow, a dependency — and the line makes it easier to follow.
- **Consider:** state the relationship in words or in the layout order. If a connector stays, give it a single job and label it.

### Generic gradients · Edges, Craft

- **Looks like:** a purple-to-blue hero wash, gradient text, a glow behind cards, glass surfaces with nothing behind them.
- **Why it may indicate generic work:** it is the default "modern" skin. It adds no information, can hurt contrast, and makes unrelated products look related.
- **Ask:** what does the colour encode? Would the composition still hold as flat surfaces?
- **Legitimate when:** the gradient carries a brand field, encodes data, or models real light or depth in the interface.
- **Consider:** flat ground with one deliberate accent. If colour must carry meaning, give it a legend or a consistent rule.

### Repetitive card layouts · Edges, Respect

- **Looks like:** the same three-column grid of equal cards on every section, each with an icon, a heading, and a short paragraph of similar length.
- **Why it may indicate generic work:** the layout is chosen before the content. Differences in importance, type, and relationship are flattened into identical slots.
- **Ask:** do these items really have the same weight and the same job? What would a layout built around their actual differences look like?
- **Legitimate when:** the items are genuinely parallel — a set of comparable options, a catalogue, a dashboard of peer metrics — and scanning across them matters.
- **Consider:** give the primary item more room, use a list where comparison is textual, or break the grid where the content changes kind.

### Default typography pairings · Edges, Context

- **Looks like:** the serif-italic accent word in a sans headline, the geometric grotesque for UI, the warm cream ground — assembled from memory rather than from the project.
- **Why it may indicate generic work:** the faces became a costume. The problem is the missing reason and the full set of accompanying cues, not the fonts themselves.
- **Ask:** where did this face come from — the brand, the audience, the content, or the first suggestion? Is there already a type decision in the project?
- **Legitimate when:** the face serves the reading task, comes from an existing identity, or is a deliberate part of the concept.
- **Consider:** use the project's face. Otherwise choose one family and one weight strategy, and write down why. For evidence and fixes, use `/slop-audit`.

### Excessive pills and badges · Edges, Respect

- **Looks like:** rounded chips above every heading, status dots on every row, bold and italics and coloured words competing in the same block.
- **Why it may indicate generic work:** emphasis is a scarce signal. When everything is emphasized, the reader cannot tell what matters.
- **Ask:** which of these marks tells the reader something they could not get from the text or position?
- **Legitimate when:** the pill is a filter, a removable value, or a status with a defined mapping. One accent word can be correct.
- **Consider:** one emphasis channel per block. Keep tags for metadata people scan by; delete the ones that restate the heading.

### Uniform layouts and spacing · Edges, Craft

- **Looks like:** every section gets the same padding, the same gap, the same rhythm, regardless of what the content is doing.
- **Why it may indicate generic work:** consistency has replaced hierarchy. Nothing reads as more or less important, so the page feels generated from one mould.
- **Ask:** where should the reader slow down, and where should they move quickly? Does the spacing say that?
- **Legitimate when:** the sections are truly parallel and the uniformity helps comparison or orientation.
- **Consider:** vary rhythm by role, not at random — tighter for related items, wider between distinct ideas. Keep the values on the project's scale.

### Overuse of shadows · Craft, Respect

- **Looks like:** a border, a shadow, a translucent overlay, and an inner card on the same surface; more than one shadow layer; dividers between every row.
- **Why it may indicate generic work:** each effect is a bid for depth and they fight each other. The reader sees chrome before content.
- **Ask:** what is the one depth cue doing the work here? Is there a real layer beneath the overlay?
- **Legitimate when:** elevation signals interactivity or a modal layer, and the shadow has a consistent light source across the product.
- **Consider:** one primary depth device per surface. Use space to group; keep overlays for real layering.

### Predictable hero sections · Edges, Context

- **Looks like:** oversized headline, eyebrow, two-line subhead, two buttons, three logo placeholders, screenshot floating at an angle.
- **Why it may indicate generic work:** the structure is a template with the product name swapped in. It gives every site the same opening regardless of what the product does.
- **Ask:** what does a person need to understand in the first five seconds, and is that what the hero delivers? What would a hero built for this product specifically look like?
- **Legitimate when:** the audience is broad and arriving cold, and the familiar structure removes questions rather than adding them.
- **Consider:** lead with the strongest proof or the product's actual behaviour. Cap display type so the message fits, and keep the body copy readable.

### Generic dashboard patterns · Context, Respect

- **Looks like:** a grid of KPI cards, a dense multi-series chart, a legend that repeats direct labels, and a sidebar of icons nobody can name.
- **Why it may indicate generic work:** detail is used as a proxy for rigour. More marks than questions makes the reader work harder, not smarter.
- **Ask:** what question is this view built to answer? Which marks answer it, and which are decoration?
- **Legitimate when:** the reader is an analyst who asked for the density, and the information is genuinely used in decision-making.
- **Consider:** one question per chart, direct labels, and a layout ordered by the decision the reader makes. For the tell catalog, use `/slop-audit`.

### Over-polished or generic imagery · Edges, Context

- **Looks like:** glossy 3D blobs, abstract gradient meshes, handshakes, and stock people pointing at a whiteboard — imagery that could illustrate any product.
- **Why it may indicate generic work:** it fills a slot where evidence or a point of view should be. Polish substitutes for specificity.
- **Ask:** what does this image tell me that the words do not? Could it appear on a competitor's page unchanged?
- **Legitimate when:** the image is a real artifact — a product shot, a diagram, documentation, a person with actual relevance.
- **Consider:** show the work itself. If the image stays, make it specific to this context and give it a caption that carries information.

## Writing signals

### "It's not X, it's Y" · Thinking, Edges

- **Looks like:** "This isn't a tool. It's a way of thinking." The construction used to lend weight to a modest claim.
- **Why it weakens the writing:** it borrows significance from a contrast the reader did not ask for. Repeated, it becomes a rhythm that fills space instead of making a point.
- **Ask:** what is the actual claim? Does the contrast change it, or only decorate it?
- **Legitimate when:** a real distinction the reader needs — correcting a misunderstanding, separating two confusable things.
- **Consider:** state the claim directly. If the distinction matters, name the two things precisely instead of staging them.

### Inflated significance · Thinking

- **Looks like:** "fundamentally reimagines," "a new era for," "at the heart of," every modest feature described as transformative.
- **Why it weakens the writing:** the stakes are asserted rather than shown. Readers learn that the emphasis is cheap and stop trusting it.
- **Ask:** what changed, for whom, and by how much? Can I point to it?
- **Legitimate when:** the change is genuinely large and the evidence is in the piece.
- **Consider:** describe the change and let the reader judge its size. Replace the adjective with the fact.

### Empty commentary · Respect, Thinking

- **Looks like:** a paragraph that restates the heading, helper text that repeats the label, three sentences where one would do.
- **Why it weakens the writing:** it assumes the reader needs persuading at every step and buries the action under filler.
- **Ask:** does this sentence add a fact, an instruction, or a constraint? If I remove it, what is lost?
- **Legitimate when:** the extra line redirects a reader who would otherwise misread, or carries a caveat with real consequences.
- **Consider:** delete it. Let labels, examples, and structure carry the meaning.

### Unnecessary introductions · Respect

- **Looks like:** "In this article, we'll explore..." before the content starts, or a setup paragraph that announces what the first section already does.
- **Why it weakens the writing:** it delays the point and spends the reader's attention on the author's plan.
- **Ask:** what would the reader miss if the piece started at the first substantive line?
- **Legitimate when:** the reader needs orientation — a long document, a mixed audience, a piece whose order is deliberately unusual.
- **Consider:** open with the finding, the question, or the scene. Put the map after the reader has a reason to want it.

### Repetitive summaries · Respect

- **Looks like:** the closing section restates the introduction and each section's takeaway in slightly different words.
- **Why it weakens the writing:** it repeats the reading instead of completing it. Nothing is added after the work is done.
- **Ask:** what does the ending give the reader that the body did not?
- **Legitimate when:** the summary is an operational artefact — an executive summary, a decision record, a reference the reader will return to.
- **Consider:** end on the implication, the unresolved question, or the next action. A short close beats a second table of contents.

### Unsupported authority · Thinking, Context

- **Looks like:** "studies show," "users want," "best practice dictates," with no source, no observation, and no domain.
- **Why it weakens the writing:** it asks for trust on credit. It also hides the real reasoning, which may be sound but unstated.
- **Ask:** where did this claim come from? Is it evidence, experience, convention, or preference?
- **Legitimate when:** the source is named or the claim is clearly framed as your own judgment.
- **Consider:** cite the source, describe the observation, or own the opinion. If it is unknown, leave it open — do not fill the gap with certainty.

### Excessive polish · Edges, Craft

- **Looks like:** every sentence smoothed to the same rhythm, no rough edges, no specificity that might date, a voice with no fingerprint.
- **Why it weakens the writing:** it reads as processed. The peculiar detail that made the observation worth writing is the first thing removed.
- **Ask:** which sentence could only have been written by someone who was actually there?
- **Legitimate when:** the document is reference material — specs, API docs, legal text — where uniformity helps the reader.
- **Consider:** keep the concrete detail, the qualified claim, and the sentence that sounds like you. Polish for clarity, not for blandness.

### Generic metaphors · Edges

- **Looks like:** "a tapestry of," "navigating the landscape," "at the intersection of," "a symphony of parts."
- **Why it weakens the writing:** the image is preloaded and carries no information about the thing being described. It signals style rather than seeing.
- **Ask:** what does the comparison reveal that the literal description would not?
- **Legitimate when:** the metaphor is precise, sustained, and drawn from the subject's own domain.
- **Consider:** say what the thing does. If a comparison helps, find one that belongs to this piece.

### Artificially structured prose · Thinking, Respect

- **Looks like:** rigid three-part patterns in every paragraph, "first / second / third" for two ideas, a takeaway box after each section, headings that promise symmetry the content cannot keep.
- **Why it weakens the writing:** the scaffold becomes the argument. The reader can feel the template under the sentences.
- **Ask:** does this structure help the reader hold the idea, or is it a shape chosen in advance?
- **Legitimate when:** the content is genuinely parallel — a comparison, a procedure, a reference — and the form mirrors the task.
- **Consider:** let the idea set the shape. Break the pattern where the material changes gear.

### False certainty · Thinking, Context

- **Looks like:** "will definitely," "always," "the truth is," confident claims about audience behaviour, timelines, or outcomes with no basis given.
- **Why it weakens the writing:** it closes questions that are still open and makes the author look careless when reality disagrees.
- **Ask:** what is the basis, and how strong is it? What would make this claim wrong?
- **Legitimate when:** the claim is verified, or it is a decision being stated as a decision rather than as a fact about the world.
- **Consider:** qualify honestly — "in this context," "our evidence suggests," "this is a bet we are making." Leave the unresolved part unresolved.

## Rules for using this library

- Presence is not a verdict. A gradient, a badge, or a metaphor is a reason to ask, not a fault to record.
- This is not a blacklist. Context, audience, intent, and constraints decide; a ban on patterns would be the same failure in reverse. If a choice would fit an unrelated product in a different domain, send it back to lens 04.
- Prioritise impact over count. One misplaced hierarchy outranks twelve tasteful pills.
- Preserve what works. Do not rewrite a piece because everything is technically improvable.
- Look for clusters. A single eyebrow is a choice; an eyebrow above every heading is a system.
- Send missing context to lens 04, not to the imagination. Ask, investigate, or state the assumption.
- For an evidence-and-fix table of surface tells, use `/slop-audit` instead of expanding this library into a second catalog.
