---
name: change-guide
description: "Write the review guide for a change you made: an Overview (what changed and why, with before/after sequence diagrams) and a Guide that tells the change as a short story in parts, each part grouping the hunks that belong together, with tests, docs and tidy-ups gathered in a last section. In Nessa, send it with set_change_guide so the Changes view shows it. Use when you finish a change someone will review, when asked for a guide, overview or walkthrough of a diff, or when /change-guide is invoked."
---

# Change guide

A reviewer opening your change sees three views of it: **Overview**, **Guide**
and **Diff**. The diff is the files as they are. The Overview and the Guide
are yours to write. Write them the way you would walk a colleague through the
change at their desk: what it does, the order to read it in, and which parts
deserve a careful look.

## How to think about it

A raw diff is ordered by file path, which is almost never the order the change
makes sense in. A reviewer who reads it top to bottom spends their attention on
renamed imports and test fixtures, and reaches the one risky line tired.

- **Lead with the core.** Your job is to find the few changes that carry the
  behaviour and put them first. Everything that only follows from them goes
  last.
- **Group by idea, not by file.** One part of the story can span several files
  (a model, its caller, its style), and one file can matter to two parts. A
  part is one thing the reader should understand.
- **Say what the code does, not what it is.** "Drops past four panes replace
  the pane under the pointer" helps. "Updates `layout.rs`" does not.
- **Be exact.** Every sentence must be true of the diff. Name the function or
  value when it helps the reader find it. Do not guess at intent you cannot
  see in the code or the task: when the reason for an edit is not shown, say
  what it does ("wraps the renders in ClockProvider") and stop there.
- **The change is the whole branch, not your last edit.** It is every file
  that differs from where the branch left the main line: earlier commits,
  staged and unstaged edits, and new files git does not ignore. Explain all
  of it, including files you did not touch in this chat.

## Overview

The first screen a reviewer reads. Keep it short.

1. **Title**: the change in a few words, in the user's terms.
2. **Summary**: two or three short sentences (under 600 characters) on what
   is different for the person using it, then how it works.
3. **Points**: three to five bullets naming the main moves (a new module and
   what it owns, a rule that changed, what was removed).
4. **Before and after**: a sequence diagram of the main flow before the change
   and one after it, with the same participants where they survive. Mark new
   participants and removed ones, and draw a value coming back as a reply.
   A refactor that moves a
   decision into a new component does move a call path: draw that component
   as a `new` participant. Skip the diagrams when no call path moved (docs,
   tests, lint rules, build or config, a refactor that keeps every call where
   it was, or one call swapped for another in the same place) and say why in
   one sentence. Draw the main flow only: when one small part moves a call and
   the rest does not, skip the diagrams and explain that call in its part.

The app lists the Guide's parts under the Overview itself, so do not repeat
them.

## Guide

The change as a short story, in parts the reader scrolls through. Each part
shows its explanation on the left and its hunks on the right.

1. **Find the core parts.** Read the whole diff first. On a big change, read
   the code that carries the behaviour in full, skim generated files and work
   records, and claim nothing about a file you only skimmed. Write down each
   idea the change carries out. Usually two to five, never more than six,
   and never none: a change that is only docs, tests or config still has its
   main idea as part 1, and every part names at least one file. If you find
   more than six, the change is probably two changes: merge the closest
   ideas to fit, and say in the summary that it could be split.
2. **Order them for understanding.** Rules and data before the code that uses
   them, the code before its styling, removals after their replacement.
3. **For each part write**:
   - a short title, a few words,
   - a paragraph of two to four sentences: what this part does and why, and
     anything that needs a careful look (a changed limit, a new failure path,
     a behaviour that moves),
   - the files that belong to it, in reading order. A doc that states the
     rule this part brings in belongs here, first, not in Smaller changes.
     Point at the hunk with a line range when the file holds more than this
     part; leave the range out to mean the whole file. A range covers the
     changed lines of one hunk or a few close ones, not a whole function,
     and one file can appear several times in a part with different ranges.
     Take ranges from `git diff -U0`, which shows changed lines with no
     context around them. A hunk that only deletes lines has nothing on the
     new side: point at the line just before it (just after it at the top of
     the file), or leave `lines` out.
