---
name: diataxis-docs
description: Write, classify, review or restructure technical documentation using the Diátaxis framework (tutorials, how-to guides, reference, explanation). Use for any docs, README, runbook, user guide, KB article, SOP or doc-site work, including "what kind of doc is this", "fix our docs", or "write a guide for X".
---

# Diátaxis documentation skill

Based on the Diátaxis framework by Daniele Procida (https://diataxis.fr). This skill restates its method in working form. Detailed guidance per type lives in `references/`.

## Core idea

Users of a product or craft have exactly four documentation needs, and each needs its own kind of document written its own way:

| | Tutorial | How-to guide | Reference | Explanation |
|---|---|---|---|---|
| Oriented to | learning | goals | information | understanding |
| User's question | "Can you teach me to…?" | "How do I…?" | "What is…?" | "Why…?" |
| Purpose | give a learning experience | help reach a specific goal | describe the machinery | illuminate a topic |
| Form | a lesson | a series of steps | dry description | discursive discussion |
| Verbs | introduce, educate, lead | guide | state, describe, inform | explain, clarify, discuss |
| Cooking analogy | teaching a child to cook | a recipe | nutrition label on a packet | a book on food history and science |

Two axes generate the four types (that is why there are four, not three or five):
- **Action vs cognition**: does the content guide what the user *does* (practical, know-how) or what they *know* (propositional, know-that)?
- **Acquisition vs application**: is the user *at study* (acquiring skill) or *at work* (applying skill)?

## The compass (use this whenever unsure)

Ask two questions: action or cognition? acquisition or application?

| Content informs… | and serves the user's… | → it belongs in |
|---|---|---|
| action | acquisition of skill (study) | **Tutorial** |
| action | application of skill (work) | **How-to guide** |
| cognition | application of skill (work) | **Reference** |
| cognition | acquisition of skill (study) | **Explanation** |

Use the terms loosely (action = doing/steps; cognition = knowing/thinking; acquisition = study; application = work). Apply the questions at any zoom: a whole document, a section, a paragraph, a single sentence. Phrase them several ways: "Am I writing for X or Y?", "Is this text doing X or Y?", "Does the user need X or Y?". Don't trust intuition alone; it is often confidently wrong, especially between neighbours on the map.

## The blurring problem

Each type has natural affinity with its neighbours, and most documentation problems come from letting them bleed together:
- Tutorials ↔ how-to guides (both guide action): **the most common and most harmful conflation**.
- How-to guides ↔ reference (both serve work): guides bloated with every option.
- Reference ↔ explanation (both hold knowledge): "why" digressions inside API docs.
- Tutorials ↔ explanation (both serve study): lessons drowned in background.

Fix: keep each piece in one mode; where the other mode is genuinely needed, **link to it** instead of inlining it.

## Rules per type (summary; read the reference file before writing a full piece)

**Tutorial** (`references/tutorials.md`): a lesson the author is fully responsible for. Show where the learner is going ("In this tutorial we will build…", never "you will learn…"). Every step produces a visible result. Narrate what to expect and what to notice ("You should see…", "Notice that the prompt changed"). One line, no options or alternatives. Concrete, not abstract. Minimal explanation: one clause plus a link. Must work for every user, every time; test it on real users. Use "we". End by describing what they built.

**How-to guide** (`references/how-to-guides.md`): directions for a competent user with a real goal. Title as "How to <goal>". Framed around the human's problem, not the tool's operations (no "click Deploy to deploy"). Action only: no teaching, no explanation, no exhaustive options; link out. Logical, flowing sequence; may fork ("If you need X, do Y"). Start and end at sensible points; user joins it to their own work. Conditional imperatives.

**Reference** (`references/reference.md`): austere, neutral, authoritative description of the machinery. Structure mirrors the product's structure (module → class → method; command → subcommand → flag). Consistent standard patterns. Facts, lists, tables, limits, warnings ("You must…", "Never…"). Short usage examples allowed; no instruction, no opinion, no "why" essays. Auto-generated reference is necessary but never sufficient.

**Explanation** (`references/explanation.md`): discussion that builds understanding, readable away from the product. Titles fit "About <topic>". Covers context, history, design decisions, constraints, alternatives, trade-offs, opinions and perspectives. Bound it with a real or imagined "why" question. Keep instructions and specs out.

## Workflow (how to apply it)

Diátaxis is a guide, not a plan. Do **not** start by creating four empty sections ("Tutorials / How-to / Reference / Explanation") — the site calls that horrible. Structure emerges from the inside as pieces are improved.

Iterative loop, for existing docs:
1. **Choose** any piece: the file in front of you, a page, ideally a paragraph or sentence. Don't hunt for the worst problem.
2. **Assess** it: What user need does this serve? How well? What could be added, moved, removed or changed to serve it better? Do its language and logic fit its mode?
3. **Decide** the single next action that gives an immediate improvement.
4. **Do it**, and publish/commit it. Then repeat.

Documentation is never finished but can always be *complete*: useful and healthy at its current stage, like a growing plant.

## Procedures for common requests

### A. Classify a document or snippet
1. Run the compass on the whole piece, then on each section/paragraph.
2. Report the dominant type and list passages belonging to other types, each with its correct type.
3. Recommend: keep, move (to which type/page), cut, or replace with a link.

### B. Audit an existing doc set
1. Inventory pages; tag each with its intended type and actual type (compass).
2. Flag mismatches and blurs, especially tutorial/how-to collapse.
3. Check reference structure mirrors product structure; gaps become visible this way.
4. Check how-to titles ("How to…"), explanation titles ("About…").
5. Note missing needs (e.g. no tutorial at all, no explanation of key design choices). Do not propose empty placeholder sections.
6. Output a prioritised list of **small, individually shippable** changes, not a big-bang rewrite.

### C. Write a new piece
1. Identify the user and their situation; run the compass to pick exactly one type.
2. Read the matching `references/<type>.md` and follow its principles and language patterns.
3. Draft. Then re-run the compass sentence by sentence; move off-mode content to links.
4. Check functional quality (accuracy, completeness, consistency, precision) yourself — Diátaxis can't guarantee it, it only exposes gaps.

### D. Restructure / information architecture
Read `references/theory-map-quality.md`. Let top-level type headings appear only once enough content of that type exists to demand them. Within reference, mirror the product's architecture. (Practical extension, not stated on the current site: for large or multi-product sets, applying the four types inside each product/area usually works better than one global four-way split.)

## Quick self-checks before delivering

- Tutorial: Could a total beginner finish it with no help? Is every step's result shown? Any choices, digressions or "you will learn"? Any step that could fail silently?
- How-to: Does the title name a real user goal? Is anything here teaching or listing all options? Does it handle realistic variations?
- Reference: Any instruction, opinion or narrative? Does structure follow the product? Is formatting consistent with sibling entries?
- Explanation: Could you put "About" in front of the title? Does it answer why, give context and alternatives? Any step-by-step instructions or option tables that belong elsewhere?

## Common anti-patterns to name in reviews

- "Getting started" that is half lesson, half production setup guide (tutorial/how-to collapse).
- How-to guides named after features ("Application performance monitoring") instead of goals.
- How-to steps that only restate the UI ("To deploy, press Deploy").
- Tutorials that open with long concept sections or offer "you can also…" branches.
- Reference pages with essays on design rationale; explanation scattered in small parcels everywhere instead of having a home.
- Treating tutorials as "basic" and how-tos as "advanced". The difference is study vs work, not difficulty: an advanced tutorial and a basic how-to are both valid.
- Empty scaffolding of the four sections before content exists.
