# The open format

> **This repository is archived.** The company template and skills now live in [Mainmind](https://mainmind.app/). [Read the current knowledge guide](https://mainmind.app/docs/knowledge-format) to see how spaces, skills, and records work today.
>
> The files below remain available under Apache 2.0 as a standalone example. You can still copy them and use them locally.

Keep what you know about something you run (a business, a job hunt, a
project) as a folder of plain text pages that gets more useful every time you
work. Five rules and one page format, readable by you and by any AI app. No
account, no special software, and nothing to leave behind if you switch apps.

- [FORMAT.md](FORMAT.md): the five rules and how a page is laid out.
- [The improvement loop](https://mainmind.app/docs/improvement-loop): the one
  guide to writing pages and skills well, and making them better. Mainmind
  keeps it, and it works in a plain folder too.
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

[company/](company/about.md) is a furnished start for any business: 25
skills written so that a new teammate or a modest AI can follow them, an
about page with the few rules that never change, and fact pages to fill in.

**The business** (17 skills), one for each thing every business has to do:

| Area | Skills |
|---|---|
| Sales | [answer-a-lead](company/skills/answer-a-lead/SKILL.md), [bring-customers-back](company/skills/bring-customers-back/SKILL.md) |
| Support | [answer-a-customer](company/skills/answer-a-customer/SKILL.md), [learn-from-customers](company/skills/learn-from-customers/SKILL.md) |
| Marketing | [publish-content](company/skills/publish-content/SKILL.md), [run-paid-ads](company/skills/run-paid-ads/SKILL.md) |
| Offer | [set-a-price](company/skills/set-a-price/SKILL.md) |
| Delivery | [deliver-an-order](company/skills/deliver-an-order/SKILL.md) |
| Supply | [buy-and-restock](company/skills/buy-and-restock/SKILL.md) |
| Money | [get-paid](company/skills/get-paid/SKILL.md), [pay-a-bill](company/skills/pay-a-bill/SKILL.md), [watch-the-cash](company/skills/watch-the-cash/SKILL.md), [close-the-month](company/skills/close-the-month/SKILL.md), [keep-deadlines](company/skills/keep-deadlines/SKILL.md) |
| People | [hire-someone](company/skills/hire-someone/SKILL.md), [pay-the-team](company/skills/pay-the-team/SKILL.md) |
| Front door | [sort-what-comes-in](company/skills/sort-what-comes-in/SKILL.md) |

**How the company works** (7 skills), the same in every business. They say
how work moves and how the business learns from it:

| Area | Skills |
|---|---|
| Work | [do-a-piece-of-work](company/skills/do-a-piece-of-work/SKILL.md), [find-the-right-skill](company/skills/find-the-right-skill/SKILL.md), [keep-a-goal](company/skills/keep-a-goal/SKILL.md), [keep-the-routines](company/skills/keep-the-routines/SKILL.md), [run-the-week](company/skills/run-the-week/SKILL.md), [set-up-the-company](company/skills/set-up-the-company/SKILL.md) |
| Knowledge | [write-it-down](company/skills/write-it-down/SKILL.md) |

Every skill has the same parts in the same order: why the work matters,
what good looks like, what to read first, the steps, what to do when the
steps don't fit, the limits (what is free, what is never done), two numbers that show it is working,
and where the work goes next. What an AI does on
its own and what the owner approves is on one page,
[the policy](company/POLICY.md), and every skill links to it. The skills arrive as `draft`: use them
as they are, correct them when a result misses, and make each one `current` once it
has done real work for you.

The skills hold what is the same for every business. What is particular to
yours goes on the fact pages (what you sell, what you promise, how you
sound) and in your decisions, and the skills read those.

## Use it with any AI app

Many apps that work in a folder, such as Claude Code, Codex and Cursor, read
`AGENTS.md` on their own. If yours does not, tell it to read `AGENTS.md` first. In a chat app such as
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
