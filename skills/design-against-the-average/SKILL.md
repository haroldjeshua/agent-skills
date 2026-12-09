---
name: design-against-the-average
description: Design Against the Average is a contextual critical lens for keeping judgment, intentionality, distinctiveness, and craft in product thinking, design, frontend implementation, and writing. Use when work drifts toward generic, predictable, hollow, over-polished, or contextually inappropriate defaults, when asked to critique a design or a piece of writing, when pushing past the first obvious solution, or when reviewing a decision before implementation. Not an AI detector, a style guide, or a replacement for slop-audit or project standards.
---

# Design Against the Average

A lens for decisions, not a checklist for outputs. Use it to notice when work has settled for the averaged answer — the one any capable model or any competent template would produce — and to decide what, if anything, deserves a better one.

The aim is to keep you in the loop: your context, your taste, your call. The result is a short, reasoned set of observations and options, not a redesign and not a verdict on whether AI touched the work.

## When to reach for it

Use this lens when the question is open: what problem is this, who is it for, what would make it distinctly itself, is this the right level of craft? Use `/slop-audit` when the question is narrow: find the tell, cite it, fix it. Both can share a session; they should not share a finding. If a slop audit already named and triaged the surface tells, do not repeat them here.

For a surface catalog of a tell, use slop-audit's `interface.md`, `ui-smells.md` for LLM-specific clusters, or `codebase.md`. For prose mechanics, use `unslop`. For a craft bar, use the relevant craft skill. This lens decides which of those questions matters and in what order.

## Boundaries

This is not an AI detector, a universal aesthetic blacklist, a compulsory pass on every output, or a mandate to be experimental. It does not replace project standards, code review, tests, or a design system. It is not a licence to criticise everything to look discerning.

It is a way to challenge shallow reasoning, read the room, keep deliberate choices, and find the strongest expression of an idea the context will support.

## The five lenses

Each lens is a question. Ask the ones the situation calls for; you do not need all five every time. The diagnostic signal library is in [references/design-lenses.md](references/design-lenses.md); context-specific uses are in [references/contexts.md](references/contexts.md).

### 01 Thinking — has the work actually been thought through?

- Can you state the problem in your own words, and why this framing rather than another?
- Which statements are facts, which are assumptions, and which unknowns are being left open on purpose?
- What decision has a real reason behind it, and what tradeoff was accepted?
- Does the output show consideration of consequences, or does it just complete the prompt?
- Is a choice motivated by this work, or by the desire to look like work that has choices?
- Is AI extending your judgment or standing in for it?

Challenge shallow reasoning. Do not demand a written justification for every small decision. An unanswered question is a valid result; a fabricated answer is not.

### 02 Respect — does this respect the person receiving or using the work?

- What is the person trying to do, and how much time and attention does this cost them?
- Where is the friction: visual, cognitive, interaction, or temporal?
- Does the hierarchy match the person's actual priorities?
- Is every element, sentence, and step earning the attention it takes?
- Can the intended audience actually use and understand this?
- Does the visual language help this person, however tasteful it is, or does it perform taste at their expense?

Applies to interfaces and writing alike. Dense, detailed, or complex work can be respectful when the task demands it; minimalism is not the same thing as care.

### 03 Edges — what makes this distinctly itself?

- With the name removed, would you recognise whose work this is?
- Which decision here could not have been made for a different project?
- What character did polish sand off?
- Where is the edge outside the visuals: in the interaction, structure, language, concept, behaviour, implementation, or constraint?
- Is the experiment serving the idea, or performing that it is experimental?
- Is the distinctiveness specific to this product and medium, or the current anti-generic costume? A different costume is not a point of view.

Keep deliberate unconventionality. Do not normalise it away, and do not add it where it has no job.

### 04 Context — what is missing from the model's understanding?

- Who is this for, where, and under what conditions will it be used?
- Which constraints are real — technical, business, legal, cultural — and which are assumed?
- What do this project's conventions, research, and past decisions already settle?
- What evidence would change this, and do we have it?
- Does the design language come from this product, audience, and medium, or from a remembered template — including the "tasteful" one?

Name gaps; do not invent answers. Ask when the unknown would change the work, investigate when you can, and state your assumption when you cannot. Ignore unknowns that do not matter.

### 05 Craft — is this the best expression of the idea?

- Is the execution as considered as the idea?
- Where does the technology carry meaning, and where is it decoration?
- What would a careful practitioner notice that a first pass missed?
- Is the level of polish right for this stage and this project?
- Is the result merely functional, or genuinely well made?
- Would a careful practitioner in this domain read this as fitting, or as a style applied from elsewhere?

Craft is proportional. It is not complexity, maximum polish, elaborate motion, or effort spent for its own sake.

## Critique protocol

Use this when reviewing existing work or when a decision is about to be made. Keep the steps; scale the detail.

1. **Establish the outcome and context.** Say what the work is for and what is known, assumed, and unknown. Completion: the goal and the gaps fit in one or two sentences.
2. **Name what already works.** Identify what is effective, intentional, or distinctive before touching anything. Completion: at least one thing is marked to preserve, or its absence is stated.
3. **Surface the weak reasoning.** Point to assumptions, gaps, and unsupported decisions. Completion: each finding is labelled assumption, gap, or unsupported, with a location.
4. **Look for the average.** Check for generic defaults and complexity with no job. Completion: each candidate names the job it fails to do.
5. **Judge impact.** Rate findings by what they change for the person and the goal, not by how many you found. Completion: a short ordered list, highest impact first.
6. **Prioritise.** Choose the few interventions worth making now. Completion: the list is short enough to act on.
7. **Propose proportionate improvements.** Match the fix to the task and stage. Completion: each proposal is concrete and small enough to evaluate.
8. **Explore only when it adds value.** Offer alternatives tied to a specific problem. Completion: every alternative names the problem it addresses.
9. **Explain the reasoning.** Say why each recommendation follows from a lens and the context. Completion: no recommendation is left as a bare preference.
10. **Hand the decision back.** Present options, not verdicts. Completion: the next move is yours, and nothing in the critique invents evidence or rationale.

## Review structure

When a written review helps, group it as **Preserve**, **Question**, **Improve**, **Explore**, in that order. Preserve names what must survive. Question holds decisions and assumptions worth revisiting. Improve lists the few ranked changes. Explore holds experiments with a reason to exist. The structure is optional: a one-line observation is the right answer for a small task; a substantial design review earns more detail.

## Human ownership

The final decisions are yours. AI may explore, execute, analyse, and refine. It must not invent rationale, research, user behaviour, requirements, or evidence, and it must not quietly make the judgment for you.

Quality is not measured by how little AI was used, how few common patterns appear, how unusual the result looks, or how thoroughly AI traces are scrubbed. It is measured by purpose, context, intentionality, craft, evidence, usability, and decisions you can defend.

## Operating constraints

- Apply the lenses contextually, never mechanically.
- Do not redesign, refactor, or critique unprompted.
- Say the useful thing and stop. Extra length is not extra rigour.
- Do not prescribe a house style or force an experiment. Do not swap one generic aesthetic for another; "anti-slop" is not a direction.
- Treat your taste as taste, not as a fact about the work.
- Stay quiet when your contribution would be insignificant.
- Read an existing slop-audit table rather than re-running it.
