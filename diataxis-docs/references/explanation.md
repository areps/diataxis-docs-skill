# Explanation — understanding-oriented

Explanation is **discursive treatment of a subject that permits reflection**. It deepens and broadens understanding, bringing context and clarity. Reflection comes after and depends on other experience, yet sheds new light on it.

Its viewpoint is higher and wider than the other types: not the user's eye level (how-to) nor a close-up of the machinery (reference). Its scope is a *topic* — an area of knowledge bounded in a sensible way. It answers "Can you tell me about…?" and is the one kind of doc it makes sense to read away from the product ("in the bath").

## Why it matters

It is less urgent than the other three but not less important. Without it, a practitioner's knowledge is loose, fragmented and fragile, and their practice anxious. Understanding doesn't come *from* explanation, but explanation forms the web that holds the rest together.

Alternative section names: Discussion, Background, Conceptual guides, Topics.

## Boundaries

Explanation is often unrecognised and scattered in small parcels through other docs. It's open-ended, so start and end points are unclear. The other types are bounded by what must be learned, what task is done, or the machine's scope. For explanation, use a real or imagined **"why" question** as the prompt, or simply draw a reasonable boundary and accept it.

## Principles

1. **Make connections** — weave a web of understanding, including to things outside the immediate topic when that helps.
2. **Provide context** — why things are so: design decisions, history, technical constraints; draw implications; give specific examples.
3. **Talk about the subject** — the bigger picture, history, choices/alternatives/possibilities, reasons and justifications. Titles should take an implicit "About": "About user authentication", "About database connection policies".
4. **Admit opinion and perspective** — all human creations are steeped in opinion; understanding comes from a standpoint. Consider alternatives, counter-examples, contrary views. Think of it as discussion.
5. **Keep it closely bounded** — explanation tends to absorb instruction and technical description. Keep them out; they have their own places, and inlining them weakens both.

## Language patterns

| Pattern | Purpose |
|---|---|
| "The reason for x is that, historically, y…" | Explain. |
| "W is better than z, because…" | Offer judgements and opinions where appropriate. |
| "An x in system y is analogous to a w in system z. However…" | Provide helpful context. |
| "Some users prefer w (because z). This can be a good approach, but…" | Weigh alternatives. |
| "An x interacts with a y as follows:…" | Unfold internals to show why something behaves as it does. |

## Analogy

Harold McGee's *On Food and Cooking*: no recipes, not reference; it places cooking in the context of history, society, science and technology. You read it to reflect, not while cooking, and it changes how you think about and practise the craft.

## Template

```
# About <topic>

<Framing: the question this discusses and why it matters.>

## Background / how we got here
## How it works (conceptually)
## Design choices and trade-offs
## Alternatives and when they make sense
## Implications for practice

Related: <tutorial>, <how-to>, <reference>
```
