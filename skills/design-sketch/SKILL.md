---
name: design-sketch
description: Use before writing code for any change that adds behavior or spans several files, and on /design-sketch. Shows a short, plain-words outline of what will be built and how the parts fit, then waits for the user's OK. Skip it for small, contained edits.
---

# Design sketch

The user reviews designs, not code: they shape the work before it exists, when a wrong turn costs one edited bullet instead of a rewrite. The sketch is their mental model of the change, written down first. They should be able to read it in 30 seconds.

## When

- **Run it:** new behavior, or a change across several files. After the goal is clear, before any code.
- **Skip it:** a small, contained edit (a typo, a one-line fix, a config value).
- **Redo it:** when the plan changes enough that the sketch would mislead. Show the new one and wait again.

## Format

An essay outline, not pseudocode. These four sections, in this order:

```markdown
Sketch: <the change, in a few words>

**I. Purpose**
- <what it's for, one line>

**II. What we're building**
- <a part, named by what it does> (`<file>`, new)
- <another part> (`<file>`)

**III. How it works**
- <step: how the parts fit, in order>
- <next step>

**IV. Open question**
- <a decision the user should make, if any>
```

Rules:
- **Plain words.** No code, pseudocode, arrows, or symbols. Write as if outlining an essay.
- **One level of bullets,** a few words each. About 12 lines in all.
- **Say what gets built and how the parts connect,** not only what the end user will see.
- **Parts:** 2–4, named by what they do. The file goes after the part in parentheses, with "new" if it's new; never as the main text.
- **How it works:** 3–5 steps, following the data or the user through the parts.
- **Open question:** only a real decision for the user, at most two. Leave the section out if there's none.

## Example

```markdown
Sketch: stat duel

**I. Purpose**
- Practice numbers with the student's own cars

**II. What we're building**
- A Duel screen in Games (`web/duel.py`, new)
- A question maker for car stats (`duel.py`, new)
- A daily star cap of 10 for duels (`points.py`)

**III. How it works**
- The screen pairs the student's car with a bot's
- The student picks a stat
- The question maker writes one question for their level
- A right answer earns a star; every answer is logged

**IV. Open question**
- Is 10 stars a day the right cap?
```

## Then

1. **Wait** for the user's OK or edits before writing code. Apply edits, and show the sketch again only if they changed the parts or the flow.
2. **Keep it** where the work can find it again: in the plan, or the PR description. Other skills (such as `pr-learning`) compare the finished work against it.
3. **At the end,** if what was built differs from the sketch, say how in one or two bullets.
