---
name: write-a-skill
description: "Writes or rewrites a skill so that a new person or a modest AI can follow it and get a good result the first time. Use when the same kind of work has been done twice with no skill, when a skill has grown long or confusing, when one skill is doing two jobs, and when asked to 'write a skill', 'write down how we do this' or 'improve this skill'."
metadata:
  type: skill
  date: "2026-12-13"
  source: company template
  state: draft
---

# Write a skill

A skill is how the business does one kind of work, written so that the
least experienced reader still does it right. The expert who writes it
knows too much: they skip the step that is obvious to them and explain the
part that needs no explaining. A good skill says why the work matters,
shows what a good result looks like before any steps, and is exact where a
mistake is costly and loose where many ways are fine.

## What good looks like

- Someone new, following only the skill, gets a result the owner accepts as it is. *(the first three times it is used)*
- The reader knows what a good result is before reading a single step. *(right away)*
- Every step that sends, pays, publishes or promises is marked as waiting for the owner's yes. *(right away)*
- The skill fits on a few screens, with detail on pages beside it. *(right away)*

**Done when** the skill is saved as a draft in its own folder, has a row on
[the map](../find-the-right-skill/references/domain-map.md), and has been
used on real work.

## Before writing

1. **Search for a skill that already does this.** If one does, improve it.
   Two skills for one job means two different answers.
2. **Do the work at least twice first,** and keep those tasks. A skill
   written from imagination describes problems that never happen and
   misses the ones that do.
3. **Decide that it is one kind of work.** One trigger, one owner, one
   kind of approval. If any of the three differs, it is two skills.
   Variants of the same work (kinds of post, kinds of supplier) are one
   skill with a reference page for each variant.

## The shape every skill has

Use [references/skill-template.md](references/skill-template.md) and fill
each part in this order. Every skill here has the same parts in the same
order, so a reader who has learned one can find their way in any.

1. **Name:** a verb and what it acts on, lower case with hyphens:
   `pay-a-bill`, `answer-a-customer`.
2. **Description:** what it does, then "Use when…", with the words a
   person would really say. This is all a reader sees when choosing a
   skill, so name the moment.
3. **Why it matters:** two to four sentences under the title. What goes
   wrong when this work is done badly, and the one mistake that costs the
   most. A reader who knows why can handle a case the steps never
   imagined.
4. **What good looks like:** two to five lines, each a result someone else
   can check, each with when it can be checked. Results, not steps:
   "Everyone it is for can eat it safely", not "use the allergy
   checklist". Then **Done when**: the point at which the work is
   finished.
5. **Read first:** the facts and decisions the work needs, as links.
   Leave this part out when the work needs none.
6. **Steps:** in the order the work happens. Mark each step that waits for
   the owner with **Owner's yes**.
7. **When the steps don't fit:** the three to six hard cases that really
   come up, each with what to do.
8. **Boundaries:** what is free to do, what waits for the owner's yes,
   and under "Never" the few lines that hold whatever happens. Keep the
   whole part under 1,200 characters: an app can hand it to an agent the
   moment work starts, before the agent has read anything else.
9. **How to tell it is working:** two numbers.
10. **Hands off to:** a link to each skill that takes the work next.

There is no history section. Each change is dated in `updated` and
described in its commit; Git keeps the rest.

## How to write the steps

- **Match the tightness to the risk.** Where a mistake costs money or
  cannot be undone (paying, sending, ordering, filing), write exact
  numbered steps. Where many ways are right (writing a post, reading
  reviews), give the aim, the rules and an example, and leave room.
- **One action per step,** starting with a verb, with the page or record
  it uses named.
- **Give the reason when it is not obvious.** "Check the bank first,
  because reminding someone who has paid costs more goodwill than the
  invoice." A reader who knows the reason does not skip the step.
- **Give one default, not a menu.** "Send three follow-ups: after two
  days, a week, and another week." If there is an exception, name it.
- **Say what to do when something is missing.** Every skill here uses the
  same rule: unknown is written as unknown, and the owner is asked once.
- **Show the output.** If the work produces a message, a table or a
  report, show one good example, and where it helps, one that fails and
  why.
- **Use the same word for the same thing** all the way through. If it is
  "the owner" in step 1, it is not "the founder" in step 6.
- **Leave out what any capable reader already knows,** and anything that
  will be untrue next month. A price, a name or a date belongs in a fact
  the skill links to.

## Keep it short

- The body stays under about 150 lines. Past that, move detail for one
  case, one variant or one long example to a page in `references/` beside
  the skill.
- Link each reference page from the skill itself, with a line saying when
  to read it. Never from another reference page.
- "What good looks like", "Never" and every **Owner's yes** stay in the
  skill however short it gets.

## Try it before trusting it

1. Save it with the state `draft`, and add it to the map under the area it
   belongs to.
2. Have it followed on the next real piece of work by someone, or an AI,
   who did not write it. Watch where they hesitate, ask or go wrong. Those
   are the lines to fix, not the reader.
3. **A draft becomes `current` by its results:** three good results within
   30 days, and no miss since it last changed. Whoever closes the third
   good task changes the state and says so in the commit.
4. **A draft unused for 30 days is removed,** with its row on the map. Git
   keeps it if it is ever needed again.
5. **A miss on a current skill fixes the skill the same day** and dates the
   change. A change to "What good looks like", "Never" or an **Owner's
   yes** step waits for the owner.

## Boundaries

**Free to do:** draft the skill in the house shape and test it on a real case.

**Owner's yes first:** any change that loosens "What good looks like", "Never" or an **Owner's yes** step.

### Never

- Never write a skill for work that has not been done yet.
- Never put a secret, or a fact that changes, into a skill.
- Never remove a line from "Never" or weaken "What good looks like"
  without the owner's yes.
- Never copy another skill's text into this one. Link to it.

## How to tell it is working

Two numbers: results under the skill that were good the first time, and
questions the reader had to ask that the skill should have answered.

## Hands off to

- A miss that changes it later, and the facts it links to: [write-it-down](../write-it-down/SKILL.md)
- Its place on the map: [find-the-right-skill](../find-the-right-skill/SKILL.md)