4. **Gather the rest in a last section, "Smaller changes".** Put tests, docs,
   renames, moved code, formatting and other follow-on changes here, grouped
   under short labels such as Tests, Docs and Refactors. Give it one sentence
   saying these follow from the parts above. Design files (a written spec, a
   model-checked state machine, notes kept while working) get labels of their
   own. A test or checked spec that is the only proof of a core rule belongs
   with that rule instead. Leave the section out when there is
   nothing to put in it.
5. **Cover every file.** Every changed file appears in a part or a group,
   binary files and submodules too (with no `lines`, since they have none),
   or falls to the catch-all `rest` below. A file can appear in several
   places when each points at different lines.

## Send it to Nessa

In a Nessa chat you have two tools: `read_changes` and `set_change_guide`.
Without them (another app, or no Nessa), write the same Overview and Guide as
Markdown in your reply and stop here.

Write the guide **after your last edit**. The guide belongs to one exact state
of the files, its `version`. Any edit after you read it makes it stale.

1. **Call `read_changes`.** `ready` has a change, and `moved` is handled
   below. Otherwise tell the person why and stop: `notRepository` (the
   folder is not in a git repository), `elsewhere` (it is on another
   machine) or `folderMissing` (it no longer exists). If the call itself is
   refused (git is missing or failed), pass its message on and write the
   guide as Markdown instead. Each answer holds up to 100 rows. While it
   has `next`, call `read_changes` again with
   `page: { version, offset: next }` and add its `files` to the ones you
   have, until you have every row: a file you have not seen could be the
   risky one. A `moved` answer means the gateway no longer keeps the listing
   you were paging (newer listings pushed it out, it sat unread for ten
   minutes, or the gateway restarted): drop the rows you gathered and
   start again without `page`.
   If that happens twice more, tell the person the change could not be read
   and stop. A `ready` answer with no files means there is no change: tell
   the person and stop.
2. **Read the change.** Keep `version`, `files` and
   `repository.baseCommit`. Paths are relative to `root`, the repository's
   top folder. `files` is the list to cover, new untracked files included.
   Read the hunks with git there, the way Nessa reads them, so no
   `.gitattributes`, textconv or external diff tool changes the lines:

   ```sh
   git --attr-source=4b825dc642cb6eb9a060e54bf8d69288fbee4904 \
     diff -U0 --no-ext-diff --no-textconv <baseCommit> -- <path>
   ```

   Every `git diff` in this skill means that command. Read the file itself
   for an added row, and for a row git shows as all deleted while the file
   is still on disk (it was dropped from the index but kept). For a row
   with `oldPath`, add `-M` and end with `-- <oldPath> <path>`, so git
   pairs the move instead of showing the file as all new. When
   `baseCommit` is null the change is compared with nothing: every file is
   new, so read each one whole.
3. **Build the guide** in the shape below, using the paths exactly as
   `files` names them (a renamed file goes by its new `path`).
4. **Call `set_change_guide { version, guide }`.** A `{ version }` answer
   means the Changes view now shows your guide.

```json
{
  "overview": {
    "title": "Drops replace the pane under the pointer",
    "summary": "Dropping a fifth pane used to fail. Now it replaces the pane under the pointer, and the old one moves to the tab strip.",
    "points": ["…", "…", "…"],
    "flow": {
      "before": {
        "actors": [{ "id": "U", "label": "Person" }, { "id": "L", "label": "layout.rs" }],
        "steps": [{ "from": "U", "to": "L", "label": "drop(pane)" },
                  { "from": "L", "to": "U", "label": "refused: four panes", "reply": true }]
      },
      "after": {
        "actors": [{ "id": "U", "label": "Person" }, { "id": "L", "label": "layout.rs" },
                   { "id": "T", "label": "TabStrip", "mark": "new" }],
        "steps": [{ "from": "U", "to": "L", "label": "drop(pane)" },
                  { "from": "L", "to": "T", "label": "park(replaced)" }]
      }
    }
  },
  "parts": [
    {
      "title": "Replace instead of refuse",
      "body": "…",
      "files": [{ "path": "src/layout.rs", "lines": { "start": 40, "end": 72 } },
                { "path": "src/tab_strip.rs" }]
    }
  ],
  "smaller": {
    "summary": "These follow from the parts above.",
    "groups": [{ "label": "Tests", "files": [{ "path": "src/layout_test.rs" }] }]
  }
}
```

