---
name: write-a-lesson
description: "Turns something a piece of work taught into a short lesson that names what happened, what it teaches and the exact page it should change. Use when a task ends as a miss, the same day; when the owner says no to a result or changes it, when the same question or problem comes up a second time, when a step in a skill turned out wrong or missing, and when asked 'what did we learn'."
metadata:
  type: skill
  date: "2026-12-07"
  source: company template
  state: draft
---

# Write a lesson

A business gets better only if a mistake changes how the work is done next
time. A lesson is the small bridge between one piece of work and the skill
that should have prevented the problem. Lessons fail when they are vague
("be more careful"), when they blame a person rather than find the missing
step, or when they do not say which page to change, so nobody ever changes
it.

## What good looks like

- Someone who was not there understands what happened from the lesson alone. *(right away)*
- The lesson names one page and proposes the words to add or change. *(right away)*
- Had the proposed change been in place, the miss would not have happened. *(when it is folded in)*
- The lesson is written the day the work ended. *(same day)*

**Done when** the lesson is saved in `lessons/` with its source and the
page it applies to, and the task's work note links to it.

## When to write one

Write a lesson when any of these is true:

- The task ended as a miss against the skill's "What good looks like".
- The owner said no to a result, or changed it before approving. This is
  the strongest signal there is: it shows what they wanted and did not get.
- The same question, problem or surprise has now happened twice.
- A step in a skill was wrong, missing, or had to be worked around.
- There was no skill, and the work went well in a way worth repeating.

Do not write one for a slip that the skill already covers and that simply
was not followed once. Note that on the task. If it happens again, the
skill is too hard to follow, and that is a lesson.

## Steps

1. **Start from the work note.** The lesson's source is that task. If
   there is no work note, write it first.
2. **Write what happened, as facts.** What was asked, what was done, what
   the result was, what it cost (money, time, a customer's patience). No
   adjectives and no names of who was at fault.
3. **Ask "why" until you reach something a page could change.** "The
   parcel was late" → "it was packed late" → "nobody saw the order until
   Tuesday" → "orders placed on Sunday are not in Monday's list". The last
   one can be fixed. Stop there.
4. **Write what it teaches in one sentence** that would hold for the next
   case, not only this one. "Monday's order list includes everything since
   Friday's list, not only Monday's orders."
5. **Name the one page it should change:** usually a skill, sometimes a
   fact or a decision. If you truly cannot tell, write `unknown`; the
   weekly fold will place it.
6. **Propose the change in words that could be pasted in,** and say where:
   a new step, a changed step, a line under "When the steps don't fit", a
   line under "Never". Keep it as small as will do the job.
7. **Check it with one question:** if this change had been in the page,
   would the miss have happened? If yes, you have not reached the cause. Go
   back to step 3.
8. **Save it** with its date, its source, the page it applies to, and the
   state `open`. Link it from the task. Do not change the skill yourself:
   [fold-lessons-in](../fold-lessons-in/SKILL.md) does that, with the
   owner's yes.

## A lesson that fails, and one that works

**Fails**

> We need to be more careful with addresses. The team should double-check
> before shipping.

Nobody can act on it. It names no page and no step, and "be careful" was
already everyone's intention.

**Works**

> **What happened.** Order 1188 went to the customer's old address. They
> had written with a new one two days after ordering. The message was
> answered ("thanks, noted") but the order was never changed. A second
> parcel was sent at our cost: £14 delivery and a week's delay.
>
> **What it teaches.** A change a customer asks for is not done when we
> reply. It is done when the order itself is changed.
>
> **Where it belongs.** `skills/answer-a-customer/SKILL.md`, step 9.
>
> **Proposed change.** Add to step 9: "If the customer asked for a change
> to an open order (address, item, date), change the order before sending
> the reply, and say in the reply that it is done."

## When the steps don't fit

- **It was one person's slip.** Still ask what would have caught it. A
  check, a clearer step or an example usually would.
- **The cause is outside the business** (a carrier, a supplier). The
  lesson is about what we do when it happens, or whom we use.
- **Two things went wrong.** Two lessons. One teaching each.
- **The lesson says the owner's decision was wrong.** Write what happened
  and what it cost, plainly. Whether to change the decision is theirs.
- **A lesson already exists for this.** Add this case to it as a second
  example. A lesson that has happened twice goes first in the weekly fold.

## Boundaries

**Free to do:** write what happened, what it teaches and which skill it applies to.

**Owner's yes first:** nothing. A lesson changes no skill until [fold-lessons-in](../fold-lessons-in/SKILL.md) puts it in front of the owner.

### Never

- Never name a person as the cause. Find the missing step.
- Never write "be more careful", "double-check" or "communicate better".
  Say what to check, when, against what.
- Never change the skill in the same breath. The lesson proposes; the fold
  decides.
- Never leave out a miss because it is embarrassing. Those are the
  valuable ones.

## How to tell it is working

Two numbers: misses that have a lesson, and lessons that name a page and
propose its words.

## Hands off to

- Folding it into the page: [fold-lessons-in](../fold-lessons-in/SKILL.md)
- The task it came from: [do-a-piece-of-work](../do-a-piece-of-work/SKILL.md)

## Lessons folded in

None yet. When a lesson changes this skill, list it here with its date.
