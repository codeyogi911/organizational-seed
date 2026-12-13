# The format

A space is a folder of plain text pages about one thing you run: a business, a
job hunt, a research project, a household. Five rules make it more useful
every time you work in it. Any person with a text editor, and any AI app, can
follow them.

## The five rules

| Rule | What it means |
|---|---|
| **One home per fact** | Each page holds one fact, decision or skill, and each fact lives on one page. Link to a page instead of copying it. Two pages should never disagree. |
| **Say where it came from** | A page names its source and date. A fact with no source counts as unchecked. |
| **Keep the history** | Correct a page where it stands and say why. In a folder kept in Git, the commit says why and Git keeps the old version. Without Git, add a newer page that replaces the old one. |
| **A miss fixes the skill** | Every skill says what good looks like. Every task ends with a result, good or a miss. A miss changes the skill in the same sitting, so it cannot happen twice. |
| **Ask only for what steers** | Task results, skill fixes after a miss and facts are added freely. Loosening how work is judged, what an AI is told to do, or who may do what asks the owner first. |

## One page looks like this

```markdown
---
id: flour-supplier
type: fact
date: 2026-02-10
source: Tom, by phone
state: current
---

# Where our flour comes from

We buy flour from the mill on Station Road, delivered every Tuesday.
Orders close on Friday at noon.
```

The lines between the two `---` marks say what the page is, when it was
written, where it came from and whether it is still current. The rest is
ordinary writing. Pages are Markdown, so any editor or app can open them.

## The lines at the top

| Line | Needed on | What to write |
|---|---|---|
| `id` | every page | The file name without `.md`. |
| `type` | every page | One of the page types below. |
| `date` | every page | The day the page was written, as `YYYY-MM-DD`. |
| `source` | every page except tasks | Where it came from: another page in the space, a web address, or plain words such as `Tom, by phone`. |
| `state` | every page | One of the states listed for its type. |
| `skill` | tasks | The skill the work followed, by its `name`, or `none` if no skill fit. |
| `result` | tasks | `good` if the result met the skill's "What good looks like", `miss` if a line did not hold (copy that line), or `unknown` until it can be checked. |
| `updated` | optional | The day the page last changed. On a skill, the day of its last fix. |
| `replaces` / `replaced-by` | optional | The page this one replaces, or the newer page that replaced it. |

Paths in these lines start from the top of the space, where `about.md` is. A
task is its own source, so it has none.

## Page types

| Type | Holds | States | Where it lives |
|---|---|---|---|
| `about` | What this space is, who the owner is, what matters. One per space. | `current` | `about.md` |
| `skill` | How one kind of work is done, step by step. | `draft`, `current`, `replaced` | `skills/<name>/SKILL.md` (see below) |
| `decision` | Something the owner decided, and why. | `current`, `replaced` | `decisions/` |
| `fact` | Something true about the world: a price, a supplier, an account. | `current`, `replaced` | `facts/` |
| `task` | One piece of work and how it ended. Only for a space with no task list of its own; finished tasks are removed after 30 days. | `open`, `done` | `tasks/` |

**Retired types.** Older spaces may still hold `lesson` pages in `lessons/`
and `work` pages in `work/`. They stay readable, but nothing new is written
there. When one still says something true, move that into the skill or fact
it was about, then clear the old page.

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

**What good looks like** comes first in every skill, before the steps. It is
two to five lines describing a good result, so whoever does the work can
still do the right thing when the steps don't fit the case in front of them.

- Describe the result, not the steps: "Everyone it is for can eat it
  safely", not "use the allergy checklist".
- Make each line something a person who didn't do the work can check, and
  say when: right away, when the owner decides, or after a wait.
- Tie each line to what matters: money, the customer, time, or a mistake
  avoided.
- Keep it to five lines or fewer. More means the skill is doing two jobs.
- If the work ends with the owner deciding, include "the owner takes it as
  proposed".

"Done when" can stay too: it says the work is finished. What good looks like
says the work was right.

Name task files with their date first, such as
`2026-03-14-birthday-cake-for-sam.md`, so they sort in order.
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

**Correcting.** When a page is wrong, fix it where it stands and set
`updated`. In a folder kept in Git, the commit says what changed and why,
and the old version stays in the history. Without Git, write a new page
with `replaces:` naming the old one, and set the old page to
`state: replaced` with `replaced-by:` naming the new one.

**The task loop.** Every task names its `skill` and ends with a `result`:
good or a miss against the skill's "What good looks like". A miss counts
most when the owner says no to the result or changes it. On a miss, the
skill is fixed in the same sitting: the step that failed is changed, the
skill's `updated` date is set, and the commit says what changed. There is
no separate note about it. Git is the record.

**Healthy knowledge.** Good knowledge makes the next piece of work go right
the first time, so you judge it by results, not by how tidy the pages are.
Look at the last 30 days of task results:

- **A skill is healthy** when its recent results met what good looks like,
  and every miss has already changed the skill.
- **The whole space is healthy** when every skill says what good looks like,
  no miss has happened twice, and no two pages disagree.

A skill with no recent tasks, or with tasks that don't say a result, is not
known yet. It is not healthy until its results show it.

**Work with no skill yet.** Do the work and mark the task `skill: none`. If
the same kind of work comes up again, write a skill for it as `draft`,
starting with what good looks like. A draft becomes `current` after three
good results within 30 days with no miss since it last changed. A draft
unused for 30 days is removed; Git keeps it.

**What steers, and what doesn't.** Task results, skill fixes after a miss
and facts are added freely by anyone working in the space, including an AI.
The about page, decisions, the instructions an AI follows (`AGENTS.md`), and
any change that loosens a skill's "What good looks like", "Never" or a step
that waits for the owner, steer future work, so the owner says yes first.

**What never goes in.** Passwords, keys, card numbers and other secrets.
Name where a secret is kept, never the secret itself.

## A worked example

[example/](example/about.md) is a small invented bakery. Its skill for
custom cake orders says what good looks like, and step 3 shows a miss
fixing the skill: it was added, with its date, the week a nut-allergic
guest was offered almond sponge. The skill follows a decision the owners
made. Read it in that order:
[skill](example/skills/take-a-custom-cake-order/SKILL.md),
[decision](example/decisions/deposit-for-custom-cakes.md).

## A company to start from

[company/](company/about.md) is a space to start a business from: the
skills every business needs, an about page with the few rules that never
change, and fact pages to fill in. Its skills arrive as `draft`. They are
written to be followed as they are, and each becomes `current` by its
results. [README.md](README.md) lists them.
