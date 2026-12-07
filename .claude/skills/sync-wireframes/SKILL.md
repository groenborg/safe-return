---
name: sync-wireframes
description: Use when PRODUCT.md, its context cards or GLOSSARY.md have changed and the v1 wireframes (the Design canvas and its snapshot in docs/design/wireframes/) must be checked and brought back in line.
---

# Sync the wireframes with the product docs

The product docs moved; the wireframes must follow. Your job is to find every place a screen no longer matches PRODUCT.md, its context cards or the glossary, agree the changes with the user, update the canvas in one pass and save a fresh snapshot in the repo.

Sources (paths relative to the repository root):
- `docs/product/PRODUCT.md`: the index: scope (Now / Later), context maps, card table, lifecycles, item status, rules that hold everywhere (live R-numbers), who hears about what, open questions, decisions.
- `docs/product/contexts/Cnn-*.md`: one card per use case. Steps and variations (1a, 2a …) are what screens must show; "Started by" says where a flow starts.
- `docs/product/GLOSSARY.md`: the words screens must use; _Avoid_ words must not appear in UI copy.
- The canvas, the source of truth for the wireframes: Design artifact `b54fd0de-2637-40fa-89db-49da6f5225db` (https://claude.ai/artifact/PPa7AJqp52yPV18Gkdxtjt). Its content is `project/canvas.json` plus one `project/<name>.dc.html` per artboard.
- `docs/design/wireframes/`: the committed snapshot of the canvas plus `README.md` (snapshot date, file table).

For changing the product docs themselves, use `apply-spec-change`; this skill only reads them.

## 0. Orient

1. In the connected folder, work with device_bash (read, grep, git) rather than staging files.
2. Find what changed in the docs since the last snapshot: `git log --oneline -- docs/design/wireframes | head -1` gives the snapshot commit; then `git diff <that commit> -- docs/product` (plus `git status` for uncommitted edits). Read PRODUCT.md and every card the diff touches in full; skim the rest only for ids and wording.
3. Read the canvas: `get_artifact` for its version, `list_files`, then `read_file` with `paths` for `project/canvas.json` and every artboard. Compare each file with the repo snapshot (sha256 or diff). A difference is a hand edit on the canvas (keep it) or in the repo (ask which wins). Never assume the canvas still matches what you last wrote.

## 1. Build the change list

Check every artboard against the docs, not just the ones the diff names. Look for:

- **Flows**: every card a user starts has a screen or dialog where it starts ("Started by"), each numbered step is visible, and each variation has a screen, variant note or dialog. A card with no screen is a gap.
- **Contradictions**: a screen doing something a card forbids or doesn't allow (an action in the wrong place, a status shown in a state where it can't occur, a role change outside where C05 says).
- **States and labels**: item status, loan, request and reservation states shown exactly as PRODUCT.md and the cards name them, including borrower-facing labels the cards quote ("Waiting for approval", "Awaiting admin check").
- **Notifications**: every row of "Who hears about what" has its in-app place.
- **Scope**: nothing from the Later column on a v1 screen unless marked as later.
- **Tags**: each screen's `.tag` chips name the cards (`C11`) and live rules (`R5`) it covers. Retired ids (see PRODUCT.md "Rules that hold everywhere") must go.
- **Markers**: `NEW` (`.new`) = shown but not in the docs; `OPEN` = one of PRODUCT.md's open questions, with its number. Remove markers the docs now settle; add OPEN for new open questions where they surface; renumber OPEN references if the list changed.
- **Glossary**: UI copy and notes use glossary terms, no _Avoid_ words.
- **Sample data**: names, items, dates and statuses stay consistent across artboards (same person has the same loans everywhere; an item awaiting check is never also overdue).

Leave the sign-in artboard (`M-Auth`) and the Signed-out sitemap column alone unless the auth cards (C01–C03) changed or the user asks.

Send the user the list grouped by artboard, one line per change with the card id, split into: contradictions, missing flows or variations, wording and tags, markers. Ask with AskUserQuestion only where the docs leave a real design choice (where a control lives, whether a variant gets its own screen); recommendation first, marked "(Recommended)". Don't invent behaviour; mark it NEW or flag it.

## 2. Edit the canvas

1. Copy the artboards you'll change into one working folder (`<root>/project/...`), from the canvas read in step 0.
2. Edit with one python script of exact-match replacements that stops if any old text is missing or not unique:

```python
def rep(path, pairs):
    s = open(path).read()
    for old, new in pairs:
        assert s.count(old) == 1, (path, old[:80])
        s = s.replace(old, new)
    open(path, "w").write(s)
```

   Rewrite a whole artboard only for a structural change, keeping its existing conventions.
3. Artboard conventions to keep:
   - Grayscale, Inter, low fidelity. Status never by colour alone: badges carry words and patterns (`.badge` plain = available/on loan, `.off` dashed, `.res` hatched = reserved, `.wait` dotted = waiting states, `.od` solid dark with "!" = overdue).
   - Mobile boards: a row of 360×740 phones, 40 px apart, each with a caption block (`h2` "n · Title", tags, one-line `.mut` caption); bottom tabs Browse · My loans · Me.
   - Desktop boards: 1440 wide PAGE artboards (`expand: "fill"`) with the shared sidebar (To do: Requests, Returns; Manage: Equipment, Calendar, New loan, Users, Settings; Borrow: Browse, My loans). If you change the sidebar, change it on every desktop artboard.
   - Accessible markup: real buttons, links, inputs with labels, `role="dialog"`/`alert`/`status` where meant.
   - Each artboard keeps the `support.js` head line, the `x-dc` body and the `data-dc-script` block, with `$preview` equal to its `w`×`h` in canvas.json.
4. New artboard: add its file, a `boards` entry and its place in `order` in `project/canvas.json`; keep 80 px between frames in a row and 120 px between rows, and make sure no frame overlaps another. Taller artboards push the rows below down. Keep the notes (title rows, stickies); update the blue "Open in PRODUCT.md" sticky when the open questions change.
5. Check before publishing: every artboard's tags balance (an HTMLParser stack check), and grep for retired ids and _Avoid_ words. Don't screenshot or re-read the canvas unless the user asks.
6. Publish once with `publish_files`, `mode: "patch"`, `base_version` = the version read in step 0, only the files you changed (plus `canvas.json` if the layout or notes changed). On a conflict, re-read the files it names and redo the edits on them.

## 3. Save the snapshot

1. Write every canvas file (all artboards and `canvas.json`, not just the changed ones) into `docs/design/wireframes/`, replacing the old snapshot.
2. Update `docs/design/wireframes/README.md`: snapshot date, the file table (one row per artboard, what it shows), and the tag/marker legend if it changed.
3. Don't commit unless asked.

## 4. Report

One or two lines per artboard changed, with card ids; then hand edits you kept or overrode, things you marked NEW, and gaps still open. Link artboards as `<canvas url>#artboard-<name without .dc.html>`. Keep it short.

## Committing

Only when asked. Branch first if on the default branch. In a connected folder git needs delete permission for its lock files: request it for the project folder before committing.
