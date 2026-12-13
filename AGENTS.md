# For any AI working in this folder

This folder keeps knowledge in the open format described in
[FORMAT.md](FORMAT.md). Follow it whenever you read or write here.

1. **Find the space.** A space is a folder with an `about.md` at its top.
   [example/](example/about.md) is an invented one; the person you are
   helping may have their own. Read its `about.md` first. It says what the
   space is for and who the owner is.
2. **Read before you work.** Look for a skill in `skills/` that fits the
   task (its `description` says when to use it), and the decisions and facts
   it links to. Read its "What good looks like" first, then follow the
   skill. When a step doesn't fit the case, aim for what good looks like.
3. **End each task with a result.** Say whether it was `good` or a `miss`
   against the skill's "What good looks like", in one line, on the task
   itself. Where the space has a task list, use it. In a plain folder with
   none, keep one page per open task in `tasks/` and remove finished ones
   after 30 days.
4. **A miss fixes the skill now.** In the same sitting, change the step
   that failed, set the skill's `updated` date, and say what changed in the
   commit. Don't write a separate note about it: Git is the record.
5. **One home per fact.** Before writing, search. If a page already says
   it, change that page; if two pages disagree, make one of them the home
   and link the other to it. Every page has a `source` and a `date`. If you
   can't say where something came from, say it is unchecked.
6. **Correct in place.** In a folder kept in Git, fix the page and say why
   in the commit. Without Git, write a newer page that replaces the old
   one, as FORMAT.md describes.
7. **Ask before changing what steers.** Task results, skill fixes after a
   miss and facts you may add freely. Ask the owner before you change
   `about.md`, a decision or this file, or loosen a skill's "What good
   looks like", "Never" or a step marked **Owner's yes**.
8. **Never store secrets.** No passwords, keys, card numbers or private
   access codes in any page. Write where a secret is kept, never the secret.
9. **Ask before acting outside the folder.** Don't send, pay, sign or publish
   anything on the owner's behalf unless they asked for that exact thing.
