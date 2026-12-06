---
name: apply-spec-change
description: Use when the user changes or adds a product decision (scope, behaviour, data, roles) and it must be carried through PRODUCT.md, data-model.dbml and GLOSSARY.md consistently.
---

# Apply a spec change

The user makes a product decision ("move return check to Extra", "the operator only gets a CLI", "we need to revoke invitations"). Your job is to find everything it touches, settle the knock-on questions with the user, and update every project document in one consistent pass.

The documents (paths relative to the repository root):
- `docs/product/PRODUCT.md`: the living product outline: scope (Now / Later), actors, journey diagrams, state diagrams, item status, business rules (R-numbers), decision tables, worked examples, domain model, open questions and a dated decision log. Keep it short: rules and flows, not screens, acceptance criteria or tests.
- `docs/product/SPEC.md`: frozen on 6 Dec 2026 for reference (E-xx, X-xx ids, earlier decisions). Do not edit it; DBML notes may still cite its ids.
- `docs/architecture/data-model.dbml`: the schema (tables, columns, enums, FKs, indexes, TableGroups). The spec only keeps rules, not tables.
- `docs/product/GLOSSARY.md`: agreed vocabulary; words under _Avoid_ must not appear in the spec.

For the first-time review of a spec or for building the glossary, use `refine-spec-and-glossary` instead.

## 1. Find the blast radius

1. Read the relevant sections of all three files. In a connected folder, read and edit with device_bash, not by staging.
2. grep all three files for every id, field, role, screen and word the change touches (e.g. `operator|E-38|X-44|TOTP`). Every hit is a line that may need to change.
3. List the knock-on effects: requirements that now contradict, acceptance criteria, roles table rows, screens, tests, Decisions rows, schema columns and FKs, glossary definitions and Extra markers.

## 2. Settle the open questions

- When the change leaves a real choice (e.g. no operator page -> how does restore work? no operator records -> what does `invited_by` point to?), ask with AskUserQuestion: up to 4 per call, concrete options, your recommendation first marked "(Recommended)".
- Fix obvious follow-ons yourself and say so (a filter losing a status that moved to Extra, an Overview list gaining an item).
- Do not invent behaviour the user didn't ask for; flag it as an open gap instead.

## 3. Apply in one pass

Use one python script per file set with exact-match replacements that stop if any old text is missing or not unique:

```python
def apply(path, reps):
    s = open(path).read()
    for old, new in reps:
        assert s.count(old) == 1, (path, old[:70])
        s = s.replace(old, new)
    open(path, 'w').write(s)
```

For whole blocks (a table, a section), replace between a unique start and end marker. Never retype a file from tool output. Back up first (`cp docs/product/SPEC.md ~/work/SPEC.bak`).

Conventions to keep in PRODUCT.md:
- **Rules are R-numbered and stable.** Retire a rule (strike it and say why) rather than renumber. Change the diagrams (Mermaid) with the rule: a new state or transition goes in the state diagram, a new step in the journey.
- **Scope** moves between the Now and Later columns; nothing else tracks releases.
- **Decisions**: add one dated line per decision to the Decisions list; resolved open questions leave the Open questions list.

Conventions that applied to the frozen SPEC.md (kept for reading it):
- **Ids are stable.** Never renumber. A moved requirement gets a new id in its new place with "(was E-29)"; a replaced one keeps its id with a new title (E-38 Operator sign-in -> E-38 Platform operator CLI). Removed Extras are deleted, not renumbered.
- **Moving to Extra** creates or extends an epic `### Xn · Name` with an intro saying when and from which ids it moved; v1 requirements lose the Extra behaviour and point to the epic ("see X10").
- **Decisions table** (`| Question | Decision | Spec |`): edit rows the change overrides, add one row per new decision, note "(changed <date>)" when reversing an earlier one.
- **Work breakdown and tests** follow the requirements: drop tests for removed behaviour, add tests for new acceptance criteria.
- **DBML**: plural snake_case tables, `timestamptz`, release markers in notes (`X (X10)`), partial unique indexes written as SQL in table notes, conditional rules ("exactly one of") in notes, FKs via `ref:`. Update TableGroups and the Project note when tables come or go.
- **Glossary**: keep definitions true to the change; mark Extra-only terms or parts "(Extra: not in v1.)"; use the glossary's terms in new spec text (e.g. invitation not invite, current loan not open loan, platform operator not operator).

## 4. Check

1. grep again for every old term and id; each remaining hit must be intentional (explain it).
2. grep the spec for the glossary's _Avoid_ words introduced by your edits.
3. If allowed, validate the DBML (`npx @dbml/cli dbml2sql docs/architecture/data-model.dbml --postgres`); if you can't run it, say so and suggest the user does.

## 5. Report

Group by file (SPEC.md, data-model.dbml, GLOSSARY.md), one line per change, with ids. Then list anything you changed that the user didn't ask for, and any gaps still open. Keep it short.

## Committing

Only when asked. Branch first if on the default branch. In a connected folder git needs delete permission for its lock files: request it for the project folder before committing.
