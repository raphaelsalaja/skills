[![skills.sh](https://skills.sh/b/raphaelsalaja/skills)](https://skills.sh/raphaelsalaja/skills)

A collection of agent skills for building interfaces with coding agents.

They come in two kinds. **Principle** skills hold a standard the agent applies while it works. **Procedure** skills run a job in order, and the ones marked user-invoked only run when you call them.

## The pair

The house rule. Every rule shows the broken line and the line that replaces it.

A skill follows it in `## The pair`: one row per rule id, the broken line in the second column and the replacement in the third. Findings stay `file:line - [rule-id]`. A rule with no pair is not finished.

## Skills

### Principles

- [**scope**](skills/scope/SKILL.md): Changes **exactly what was asked**, keeps what already worked and finishes every item in the message.
- [**reuse**](skills/reuse/SKILL.md): Reaches for the **project's own components**, then a maintained library, then a native feature, before writing new code.
- [**restraint**](skills/restraint/SKILL.md): Ships the **smallest thing** that does the job and deletes what nobody asked for.
- [**copy**](skills/copy/SKILL.md): Writes interface labels, errors, confirm dialogs and statuses, short and plain, in the project's casing or **Title Case** when it has none.
- [**prose**](skills/prose/SKILL.md): Writes posts and breakdowns that **open on where the author stands**, show the options that lost, give exact numbers and mark every guess as a guess.
- [**defaults**](skills/defaults/SKILL.md): Applies house defaults for **scroll edges**, surfaces, theme, focus, names, page structure, links, mobile, type, tables, data, loading and sound.
- [**forms**](skills/forms/SKILL.md): Builds forms that **label every field**, ask for the right keyboard, take typed and pasted input, validate on submit and never ask twice.
- [**overlays**](skills/overlays/SKILL.md): Builds dialogs, menus, popovers, tooltips, sheets and toasts on **the browser's top layer**, with declared dismissal and a page that never moves.
- [**motion**](skills/motion/SKILL.md): Applies house motion for what animates, **easing, durations**, springs, gestures, exits, motion blur and reduced motion.
- [**color**](skills/color/SKILL.md): Holds text and control **contrast to exact ratios**, routes colour through role tokens and gives dark mode its own palette.
- [**states**](skills/states/SKILL.md): Designs **every state a screen can enter**, from first run and filtered to zero through failures, rollbacks, stale data and the end of a list.

### Procedures

- [**verify**](skills/verify/SKILL.md): Checks a change **in the running app** before calling it done, then says where to see it.
- [**gather**](skills/gather/SKILL.md): Collects references from **the user's own saves** and every site they pick onto one linked board before a design is built.
- [**match**](skills/match/SKILL.md): Rebuilds a named reference from its **real source and computed values**, then compares the two side by side.
- [**rule**](skills/rule/SKILL.md): Turns a **repeated correction** into a short project rule with the broken and fixed line, then applies it to existing code.
- [**viewports**](skills/viewports/SKILL.md): Renders a page at **every width**, each breakpoint edge, a short landscape phone, 400% zoom, 200% text and spaced, longer, shorter, unbroken or mirrored text, then reports what overflows, clips or hides.
- [**icons**](skills/icons/SKILL.md): Draws a missing icon or adds one the set lacks, in the **project's own style** measured from every icon the set already has, then shows the whole set on one sheet.
- [**ship**](skills/ship/SKILL.md): Commits, pushes, merges and releases a change, **watches the checks** and confirms it is live. User-invoked.
- [**prototype**](skills/prototype/SKILL.md): Builds several **real, labelled variants** of one idea on a single page so the user can pick, then deletes the rest. User-invoked.
- [**lab**](skills/lab/SKILL.md): Builds a temporary page that shows **every variant and state** of real components at once, each linked to its source. User-invoked.
- [**deconstruct**](skills/deconstruct/SKILL.md): Breaks an animation or interaction into **a state machine and a timeline** of every property, on a page you can scrub and edit. User-invoked.
- [**alignment**](skills/alignment/SKILL.md): Measures a running page for edges, gaps, centring and radii that **miss by a pixel or two**, then judges visual weight and returns a numbered report with proof. User-invoked.
- [**keyboard**](skills/keyboard/SKILL.md): Walks a running page with **the keyboard alone**, records every focus stop and reports controls it cannot reach, see or operate. User-invoked.
- [**frames**](skills/frames/SKILL.md): Records **a performance trace** of one interaction on a throttled CPU, names what drops frames or delays input, then proves the fix with a second trace. User-invoked.
- [**vitals**](skills/vitals/SKILL.md): Records **a cold page load** on a throttled network and CPU, names what delays the largest paint or shifts the layout, then proves the fix with a second recording. User-invoked.
- [**invariants**](skills/invariants/SKILL.md): Finds the **state machines and rules** an app relies on but never enforces, then returns a numbered report of where to enforce each one. User-invoked.
- [**stress**](skills/stress/SKILL.md): Swaps **the worst real data** into a screen through its own data boundary, then reports every value that breaks it. User-invoked.
- [**animate**](skills/animate/SKILL.md): Finds where **content teleports** between states and adds the smallest motion that explains each change, gated by how often it happens. User-invoked.
- [**package-my-work**](skills/package-my-work/SKILL.md): Records one interaction in a running page as **a short, sharp clip**, framed on the component with a real cursor or touch and one push-in on the detail that matters.
- [**product-shot**](skills/product-shot/SKILL.md): Turns real product screens into **launch stills and clips**, laid back in 3D and cropped hard, with a sharp band through the feature, raised menus, grain and light falloff.
- [**avatar**](skills/avatar/SKILL.md): Draws any object as **a flat character with two capsule eyes**, then animates its whole body so it glances, blinks, breathes, follows the pointer and falls asleep. User-invoked.
- [**bots**](skills/bots/SKILL.md): Turns chosen Grok Bots into **a shakeable pile**, portfolio cards and an org chart page, each with a link to copy the bot, with private details stripped. User-invoked.
- [**sketchbook**](skills/sketchbook/SKILL.md): Generates a daily batch of interaction experiments in the project's own stack as **live tiles you keep or kill**, learning your taste with every batch. User-invoked.
- [**iconset**](skills/iconset/SKILL.md): Builds or redraws **a whole icon library** from the user's description and at most 3 questions, a confirmed sample row, shared parts and one build command. User-invoked.
- [**audit**](skills/audit/SKILL.md): Reviews a change, a session or a whole codebase **against every skill** in this collection and returns one ranked, numbered report. User-invoked.

## Install

```bash
npx skills add raphaelsalaja/skills
```

## Use a skill

Principle skills and `verify`, `gather`, `match`, `rule`, `viewports` and `icons` apply on their own when the work calls for them. Call the user-invoked ones by name:

```text
/ship
/prototype a denser filter bar
/lab the menu components
/deconstruct the copy button animation
/alignment the settings page
/keyboard the settings dialog
/frames opening the command palette
/vitals the pricing page
/invariants the editor store
/stress the members table
/animate the inbox
/avatar a coffee cup for the support card
/bots my whole team
/sketchbook
/iconset redraw our whole icon set
/audit the uncommitted diff
```

A review ends as `file:line` findings with a rule id, then a short summary table. `Block` means a high-severity finding remains. `Approve` means it does not.
