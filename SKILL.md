---
name: clean-code
description: Apply Clean Code principles (naming, functions, comments, formatting, objects/data structures, error handling) when writing or editing code. Use this whenever generating new code, reviewing code, or refactoring — for any language. Also use when the user asks to "clean up," "refactor," or "review" code, or asks why code is hard to read/maintain.
---

# Clean Code

Checklist for writing and reviewing code. Apply while writing new code and when refactoring or reviewing existing code.

## Rules

### Naming — [references/naming.md](references/naming.md)

| Rule | Check |
| --- | --- |
| Intention-revealing | Name answers why it exists, what it does, how it's used — no comment needed. |
| No disinformation | Type/shape in the name matches reality (no `list` for a map); no look-alike chars. |
| Meaningful distinctions | Two names differ only if they do different things — no `Info`/`Data`/`Manager` noise. |
| Pronounceable | You can say the name out loud in a sentence. |
| Searchable | No bare single letters or magic numbers; grep finds the concept. |
| No encodings | No type/scope prefixes (Hungarian, `m_`, `str`). |
| No mental mapping | Reader never has to translate an abbreviation back to a concept. |

### Functions — [references/functions.md](references/functions.md)

| Rule | Check |
| --- | --- |
| Short | Small; control-block bodies are one line (usually a call). |
| Do one thing | Can't extract another meaningfully-named function from it. |
| One abstraction level | No mixing high-level intent with low-level detail in one body. |
| Isolate switches | `switch` appears once, behind a factory/polymorphism. |
| Few arguments | Aim for 0–2; 3 needs justification; group related args into an object. |
| No flag args | A boolean parameter means split into two functions. |
| No output args | Results return; arguments are inputs, not mutated out-params. |
| No hidden side effects | Name reveals every state change the function makes. |
| Command-query separation | A function either changes state or returns an answer, not both. |
| Prefer exceptions | Throw on error; don't return error codes. |
| DRY | Each piece of knowledge has one authoritative home. |

### Comments — [references/comments.md](references/comments.md)

| Rule | Check |
| --- | --- |
| Explain why, not what | Comment adds intent/context the code can't; never restates code. |
| Warnings & TODOs | TODO names an actionable trigger; warning flags a real hazard. |
| No dead code / journals | No commented-out code or changelogs — Git holds history. |
| No noise/clutter | No banners, HTML, redundant, or misleading comments. |
| Refactor instead | If a comment explains complexity, extract a variable/function instead. |

### Formatting — [references/formatting.md](references/formatting.md)

| Rule | Check |
| --- | --- |
| Newspaper order | Entry/high-level function on top; callees below callers. |
| Vertical spacing | Blank lines separate concepts; related lines stay dense. |
| Declare near use | Local vars declared where used; class fields collected at top. |
| Automate style | Bracket/quote/indent choices enforced by a linter, not by hand. |

### Objects & Data Structures — [references/objects-and-data-structures.md](references/objects-and-data-structures.md)

| Rule | Check |
| --- | --- |
| Real abstraction | Interface hides how data is stored, not just wraps fields in getters/setters. |
| Object vs. structure | Objects to add types easily; data structures to add operations easily — pick per axis of change. |
| Law of Demeter | No `a.getB().getC().getD()` train wrecks; tell, don't traverse. |
| No hybrids | A type is a data structure or an object with behavior, not both. |

### Error Handling — [references/error-handling.md](references/error-handling.md)

| Rule | Check |
| --- | --- |
| Exceptions over codes | Throw; keep the happy path linear. |
| Try-catch first | Write the try/catch/finally boundary before the body. |
| Wrap third-party APIs | Translate library exceptions into your own domain type at a boundary. |
| Special Case object | Return a default-behavior object instead of throwing for expected branches. |
| Don't return null | Return empty collections / sensible defaults; no null-check pyramids. |

## Precedence

These rules occasionally trade off. When they do:

1. **Reader comprehension wins over mechanical rule-following.** A slightly longer function with a clear name beats three over-extracted one-liners that force the reader to jump around.
2. **Explicit beats clever.** Prefer the version a new teammate could understand without asking.
3. **Don't over-apply "Do One Thing."** If extracting a function only restates its own implementation in different words, it wasn't a separate responsibility — leave it inline.
4. **Match existing project conventions** over any single rule here, for formatting/style specifically (quotes, spacing, brackets) — consistency with the surrounding file beats this document's preference.
5. When genuinely unsure, favor whichever choice most reduces how much state the reader has to hold in their head.
