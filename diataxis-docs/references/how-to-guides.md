# How-to guides — goal-oriented

A how-to guide gives **directions that take a competent user through a real-world problem or towards a result**. It serves *work* (applying skill): getting something done correctly and safely.

Good examples: how to calibrate the radar array; how to use fixtures in pytest; how to configure reconnection back-off policies; troubleshooting deployment problems. Not a how-to: "how to build a web application" — that is an open-ended domain of skill, not a specific goal.

A rich list of how-to guides also signals what the product can do, and good ones tend to be the most-read pages.

## Written from the user's need, not the machinery

Each guide answers a human project: what the person must do, with the tools at hand, to get the result they need. The common failure is guides defined by operations of the tool ("To shut off the water, turn the tap clockwise"; "To deploy the configuration, select options and press Deploy"). Those restate what any competent user already knows and carry no purpose. Useful guidance answers things like *which* configuration options fit *which* real-world need.

Tools are bit-players. A guide may focus on one tool when the goal aligns with it, or cut across several tools and subsystems; the user's goal sets the scope either way.

## What how-to guides are not

- **Not tutorials.** Different needs (work vs study); conflating them is at the root of many documentation problems. See theory-map-quality.md.
- **Not merely procedures.** Real problems aren't always linear; guides may fork, overlap, have several entry and exit points, and rely on the user's judgement.

## Principles

Characteristics: focused on tasks/problems; assumes the user knows what they want; action and only action; no digression, explanation or teaching. Typical temptations are explaining, or adding reference "for completeness" — link to those instead.

1. **Address real-world complexity.** Must adapt to real use cases; guidance useful only for one narrow case is rarely valuable. Leave room for the user to fit it to their situation.
2. **Omit the unnecessary.** Practical usability beats completeness. Unlike a tutorial, it need not be end-to-end; start and end at sensible points and let users join it to their work.
3. **Provide a set of instructions.** A contract: if you face this situation, these steps get you through. "Actions" include thinking and judgement, not just physical steps.
4. **Describe a logical sequence.** Order has meaning — forced dependencies first, and where order is optional, put first whatever sets up the environment or the user's thinking for the next step.
5. **Seek flow.** Ground the sequence in how the user thinks and works: avoid context/tool switching, avoid making them hold thoughts open too long or jump back. Mind pace and rhythm. At best, the guide anticipates the user like a helper passing the next tool.
6. **Pay attention to naming.**
   - Good: "How to integrate application performance monitoring"
   - Bad: "Integrating application performance monitoring" (could be about whether to)
   - Very bad: "Application performance monitoring" (could be how, whether, or what)

## Language patterns

| Pattern | Purpose |
|---|---|
| "This guide shows you how to…" | State the problem or task clearly. |
| "If you want x, do y. To achieve w, do z." | Conditional imperatives. |
| "Refer to the x reference for a full list of options." | Don't stuff every possibility into the guide. |

## Analogy

A recipe: defines what it achieves, answers "How do I make…?". It doesn't teach cooking — it assumes basic competence, and even an expert chef uses one to get it right. Someone wanting a recipe and getting a cooking lesson is annoyed; history of the dish is unwelcome mid-cooking.

## Template

```
# How to <achieve specific goal>

This guide shows you how to <goal> <in context/constraints>.

## Before you begin
<assumed state/competence; link to reference for prerequisites>

## Steps
1. <action, phrased around the goal>
2. If <condition>, <action>. Otherwise, <action>.
3. ...

## Troubleshooting / variations (optional)
- If <symptom>, <action>.

See also: <reference link> for all options; <explanation link> for background.
```
