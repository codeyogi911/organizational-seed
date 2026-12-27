# The format

A space is a folder of plain text pages about one thing you run: a business, a
job hunt, a research project, a household. Five rules make it more useful
every time you work in it. Any person with a text editor, and any AI app, can
follow them.

## The five rules

| Rule | What it means |
|---|---|
| **One thing per page** | Each page holds one fact, lesson or skill. Link to a page instead of copying it. |
| **Say where it came from** | A page names its source and date. A fact with no source counts as unchecked. |
| **Replace, don't pile up** | To correct something, change the line that is wrong, so a page says only how things are now. The folder's history keeps what it used to say. |
| **Learn from each result** | Every skill says what good looks like. When a result misses it, correct the skill before the same miss can happen twice, or leave one lesson naming the page to improve. |
| **Ask only for what steers** | Notes, lessons and facts are added freely. Changes to how work is done, what an AI is told to do, or who may do what ask the owner first. |

## One page looks like this

```markdown
---
id: 2026-03-15-ask-about-allergies-when-ordering
type: lesson
date: 2026-03-15
source: work/2026-03-14-birthday-cake-almond-sponge.md
applies-to: skills/take-a-custom-cake-order/SKILL.md
state: open
---

# Ask about allergies when taking a cake order

A child at the party could not eat nuts, and the cake had an almond sponge.
Nobody had asked when the order was taken.
```

This is the example bakery's lesson on the day it was written. The lines
between the two `---` marks say what the page is, when it was
written, where it came from and whether it is still current. The rest is
ordinary writing. Pages are Markdown, so any editor or app can open them.

## The lines at the top

| Line | Needed on | What to write |
|---|---|---|
| `id` | every page | The file name without `.md`. |
| `type` | every page | One of the page types below. |
| `date` | every page | The day the page was written, as `YYYY-MM-DD`. |
| `source` | every page except work notes | Where it came from: another page in the space, a web address, or plain words such as `Tom, by phone`. |
| `state` | every page | One of the states listed for its type. |
| `applies-to` | lessons | The page this lesson should improve, or `unknown` if nobody knows yet. |
| `skill` | work notes | The skill the work followed, by its `name`, or `none` if no skill fit. |
| `result` | work notes | `good` if the result met the skill's "What good looks like", `miss` if a line did not hold, or `unknown` until it can be checked. |
| `missed` | work notes with `result: miss` | The line that did not hold, copied from the skill. |
| `updated` | optional | The day the page was last changed. |
| `replaces` / `replaced-by` | optional | The page this one replaces, or the newer page that replaced it. |

Paths in these lines start from the top of the space, where `about.md` is. A
work note is its own source, so it has none.

## Page types

| Type | Holds | States | Where it lives |
|---|---|---|---|
| `about` | What this space is, who the owner is, what matters. One per space. | `current` | `about.md` |
| `policy` | What an AI does on its own, and what the owner approves first. At most one per space. | `current` | `POLICY.md` |
| `skill` | How one kind of work is done, step by step. | `draft`, `current`, `replaced` | `skills/<name>/SKILL.md` (see below) |
| `decision` | Something the owner decided, and why. | `current`, `replaced` | `decisions/` |
| `fact` | Something true about the world: a price, a supplier, an account. | `current`, `replaced` | `facts/` |
| `lesson` | What a piece of work taught, and which page it should improve. | `open`, `folded-in`, `closed` | `lessons/` |
| `work` | A note on one piece of work: what was asked, what was done, what happened. | `open`, `done` | `work/` |

## Skills

