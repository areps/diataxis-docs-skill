# Reference — information-oriented

Reference is **technical description of the machinery and how to operate it**: propositional knowledge the user consults while working. Its content is led by the product, not by user tasks. For software: APIs, classes, functions, commands, config keys, error codes, limits.

Users need it for truth and certainty — firm ground to stand on while working.

## Reference as description

- **Austere.** One consults reference; one hardly reads it.
- **Authoritative.** No doubt or ambiguity.
- **Like a map.** Tells you about the territory so you needn't inspect it yourself.
- It may describe how something works or the correct way to use it, but must not try to walk through tasks.
- Auto-generated reference (e.g. API docs from code) is a strong way to stay accurate, but it is never all the documentation a product needs.

## Principles

1. **Describe and only describe.** Neutral description is the imperative: austere and uncompromising; neutral, objective, factual; structured like the machinery. Neutral description is unnatural to write — the urge is to explain, instruct, discuss or opine. Resist; link to how-to guides, explanation and tutorials instead.
2. **Adopt standard patterns.** Consistency is what makes reference usable. Put things where users expect them in formats they recognise. Not the place for stylistic variety.
3. **Respect the structure of the machinery.** Documentation structure mirrors product structure (if a method belongs to a class in a module, the docs show the same nesting), so users can move through both together. Don't force an unnatural shape; let the code's logical arrangement guide it. Doing this also exposes gaps.
4. **Provide examples.** Short usage examples illustrate succinctly without sliding into explanation or instruction. Watch that examples don't grow into "why" or "what if" discussions.

## Language patterns

| Pattern | Purpose |
|---|---|
| "X's default logging configuration inherits Y's defaults. It is available as `a.b.C` and defined in `a/b/c.py`." | State facts about the machinery and its behaviour. |
| "Subcommands are: a, b, c, d." | List commands, options, flags, features, limitations, error messages. |
| "You must use a. Do not apply b unless c. Never d." | Warnings where appropriate. |

## Telling reference from explanation (rules of thumb)

- Boring and unmemorable → probably reference.
- Lists (classes, methods, attributes) and tables → reference.
- Something you'd read in the bath, or the answer to "tell me more about…" over a drink → explanation.
- Decisive test: would someone turn to it *while doing the task* (reference) or *after stepping away to think* (explanation)?

## Analogy

Information on a food packet: ingredients, net weight, "may contain traces of wheat", storage. Presented in standard ways (often by law) so it is quick to find and reliable. Recipes or marketing mixed in would be confusing, even dangerous. Treat all reference with that seriousness.

## Template (per item)

```
## <name>

<one-sentence factual description>

**Syntax / signature:** `...`

| Parameter | Type | Default | Description |
|---|---|---|---|

**Returns / Output:** ...
**Errors:** <code> — <meaning>
**Limits / Warnings:** You must… / Never…

**Example:**
    <minimal usage>

See also: <how-to>, <explanation>
```
