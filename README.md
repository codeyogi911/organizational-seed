# The open format

Keep what you know about something you run (a business, a job hunt, a
project) as a folder of plain text pages that gets more useful every time you
work. Five rules and one page format, readable by you and by any AI app. No
account, no special software, and nothing to leave behind if you switch apps.

- [FORMAT.md](FORMAT.md): the five rules and how a page is written.
- [AGENTS.md](AGENTS.md): what any AI follows in a folder like this.
- [example/](example/about.md): a small invented bakery, written this way.
- [company/](company/about.md): a company to start from. The skills every
  business needs, ready to make your own.

## Start

Download this repository (on GitHub: **Code**, then **Download ZIP**), or
copy it with git. Keep `AGENTS.md` and `FORMAT.md`. Then either:

- **Start from the company.** If you run a business, rename `company/` to
  your own name and ask your AI to "set up the company". It reads what is
  public about your business, drafts the pages and asks you the rest.
- **Copy the example.** Rename `example/` to your own name and rewrite its
  pages for what you run.
- **Start with one page.** Delete `example/`, make a folder, and write an
  `about.md` in it: what this is, who the owner is, what matters. Add the
  rest as work happens.

## The company template

[company/](company/about.md) is a furnished start for any business: 27
skills written so that a new teammate or a modest AI can follow them, an
about page with the few rules that never change, and fact pages to fill in.

**The business** (18 skills), one for each thing every business has to do:

| Area | Skills |
|---|---|
| Sales | [answer-a-lead](company/skills/answer-a-lead/SKILL.md), [bring-customers-back](company/skills/bring-customers-back/SKILL.md) |
| Support | [answer-a-customer](company/skills/answer-a-customer/SKILL.md), [learn-from-customers](company/skills/learn-from-customers/SKILL.md) |
| Marketing | [publish-content](company/skills/publish-content/SKILL.md) |
| Advertising | [run-paid-ads](company/skills/run-paid-ads/SKILL.md) (with pages for Meta, Google and Amazon), [write-ad-copy](company/skills/write-ad-copy/SKILL.md) |
| Offer | [set-a-price](company/skills/set-a-price/SKILL.md) |
| Delivery | [deliver-an-order](company/skills/deliver-an-order/SKILL.md) |
| Supply | [buy-and-restock](company/skills/buy-and-restock/SKILL.md) |
| Money | [get-paid](company/skills/get-paid/SKILL.md), [pay-a-bill](company/skills/pay-a-bill/SKILL.md), [watch-the-cash](company/skills/watch-the-cash/SKILL.md), [close-the-month](company/skills/close-the-month/SKILL.md), [keep-deadlines](company/skills/keep-deadlines/SKILL.md) |
| People | [hire-someone](company/skills/hire-someone/SKILL.md), [pay-the-team](company/skills/pay-the-team/SKILL.md) |
| Front door | [sort-what-comes-in](company/skills/sort-what-comes-in/SKILL.md) |

**How the company works** (9 skills), the same in every business. They say
how work moves and how the business learns from it:

| Area | Skills |
|---|---|
| Work | [do-a-piece-of-work](company/skills/do-a-piece-of-work/SKILL.md), [find-the-right-skill](company/skills/find-the-right-skill/SKILL.md), [ask-the-owner](company/skills/ask-the-owner/SKILL.md), [keep-a-goal](company/skills/keep-a-goal/SKILL.md), [keep-the-routines](company/skills/keep-the-routines/SKILL.md), [run-the-week](company/skills/run-the-week/SKILL.md), [set-up-the-company](company/skills/set-up-the-company/SKILL.md) |
| Knowledge | [write-it-down](company/skills/write-it-down/SKILL.md), [write-a-skill](company/skills/write-a-skill/SKILL.md) |

Every skill has the same parts in the same order: why the work matters,
what good looks like, what to read first, the steps, what to do when the
steps don't fit, the limits (what is free, what waits for the owner's yes, what is never done), two numbers that show it is working,
and where the work goes next. Each step that sends, pays, publishes or
promises is marked **Owner's yes**. The skills arrive as `draft`: use them
as they are. Every task ends with a result, and a miss fixes the skill the
same day. A skill becomes `current` after three good results in 30 days.

The skills hold what is the same for every business. What is particular to
yours goes on the fact pages (what you sell, what you promise, how you
sound) and in your decisions, and the skills read those. Knowledge runs from
general to specific: an area's official skill, its variants as pages beside
it, and your own facts on the pages it links to.

## Use it with any AI app

Many apps that work in a folder, such as Codex and Cursor, read `AGENTS.md`
on their own, and `CLAUDE.md` points Claude Code to it. If yours reads
neither, tell it to read `AGENTS.md` first. In a chat app such as
ChatGPT, Claude or Grok, add `AGENTS.md`, `FORMAT.md` and your space's pages
to the chat, then paste:

```text
Read AGENTS.md and follow it for this folder. Start with about.md.
```

The pages are Markdown, so you can also read and edit every one of them
yourself in any text editor.

## Mainmind

[Mainmind](https://mainmind.app/docs/knowledge-format) is one app that runs
this format for you, across every AI app you use. You don't need it, and you
can leave it at any time with your folder intact.

## License

Apache-2.0. See [LICENSE](LICENSE).
