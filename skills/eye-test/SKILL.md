---
name: eye-test
description: Use when a choice comes down to the user's taste (a format, a template, a screen, wording, a name) and describing it in words would take longer than showing it, and on /eye-test. Like an eye exam, it shows 3 complete options at a time, then 3 close variations on the pick, round by round, until the user accepts one, then writes the winner where it's used.
---

# Eye test

People spot what they want faster than they can describe it. So instead of asking, show: three complete options, a quick pick, then three variations near the pick, like an optometrist asking "better one, or two?" Each round narrows in. Most settle in 2–4 rounds.

## Each round

1. **Three options, each complete.** Every option is a finished, real-looking version of the same thing, never a fragment or a stub next to a full one. If one looks lopsided, the user can't compare them.
2. **Same content in every option,** so only the style varies. Use real material from the user's own work (a recent PR, a real screen, real text), not lorem ipsum.
3. **Show, don't describe.** Render them as they'd really appear, side by side or stacked, each with a one-line label of what makes it different and a way to pick it (a button, or a multiple-choice question). Code blocks only when the thing itself is code.
4. **Wait for the pick.** Accept a mix ("A, with B's headings") as a pick.

## Between rounds

- **Change one thing at a time.** Round 2 onward: three variations on the pick, each changing a single dimension (length, depth, section names, what's included). Say which dimension each one changes.
- **New example after round 1.** Run the variations on a different real example, so the user also sees whether the style holds up on other content.
- **Take "none of these" as information.** If the user rejects all three, redraw all three in the direction they pointed; ask one short question only if they gave no reason. Don't defend the rejected ones.
- **Feedback beats the options.** When the user says what's missing ("it doesn't say what we're building"), the next round keeps the pick and adds that, in three ways.

## Finish

1. **Stop when the user accepts,** or after about 5 rounds; then propose the closest one and ask.
2. **Write the winner down:** the template, rules learned in the rounds (each one a line, from what the user rejected or asked for), and one example. Put it where it's used: a skill, a style guide, a config, or the code. Ask before writing if it's not obvious where.
3. **One-line report:** the winning option and the rules it added.