- `flow` holds `before` and `after` together, or only `unchanged` (one
  sentence on why there is no flow to compare). Never both.
- A diagram has 1 to 8 actors and 1 to 14 steps. An actor `id` is a letter
  then letters, digits or `_`, and every step names declared ids. `mark` is
  `new` or `removed`; leave it out for a participant in both.
- `lines` counts from 1 and includes both ends, on the new side of the file,
  or the old side for a deleted file. A file whose side is over 512 KiB
  (524,288 bytes) takes no `lines`: the app cannot show it.
- Leave `smaller` out when there are no smaller changes. Do not send it empty
  or `null`.
- Count before you send. Longest texts, in characters: overview title 80,
  summary 600, each point 200, part title 120, part body 4,000, smaller
  summary 600, group label 80, actor label 64, step label 120, actor id 32.
  `unchanged` 600 bytes. Actor labels, step labels and `unchanged` count
  bytes, not characters, so a character like `→` uses three of them. At
  most 16 groups.
- **Keep the guide under about 56 KiB of JSON.** The app reads it back in one
  answer of at most 61,440 bytes, which also carries the repository folder
  and the version. Every named file costs its path plus about 15 bytes, and
  a range about 30 more.
- **`smaller.rest: { "label": "Other files" }`** covers every listed file
  that no part or group names; the app lists them by path after the groups.
  Name the files a reviewer should look at in parts and groups, then let
  `rest` take the ones nobody needs to read one by one: lockfiles,
  generated code, snapshots, bulk renames. On a change with hundreds of
  files it is what keeps the guide small enough. Never let `rest` take a
  risky file. Its `label` is at most 80 characters. `rest` lives inside
  `smaller` next to its `summary`; with `rest`, `groups` may be empty
  (`"groups": []`), without it `groups` needs at least one.
- Plain text only: the app shows no Markdown, so write names like
  `drop_pane` bare.

## When it is refused

A `guide_*` or `invalid_request` refusal names what is wrong in the guide:
fix that and send again. Any other refusal (git missing or failed, the
folder gone) is not about the guide: pass its message on and write the
guide as Markdown instead.

- **`guide_stale`**: the files or the base changed since your read. Read
  every page of `read_changes` again, then read every file again the way
  step 2 did: `git diff` against the new answer's
  `repository.baseCommit`, and the file itself for each one you read whole
  (git diff shows nothing for a new, untracked file). A file whose hunks or
  text differ from what you read, or that came or went, has new content:
  fix every sentence, diagram and line range that touches it. Then send
  with the new `version`. Read and resend once. If that send is stale too,
  something is still editing the files: tell the person and stop.
- **`guide_incomplete`**: some files are in no part or group. The message
  names up to 20. Put each where it belongs (most go in Smaller changes, or
  add `rest`) and send again; repeat until none are missing. A
  `guide_stale` on the way follows the rule above.
- **`guide_unknown_path`**: a path is not in the listing. Use the path exactly
  as `files` names it.
- **`guide_bad_range`**: a line range is outside its file: past the end
  (for a deleted file, the end of the file as it was), `end` before
  `start`, or in a file over 512 KiB. Fix it, or drop `lines` to mean the
  whole file.
- **`guide_parts_out_of_range`**: keep between one and six parts: merge
  parts down to six, or lift the main idea out of Smaller changes into
  part 1.
- **`guide_bad_sequence`**: a step names an actor the diagram does not list.
- **`invalid_request`**: a field breaks the shape: a text over its limit, a
  list with too few or too many items, or a `flow` that is not exactly
  `before` with `after`, or `unchanged` alone.
  Fix the field the message names.
- **`guide_too_large`**: the guide would not fit in one 61,440-byte answer.
  Remove the files nobody needs to read one by one from the groups, drop any
  group left with no files, and add `rest` if it is not there. Then drop
  ranges in Smaller changes and shorten the bodies.

When the listing says `truncated: true`, the change is bigger than Nessa
lists. Cover the listed files and say in the summary that the change is too
big to show whole.

## What to avoid

- Restating the diff line by line. The diff is right there.
- Praise or filler ("this elegantly", "a nice cleanup").
- Hiding a risky change in Smaller changes because it was small.
- Inventing a flow for the diagrams. Draw only calls you can point to in the
  code.
