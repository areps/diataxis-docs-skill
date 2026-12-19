# Theory: foundations, the map, the key distinctions, quality

## Foundations — why exactly four

Diátaxis rests on one principle: documentation must serve its users' needs. Its user is a **practitioner in a domain of skill** (a craft: using a tool, a programming language, flying an aircraft, a whole profession).

Any craft has two dimensions:
- **Action / cognition** — practical knowledge (knowing how, what we do) vs theoretical knowledge (knowing that, what we think). Bound together but distinct.
- **Acquisition / application** — being *at study* (acquiring the craft) vs *at work* (applying it). Also distinct but bound together.

Two dimensions define the whole territory, giving exactly four quarters. The number isn't arbitrary.

| Need | Addressed in | User | Documentation |
|---|---|---|---|
| learning | tutorials | acquires craft | informs action |
| goals | how-to guides | applies craft | informs action |
| information | reference | applies craft | informs cognition |
| understanding | explanation | acquires craft | informs cognition |

## The map

Diátaxis is a two-dimensional *structure*, not a list. Each type sits in relation to the others; the boundaries highlight the distinctions. This gives readers clear expectations and authors clear guidance about purpose, style and placement of each piece.

**Problem of structure:** without a general architecture, authors organise around product features, producing inconsistency (wild inconsistency across a portfolio of docs). Any content-type scheme helps, but arbitrary lists leave authors unsure where things go. Structural faults also infect content.

**Blur:** neighbours on the map share a property, so they bleed together:
- guide action → tutorials & how-to guides
- serve application (work) → how-to guides & reference
- contain propositional knowledge → reference & explanation
- serve acquisition (study) → tutorials & explanation

Blurring puts style and content in the wrong places and creates structural problems that make discipline harder still. Worst case: tutorials and how-tos collapse into each other and serve neither need.

**Journey around the map:** users enter anywhere and switch types moment to moment, but a natural cycle exists: learning (dive in under guidance) → goals (put skill to work) → information (consult reference when work demands unknown facts) → understanding (reflect away from work) → back to the start, deeper or on something new.

## Tutorial vs how-to guide (most common conflation)

Shared: both are practical, ordered steps for someone with hands on the machinery, promising success if followed. The difference is the need: **study vs work**.

Illustration: a medical student learning to suture on synthetic skin pads under a tutor (tutorial) vs a surgical team following an appendectomy manual (how-to).

| Tutorial | How-to guide |
|---|---|
| helps a learner gain basic competence | helps a competent user do a task correctly |
| a learning experience; what matters is what the learner does | directs the user's work |
| carefully managed path to a conclusion | safest route to the goal, but the real world can't be managed |
| familiarises with tools, language, behaviour | assumes that familiarity |
| contrived, prepared setting | real world |
| eliminates the unexpected | prepares for the unexpected |
| single line, no choices | forks and branches ("if this, then that") |
| must be safe; can always restart | can't promise safety; maybe one chance |
| teacher is responsible for trouble | user is responsible for trouble |
| learner may not know what to ask | user is assumed to ask the right questions |
| explicit about basics, even embodied ones (where to type, how long to wait) | relies on implicit knowledge |
| concrete, particular | general; many things unknowable in advance |
| teaches general skills | completes a particular task |

**Not basic vs advanced.** How-tos can cover routine, simple procedures; tutorials can be highly advanced (an experienced anaesthetist on a "difficult neonatal intubations" course is still in a lesson). Mixing teaching into a real procedure manual would be deadly in medicine; in software it causes constant low-level frustration and drives away newcomers.

## Reference vs explanation

Both are theory (no steps). The difference is again application vs acquisition — work vs study. Usually easy (a tide table vs an article on why tides happen), but intuition slips, typically when reference grows expansive and examples turn into "why"/"what if" discussion. That harms the reference (obscured by digressions) and the explanation (never allowed to develop). Test: would they consult it while executing a task, or after stepping back to think?

## Quality

- **Functional quality:** accuracy, completeness, consistency, usefulness, precision. Independent of each other, objective, measurable against the world, experienced by authors as constraints, and any lapse is obvious to users.
- **Deep quality:** feels good to use, has flow, fits human needs, beautiful, anticipates the user. Interdependent, subjective (judged against the human), recognised rather than measured, conditional on functional quality, and experienced as liberation/invention.

Users feel deep quality even if they can't name it (like clothing that fits and moves with you). Authors must understand *what* makes it good.

Diátaxis's role:
- It cannot supply functional quality, but it **exposes lapses** — mirroring code structure in reference reveals gaps; stripping explanation out of a tutorial reveals steps the reader was left to work out.
- It helps **create conditions for deep quality**: categories based on needs make docs fit users; keeping modes separate preserves flow (e.g. no explanatory digression interrupting a how-to).
- Limits: principles, not a formula. It doesn't make docs beautiful by itself and doesn't replace UX, interaction or visual design skills.

## Origins and scope

Created by Daniele Procida (earlier version at documentation.divio.com, written 2014–2021). Initially for software product docs; since applied to scientific research (Software Sustainability Institute fellowship, 2021), internal corporate docs, organisational management, education, at scale, and even note-taking and household systems. Used in hundreds of projects (e.g. Vonage, Gatsby, Cloudflare developer docs). Cite as diataxis.fr; source at github.com/evildmp/diataxis-documentation-framework.
