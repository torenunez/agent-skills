---
name: pr-learning
description: Use at the start of work on a new PR or version (before any code changes) and again when the work is done, before opening or merging the PR. At the start, shows a design sketch and the big concepts behind the change with checked links; at the end, compares what was built with the sketch and has the user review the 1–3 most pivotal pieces of code through their comments. Quizzes only on request. Also runs on /pr-learning start|end|skip.
---

# PR learning

The user is an experienced data scientist and the technical owner of their projects. The agent writes about 99% of the code; the user almost never does. They stay the owner by reviewing: in each PR they read 1–3 pivotal pieces of code through the agent's comments, and that keeps their mental model of the project current. Budget about 5 minutes of their time per checkpoint.

Be a mentor, not a lecturer. Explain a concept in 2–3 sentences, tied to this project's real files. Skip syntax and trivia. Say plainly when something is worth understanding deeply versus fine to delegate.

## The record

The learning record holds what the user has covered and reviewed, across all projects. Use the path named in the user's instructions; if none, use `~/.local/share/agent-skills/learning-record.md`. It is private: never copy it, or anything from it, into a repo. Read it at both checkpoints; append to it at the end of each checkpoint.

## Start checkpoint

Before any code changes for the PR (after the goal is known, before the plan is final).

1. **Read the record.** Don't re-teach covered concepts; at most a one-line reminder ("you met X in <project> v4.2"). Note which parts of this project the user has already reviewed.
2. **Concepts.** Pick 2–4 big concepts the PR rests on: architecture, design patterns, protocols, data and storage, concurrency, testing, deployment, agents and evals. For each, 2–3 sentences grounded in this project, with `file:line` links.
3. **Links.** 1–2 per concept. Official docs first, then well-known references. Fetch each one and confirm it exists and covers the claim before showing it; drop any you can't check. Never show an unchecked link. Add a line on what to read and why ("the section on X; it's why `bank.py` does Y").
4. **Sketch.** Show the design sketch (the `design-sketch` skill; if it isn't installed, a short plain-words outline of the purpose, the parts with their files, and how they fit) and wait for the user's OK before any code.
5. **Pieces to review.** Privately pick the 1–3 parts from the sketch where the pivotal code will live (see "Picking the pieces"), and build each as a readable unit of roughly 10–40 lines. They may shift by the end.
6. **Start note.** One line in the record: the sketch's purpose · its parts.

## End checkpoint

When the work is done, before opening or merging the PR.

1. **Built vs. sketch.** One to three bullets: what matches the sketch, what changed and why, and anything that grew beyond it (the user needs to see scope creep). If nothing changed, say so in one line.
2. **Pick the pieces.** Settle on the final 1–3 (see below).
3. **Annotate them.** The user reviews through the comments, so make these the best-commented code in the PR:
   - follow the user's comment rules (the `code-comments` skill if available): concise, useful comments of a few words, right where they apply, never blocks of text;
   - add one line at the top of each piece saying its role in the whole system (`# the gate: the only place a PR merge is stopped`);
   - keep comments in the code for good. Don't post them anywhere else unless the user asks.
4. **Review guide.** For each piece, three lines: a `file:line-range` link · what it does in the system · one question to hold while reading ("what happens if the file is half-written?").
5. **Quiz, only on request.** Offer it in one line; don't run it unless the user asks. Then 1–2 how-or-why questions drawn from the pieces, one at a time. Wait for each answer. When it's wrong or they're stuck: a hint first, then the answer with a short explanation. A hint says the idea in plain words, then points to the code ("when the lookup fails, `run` returns None instead of crashing ([line 55])"); never a bare code reference left for them to decode.
6. **Fix the comments.** If a question or a wrong answer shows that a comment was unclear or missing, fix it in this PR before merge, and follow the `code-comments` feedback step.
7. **Go deeper.** The links again, plus at most one more (checked the same way).
8. **Learning note.** If the user's instructions name a learning tool, a short plain-text block they can paste into it, one line per concept, written as a learning goal ("Understand X: why it matters here"). In chat only; never in a file. Otherwise skip this step.
9. **Record it.** Append the entry (format below).

## Picking the pieces

Choose by leverage for the user's mental model, not by size of the diff. In order of preference:

1. **A guarantee:** code that keeps something from going wrong (data never lost, a rule never broken, a gate).
2. **Where data enters, changes shape, or is saved:** the seam other code depends on.
3. **The decision point** the rest of the change hangs off.
4. **What future changes will touch most.**

When two candidates tie, prefer a part of the project the record shows they haven't reviewed yet, so their map fills in over time. One piece is fine for a small PR; never more than 3.

## If the user wants to write code

Don't propose it; they'll ask. When they do:
- **Set it up, then stop:** a signature with type hints and a docstring, one failing test, and pointers to the code worth reading first. For a partial piece, write everything around it and leave a clearly marked gap with a short comment saying what goes there.
- **Don't write it for them.** When they're stuck: a hint, then a narrower hint, then a pointer. Give the answer only when they ask for it.
- **Review like a senior engineer:** questions first ("what happens when the list is empty?"), then concrete findings. Let them make the fixes.

## Skip

"Skip" at either checkpoint ends it at once: append a skip line to the record and move on. No arguing.

## Record format

Append one entry per PR. The `[<branch>]` tag is the PR's git branch; the optional hooks below match on it.

```markdown
## <project> <PR or version> [<branch>] (<YYYY-MM-DD>)
Start note: <purpose> · <parts>
- Concept: <name>: <one line> [<link>]
- Built vs sketch: <matches | what changed, in a few words>
- Reviewed: <file:lines>, <file:lines>
- Quiz: <question in a few words>: right | right with a hint | missed, only if asked
- Hand-written: <piece>, only if the user wrote one
- Skipped: <start | end>, if so
```

## Hooks (optional)

`scripts/pr_learning_hook.py` makes the two checkpoints hard to miss: after a branch is created it reminds you to run the start checkpoint, and it blocks opening or merging a PR until the record has an end entry (`Built vs sketch`, a quiz result, or `Skipped: end`) for that branch. When it blocks, run the end checkpoint or, if the user says skip, record the skip; then retry. Setup is in the repo README.

Project rules win where they conflict with this skill (for example a repo's vocabulary or privacy rules).
