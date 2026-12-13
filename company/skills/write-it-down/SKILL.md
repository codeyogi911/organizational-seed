---
name: write-it-down
description: "Keeps what the business knows in one clean place: decides where a piece belongs (a task's result, a fact, a decision, a skill), writes it so someone who was not there can rely on it, and merges, splits or retires skills when they drift. Use when work turns up something the business should still know later, when a task ends with a miss, when the same question is asked twice, when two pages disagree, and when asked to 'remember this', 'write this down' or 'tidy our skills'."
metadata:
  type: skill
  date: "2026-12-13"
  source: company template
  state: draft
---

# Write it down

What the business knows is only useful if the next person can find it and
trust it. It goes bad when it is saved in the wrong place, copied into two
places that drift apart, or written with no source. This skill is the
Knowledge area's official skill. The way of doing it is the same in every
space: in Mainmind it is the built-in **knowledge-loop** skill, and an AI
working in a plain folder reads [FORMAT.md](../../../FORMAT.md). This page
holds only this space's own choices.

## What good looks like

- Someone who was not there can act on the page without asking anyone. *(the next time it is needed)*
- Each thing is written in one place, and everything else links to it. *(right away)*
- Every skill sits under one area on [the map](../find-the-right-skill/references/domain-map.md). *(right away)*
- A miss changed the skill it came from, in the same sitting. *(the same day)*

**Done when** the change is saved in its place, linked from where it will
be looked for, and the save says what changed and why.

## Where it goes

| You have | It goes |
|---|---|
| How one piece of work went | On that task, as its result: good or a miss. Not a new page |
| A step a skill should have had, found by a miss | In that skill, now, with `updated` set to today |
| A variant of a skill's work (one platform, one kind of supplier) | A page in that skill's `references/` |
| Something true about the world: a price, terms, an address | `facts/`, one thing per page |
| Something the owner chose, and why | `decisions/`, in their words |
| A new kind of work done twice | A draft skill ([write-a-skill](../write-a-skill/SKILL.md)), under its area on the map |
| A password, a key, a card number | Never written here. Write where it is kept |

## This space's choices

- **Facts** live in [facts/](../../facts/what-we-sell.md), one page each.
  The about page holds only what never changes.
- **The map** is kept by the owner. Adding a skill under an area needs no
  yes; adding an area or changing its official skill is the owner's call.

## Steps

1. **Search before you write.** Add to the page that already covers it. A
   second page on the same thing is how two answers appear.
2. **Check it against its source** while you have it in hand. If you cannot,
   write it and mark it unchecked.
3. **Write it for someone who was not there.** The thing in the first line.
   Full names, real dates, amounts with their currency.
4. **Link, do not copy.** A skill links to the fact it needs.
5. **Save it with a line that says what changed and why.** In a folder kept
   in Git, that line is the commit message, and the history is the record.
   Write no separate log of the change.
6. **Tidy as you go.** Two skills with one outcome are merged. A skill with
   two outcomes is split. A draft unused for 30 days is removed. Say so in
   the save.

## When the steps don't fit

- **Two pages disagree.** Find the source for each and correct the wrong
  one. If no source settles it, tell the owner what each page says.
- **A page and the real system disagree.** The system is the present. Use
  it, and correct the page.
- **It is personal to someone** (health, family, money). It stays out unless
  the owner asks for exactly that.

## Boundaries

**Free to do:** write or correct a fact, put a task's result on it, fix a skill after a miss, merge or retire a skill and say so.

**Owner's yes first:** a new rule, a money or legal limit, writing a decision or the about page, and settling two of the owner's rulings that disagree.

### Never

- Never write a secret into any page, note or message.
- Never copy a fact into a second page. Link to it.
- Never write a number, a date or a name you did not see in a source,
  unless you mark it unchecked.
- Never save how one task went as a page. It goes on the task.

## How to tell it is working

Two numbers: how often the owner is asked something a page already
answers, and misses that happened twice.

## Hands off to

- A new way of working: [write-a-skill](../write-a-skill/SKILL.md)
- A choice that is the owner's: [ask-the-owner](../ask-the-owner/SKILL.md)
- Where a skill sits: [find-the-right-skill](../find-the-right-skill/SKILL.md)
