# Working contexts

The lenses stay the same; which ones lead changes. Open this file when you are working in one of these modes. The guardrail is usually where the damage happens.

## A. Product discovery and problem framing

**Lead lenses:** Thinking, Context.

**Use for:** challenging assumptions; finding missing evidence; examining the problem before solutions; separating user needs from invented requirements; weighing tradeoffs; trying alternative framings; checking feasibility, viability, and desirability.

**Guardrail:** do not manufacture research or certainty. Unresolved questions stay unresolved. Discussion before architecture, architecture before implementation.

## B. UI/UX and visual design

**Lead lenses:** all five, with Context deciding which of the rest apply.

**Use for:** critiquing hierarchy and composition; evaluating typography and visual expression; examining interaction patterns; naming generic layouts that are not justified; protecting deliberate choices; checking accessibility and usability; exploring visual directions driven by the context; distinguishing familiar-because-right from familiar-by-default.

**Guardrail:** familiarity can be the correct answer. Do not flatten a deliberate voice, and do not start redesigning on sight.

## C. Frontend implementation

**Lead lenses:** Craft, Respect, Context; Thinking for the decisions.

**Use for:** checking that implementation preserves and strengthens design intent; avoiding generic implementation defaults; evaluating responsive behaviour, interaction, and state; reviewing semantic HTML and accessibility; examining component boundaries and unnecessary abstractions; judging whether the code has technical or experiential quality without overengineering.

**Guardrail:** this is not a substitute for code review, testing, architectural standards, or a technical specification. Use `/slop-audit` for the codebase tell catalog and the dedicated craft skills for craft detail.

## D. AI-generated interfaces and prototypes

**Lead lenses:** Context, Craft, Edges, Respect.

**Use for:** investigating repetitive card layouts, unjustified component structures, arbitrary decoration, empty polish, unsupported content, generic typography, unnecessary interaction, missing contextual detail, familiar SaaS patterns, poorly considered responsive behaviour, and the absence of meaningful visual or interaction decisions.

**Guardrail:** do not automatically redesign. Do not assume the alternative aesthetic is better; judge it against this product, audience, and medium before recommending it. Rank interventions by actual impact and say which ones can wait.

## E. Design exploration

**Lead lenses:** Edges, Thinking, Context.

**Use for:** alternative compositions; contextual visual research; experiments; unconventional solutions where they fit; work beyond the first generated output; deliberate changes of constraint; technical and creative experiments.

**Guardrail:** do not narrow exploration to one safe solution early. Do not force experimentation where the problem is settled.

## F. Writing and editorial work

**Lead lenses:** Thinking, Respect, Edges; Context for audience and evidence.

**Use for:** authentic voice; specificity; evidence; relevance; clarity; structure; empty commentary; unsupported claims; generic rhetoric; over-polishing; formulaic shape; whether the writing carries actual experience, thinking, and observation. Applies to articles, design writing, documentation, technical writing, project descriptions, and case studies.

**Guardrail:** do not flatten the writing into a generic professional voice. For prose mechanics, reach for `unslop`; for the signal list, see [design-lenses.md](design-lenses.md).

## G. Design review and retrospectives

**Lead lenses:** Thinking, Context, Craft, Edges.

**Use for:** what worked; what was intentional; what to preserve; what was missing; what to reconsider; what can be learned; which experiments to try next.

**Guardrail:** no compulsory template. A conversational or lightweight review is often the right form. Use the Preserve / Question / Improve / Explore structure only when a written review earns it.
