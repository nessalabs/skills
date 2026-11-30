---
name: change-guide
description: "Write the review guide for a change you made: an Overview (what changed and why, with before/after sequence diagrams) and a Guide that tells the change as a short story in parts, each part grouping the hunks that belong together, with tests, docs and tidy-ups gathered in a last section. Use when you finish a change someone will review, when asked for a guide, overview or walkthrough of a diff, or when /change-guide is invoked."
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
  see in the code or the task.

## Overview

The first screen a reviewer reads. Keep it short.

1. **Title**: the change in a few words, in the user's terms.
2. **Summary**: two or three sentences on what is different for the person
   using it, then how it works.
3. **Points**: three to five bullets naming the main moves (a new module and
   what it owns, a rule that changed, what was removed).
4. **Before and after**: a sequence diagram of the main flow before the change
   and one after it, with the same participants where they survive. Mark new
   participants and removed ones. Leave it out when nothing about the flow
   changed (a pure refactor or a docs change) and say so in one line.
5. **Parts**: the list of Guide parts with their file counts, so the reader
   sees the shape before diving in.

## Guide

The change as a short story, in parts the reader scrolls through. Each part
shows its explanation on the left and its hunks on the right.

1. **Find the core parts.** Read the whole diff first. Write down each idea the
   change carries out. Usually two to five. More than six means the change is
   probably two changes. Say so.
2. **Order them for understanding.** Rules and data before the code that uses
   them, the code before its styling, removals after their replacement.
3. **For each part write**:
   - a title of two to four words,
   - a paragraph of two to four sentences: what this part does and why, and
     anything that needs a careful look (a changed limit, a new failure path,
     a behaviour that moves),
   - the files and hunks that belong to it, in reading order.
4. **Gather the rest in a last section, "Smaller changes".** Put tests, docs,
   renames, moved code, formatting and other follow-on changes here, grouped
   under short labels such as Tests, Docs and Refactors. Give it one sentence
   saying these follow from the parts above. A test that is the only proof of
   a core rule belongs with that rule instead.
5. **Check coverage.** Every changed file appears in at least one part or in
   Smaller changes. A file in two parts is fine when each part points at a
   different hunk.

## What to avoid

- Restating the diff line by line. The diff is right there.
- Praise or filler ("this elegantly", "a nice cleanup").
- Hiding a risky change in Smaller changes because it was small.
- Inventing a flow for the diagrams. Draw only calls you can point to in the
  code.