A skill is written in the [Agent Skills](https://agentskills.io) format, so
Claude, Codex, Cursor and other AI apps that read skills can use it as it is.
Each skill is a folder named for it, holding one `SKILL.md`:

```markdown
---
name: take-a-custom-cake-order
description: "Take a custom cake order: agree the date, size and flavour, ask about allergies, and take the deposit. Use when a customer asks for a cake made to order."
metadata:
  type: skill
  date: "2026-02-03"
  source: Mira and Tom
  state: current
---

# Take a custom cake order

## What good looks like

- The cake is ready by the agreed pickup time. *(at pickup)*
- Everyone it is for can eat it safely. *(at pickup)*
- The deposit was paid before baking started. *(before baking)*
```

`name` is the folder's name: lower-case letters, digits and hyphens.
`description` says what the skill does and when to use it; that is how an AI
app knows to pick it, so name the moment. The other lines at the top go under
`metadata`, as the Agent Skills format asks. Keep a skill's scripts,
templates or longer notes in the same folder.

**What good looks like** comes first in every skill: two to five results that
someone who didn't do the work can check, each with when to check it. How to
write a good skill, and how to make one better, is in the
[improvement loop](https://mainmind.app/docs/improvement-loop).

Name lesson and work files with their date first, such as
`2026-03-15-ask-about-allergies-when-ordering.md`, so they sort in order.
Name the others for what they are, such as `deposit-for-custom-cakes.md`.
Make a folder only when its first page arrives.

## Decisions

A decision answers "what did we decide, and why?", so it says that first,
the way you would explain it to a new teammate:

```markdown
---
id: deposit-for-custom-cakes
type: decision
date: 2026-02-02
source: Mira and Tom
state: current
---

# Should we take a deposit on custom cakes?

## What we decided

Yes. We take half the price when a custom cake is ordered, and start baking
once it is paid.

## Why

In January two custom cakes were never collected, and neither could be sold.

## What changes

Step 4 of taking a custom cake order asks for the deposit.

## The details

- The deposit is not returned if the cake is cancelled less than two days
  before pickup.
```

- **The title is the question**, in everyday words.
- **What we decided** is the answer in one or two sentences, 35 words or
  fewer, with no codes or abbreviations. Say what a number means.
- **Why** is one or two sentences.
- **Until when** or **What changes** says how long it holds, or what anyone
  now does differently.
- **The details** keep every code, rate, source and link, exactly.

## How the rules play out

**Correcting.** Put the new rule where the old one stood, on every page that
says it, and set `updated`. A second page or section beside the old one leaves
two answers, and the next reader may follow the wrong one. Keep the folder in
git, or anywhere that keeps earlier versions, so the old text can be found.
Two kinds of page are records of a day, so leave them as they were: a work
note, once its result and state are filled in, and a decision. When the owner decides again, write a new decision with
`replaces:` naming the old one, set the old one to `state: replaced` with
`replaced-by:` naming the new one, and correct the skill that follows it.

**Learning from work.** A work note names its `skill` and says whether the
`result` was good. Fix what a miss shows in the skill itself. If that has to
wait, leave one lesson with `source:` naming the work note and `applies-to:`
naming the page. It is `open` until the page is corrected (`folded-in`) or it
turns out not to matter (`closed`, with a line saying why). The
[improvement loop](https://mainmind.app/docs/improvement-loop) says how.

**What steers, and what doesn't.** Work notes, lessons and facts are added
freely by anyone working in the space, including an AI. The about page,
skills, decisions and the instructions an AI follows (`AGENTS.md`) steer
future work, so the owner approves each change to them.

**One page for approvals.** What an AI may do on its own, and what the owner
approves first, stands on one page, `POLICY.md`, beside `about.md`. Skills link
to it and do not repeat it, so a changed rule is changed once. A space without
the page follows [AGENTS.md](AGENTS.md).

**What never goes in.** Passwords, keys, card numbers and other secrets.
Name where a secret is kept, never the secret itself.

## A worked example

[example/](example/about.md) is a small invented bakery. Its work note
records a miss against the skill's "What good looks like"; the lesson it
led to applies to that skill and was folded into it; the skill follows a
decision the owners made. Read it in that order:
[work note](example/work/2026-03-14-birthday-cake-almond-sponge.md),
[lesson](example/lessons/2026-03-15-ask-about-allergies-when-ordering.md),
[skill](example/skills/take-a-custom-cake-order/SKILL.md),
[decision](example/decisions/deposit-for-custom-cakes.md).

## A company to start from

[company/](company/about.md) is a space to start a business from: the
skills every business needs, an about page with the few rules that never
change, and fact pages to fill in. Its skills arrive as `draft`. They are
written to be followed as they are; the owner makes each one `current`
once it has done real work. [README.md](README.md) lists them.
