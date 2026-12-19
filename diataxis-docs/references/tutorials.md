# Tutorials — learning-oriented

A tutorial is a **lesson**: a practical activity in which a learner, guided by a tutor, does something meaningful towards an achievable goal. It serves *study* (acquiring skill), not getting work done. What the learner does is not necessarily what they learn: through doing, they pick up names of things, tools, workflows, concepts, commands, how parts relate.

## The teacher's contract

Nearly all responsibility sits with the author. The author decides what is learned, what the learner does to learn it, and owns the learner's success. The learner only has to pay attention and follow directions. The learner has no duty to understand or remember.

The exercise must be:
- **Meaningful** — the learner gets a sense of achievement.
- **Successful** — they can actually complete it.
- **Logical** — the path makes sense.
- **Usefully complete** — they meet every action, concept and tool they need to become familiar with.

## Why tutorials are hard

- In documentation the teacher is absent: no one watches, corrects or rescues. "Required to be present, condemned to be absent."
- They take a lot of effort, and when the product changes, changes cascade through the whole end-to-end story (unlike other docs, which can be edited piecemeal).
- The author must separate *what is learned* from *what is done* and design a journey that delivers the former through the latter.
- They are often missing entirely or conflated with how-to guides.

## Principles

**Don't try to teach.** Provide an experience in which learning can happen, and trust it will. Teaching by telling and explaining breaks the experience. Temptations to resist: abstraction/generalisation, explanation, choices, information.

1. **Show where they'll be going.** Open with the destination: "In this tutorial we will create and deploy a scalable web application. Along the way we will use containerisation tools." Avoid "In this tutorial you will learn…" (presumptuous).
2. **Deliver visible results early and often.** Every step yields a comprehensible, meaningful result, however small, so cause and effect connect quickly.
3. **Maintain a narrative of the expected.** Reassure constantly: "You will notice…", "After a few moments the server responds with…". Show actual (or exact) expected output. Pre-flag likely failure signs ("If the output doesn't show X, you probably forgot Y") and surprising behaviour ("This prints several hundred lines of logs").
4. **Point out what to notice.** Learners are too focused to observe their environment; prompt them (e.g. how the shell prompt changed). Observation is a skill to train.
5. **Target the feeling of doing.** Tie purpose and action so the learner experiences the joined-up rhythm of competent practice.
6. **Encourage and permit repetition.** Make steps repeatable where possible; learners repeat things just to see them work again. Repetition is sometimes the only teacher.
7. **Ruthlessly minimise explanation.** One basic clause is enough ("We use HTTPS because it's more secure") plus a link to the explanation. When explanation is wanted is the learner's call, not the author's.
8. **Focus on the concrete.** This problem, this action, this result. General patterns emerge from concrete examples; learning moves from particular to general.
9. **Ignore options and alternatives.** No "you could also…". Stay on the single path to the conclusion; shorter, crisper, less cognitive load.
10. **Aspire to perfect reliability.** Every promised result must appear for every user, every time. A failed step destroys confidence in the tutorial, the tutor and the learner. Find the flaws by watching real users do it; you won't find them alone.

## Language patterns

| Pattern | Purpose |
|---|---|
| "We…" | First-person plural: we're in this together. |
| "In this tutorial, we will…" | State what will be accomplished. |
| "First, do x. Now do y. Now that you have done y, do z." | No ambiguity or doubt. |
| "We must always do x before y because… (see <explanation link>)" | Minimal reason in plain words, link for more. |
| "The output should look something like…" | Clear expectations. |
| "Notice that… Remember that… Let's check…" | Orientation clues. |
| "You have built a secure, three-tier…" | Describe and mildly admire the accomplishment. |

## Analogy

Teaching a child to cook: what dish gets made, or how well, hardly matters. Success is that the child picks up the real skills (washing hands, holding a knife, why oil must be hot, names of utensils, timing) and enjoys it enough to come back. Even an unfinished lesson has value if something was achieved and enjoyed.

## Template

```
# <Build/Create something concrete> (tutorial title names the thing built)

In this tutorial, we will <concrete outcome>. Along the way we will use <tools/concepts encountered>.

## Before we start
<exact prerequisites and a known starting state; nothing optional>

## Step 1: <action>
<instruction>
<expected output block>
Notice that <observation>.

## Step 2: ...
(repeat; each step ends in a visible result; flag likely failure signs)

## What we've built
<describe accomplishment>. Next: <link to related how-to guides / explanation>.
```
