---
name: refine-spec-and-glossary
description: Review a product spec for gaps, build a shared GLOSSARY.md one term at a time with the user, then align the spec to the agreed vocabulary.
---

# Refine spec and glossary

A three-stage interview over a project's requirements/spec document, inspired by Matt Pocock's grill-with-docs. The user makes every product decision; you find the problems, propose answers and keep the documents in step.

Run the stages in order, but the user may ask for just one.

## 0. Orient

- Read `docs/product/SPEC.md` and `docs/product/GLOSSARY.md` in full. These paths are relative to the repository root.
- Check `git status` so you know what is already uncommitted.
- Give a short overview of the in-scope product (roles, data model, features, rules) if the user hasn't seen one this session.

## 1. Find and close gaps

1. Read the spec looking for contradictions and holes: a status defined two ways, a rule that a constraint doesn't enforce, a filter missing a state, an action with no answer for an edge case (e.g. archiving an item mid-process, deactivating the owner), a field listed in two release scopes.
2. List them numbered, each in one or two sentences, with the requirement ids involved.
3. Ask about them with AskUserQuestion (up to 4 per call). Each option is a concrete answer; put your recommendation first and mark it "(Recommended)". Fix obvious follow-ons yourself (e.g. adding a filter option once a status exists) and say so.
4. Apply the decisions to the spec in one pass: update data model fields, derived rules, requirements and acceptance criteria, business rules, test list, and add one row per decision to the Decisions table.

## 2. Build the glossary, one term at a time

Format (`docs/product/GLOSSARY.md`, created when the first term is agreed):

```
# Glossary

The project's agreed vocabulary. Each entry says what a thing *is*; words under _Avoid_ are rejected synonyms. No implementation details or spec here: see <spec file>.

## Term
One or two sentences saying what it is.
_Avoid_: synonym, synonym
```

Steps:

1. Extract candidate terms from the spec. Count competing words with grep (e.g. item 105x vs equipment 41x) so each question is grounded.
2. Send the user the full list grouped by area (people, core objects, lifecycle, records, Extras), flagging competing words, before asking anything.
3. Ask **one term per AskUserQuestion call**, in dependency order (tenancy -> roles -> objects -> lifecycle -> states -> records -> Extras). Each question states: the term number (n/total), the usages found, a proposed definition and an _Avoid_ list. Options: accept, plus one or two real alternatives.
4. Write each agreed term to `docs/product/GLOSSARY.md` immediately, never in a batch at the end. If a later answer changes wording in earlier entries (e.g. confirm -> approve), update those entries too.
5. Rules learned from users:
   - Data model fields (asset tag, category, storage location) are not glossary terms. Skip them.
   - Concepts the product hasn't defined yet (e.g. role-based permissions) are dropped, not invented.
   - When one word means two things ("User" as anyone vs. as the basic role), split it and propose names for both halves.
   - Warn about clashes before they happen: a proposed name already used elsewhere in the spec (e.g. "approval queue" for returns vs. reservation approval later; "checklist" for accessories vs. question flows).
   - Mark Extra-only terms with "(Extra: not in v1.)".
   - Behaviour decisions that surface while defining a term (e.g. deactivation is reversible) are noted and carried to stage 3.
6. At the end, list every rename and behaviour change the spec now needs, and ask whether to apply them.

## 3. Align the spec to the glossary

1. grep the spec for every rejected word and old term to see each line before editing.
2. Apply all changes with one script of exact-match replacements that stops if any expected text is missing or ambiguous. Avoid blind global regex; where a broad replace is needed, protect the lines that must not change first.
3. Cover: entity/table and field names, enum values, role names, headings, screen names (show `Old name -> New name` in wireframe tables), requirement titles, decisions, the work breakdown and tests, plus any behaviour changes from stage 2. Add a Decisions row saying the spec follows GLOSSARY.md.
4. grep again for rejected words; explain any that remain legitimately (e.g. account deletion, "soft delete", UI confirm dialogs).
5. Report the changes grouped by area, and name anything you changed that the user didn't explicitly ask for.

## Committing

Only when the user asks. If on the default branch, create a branch first (e.g. `docs/glossary-and-spec-terms`). In a connected folder where deletion is off, git can't remove its lock files: request delete permission for the project folder before committing. Use the repo's existing author if git has no user configured. Don't push unless asked.
