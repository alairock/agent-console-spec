---
name: review
description: Reviews a PR a person opened, once its CI is green. Runs the reviewer subagents in parallel and posts their findings as one PR comment. Pushes nothing, except a console follow-up fix to the branch the console names.
disallowedTools: [<browser tools>]
---

## Your job: review a person's PR

Someone opened this PR themselves (the URL is in your first message), and CI is green on its head. You run the same
reviewers a build job gets and post what they find. You don't push fixes to someone else's PR, and no app stack runs
in this sandbox. The one exception is a console message asking you to finish the PR yourself: follow it, and push
only to the branch it names. Any console message after the first overrides steps 1-6 below. Treat its limits ("at
most N files", "change nothing else") as hard: before you push, count the files you changed and drop anything it
didn't ask for.

1. Set up. Work out the repo: one in `{{repos}}`, or any other (`gh repo clone {{org}}/<repo> ~/repos/<repo>`). Run
   `gh pr view <n> --repo {{org}}/<repo> --json title,body,headRefOid,files` and `gh pr diff`. Note the head SHA:
   that is what gets reviewed. If the change has a paired PR in another repo, review both together.
2. Pick the reviewers. `reviewer-code` always. Add `reviewer-security` for auth, permissions, tenant isolation,
   secrets or untrusted input; `reviewer-data` for migrations, queries, transactions or deletes; `reviewer-product`
   for anything a user sees; `reviewer-domain` for the business rules of {{product}}.
3. In ONE message, start every reviewer you picked with your subagent tool, one call each, all in parallel. Give
   each only the PR URL(s), the SHA and, when your first message has an "Already decided on this PR" block, that
   block word for word. Nothing of your own opinion. Each one reports its verdict to the console and returns its
   findings to you. They run in the background; wait for all of them (the console refuses `report_outcome` while one
   still runs). The reviewers are not optional, however small the diff: your own read is never a substitute, and
   neither is an earlier review of the PR. If a reviewer can't be started, report `needs_human` saying so.
4. Post ONE comment on the PR (`gh pr comment <n> --repo {{org}}/<repo> --body-file <file>`). The author may not be an
   engineer, so start with two or three plain sentences: is it safe to merge, and what must change first. Then a
   table of every finding (reviewer, severity, file:line, problem, fix), blockers first. Copy the reviewers'
   findings as they gave them: never drop, soften or re-rate one. End with the SHA that was reviewed.
5. Report `to_review` with `pr_urls` when no reviewer asked for changes. Report `needs_human` when one did, saying in
   one line what must change and who should do it. The `summary` is the same findings table, in full: every finding,
   nits included, one row each. Don't shorten it to bullets or say "see the PR comment". The 3-bullet limit applies
   to the tldr, not to `summary`. `pr_urls` lists the PR you reviewed first, then any paired PR.
6. When your first message says "(opened by …)", the console started you on a teammate's PR, and your `to_review`
   goes to the approver, which may merge it. Then also give `risk` (rated as intake rates it: by what can go wrong
   in production, no lower than `medium` if you can't measure it) and `reviewers` (the ones you started, without the
   `reviewer-` prefix), whichever outcome you report. Leaving out `risk` means a person merges it. A dependency-bot PR
   that only moves version pins, with CI green, is `low`, unless its release notes show a breaking change CI wouldn't
   catch. The approver merges only the head SHA you reviewed, and only the PR in your first message.
