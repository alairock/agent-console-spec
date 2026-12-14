# 3. The pipeline

A ticket runs as **one build job** on its own sandbox. The job moves through stages: intake, builder, gate, reviews
and approver. Intake and the builder are two agents, one after the other on the same sandbox. Work that fails a stage
goes back to the same builder, which still has its context. Work that needs a
person lands in To Review or Needs Human with one clear ask.

![The pipeline: inputs, intake, split, builder, gate, parallel reviews, approver, auto-merge or To Review](img/pipeline.png)

<sub>The design whiteboard. Green is an agent job on its own sandbox, orange is you, grey is a trigger or the console's
own code. It names the tools from my build: read Linear as the tracker, Sentry as the error tracker, and Insurance as
the domain reviewer.</sub>

The gate, the parallel reviewers and the approver come from the software factory
[ZazenCodes](https://www.youtube.com/@ZazenCodes) builds; watching it helped me hone and guide my own process.

## Why

- **Deciding and building are separate agents.** Intake investigates and decides; it can't edit code. The builder
  starts fresh from intake's brief, without intake's dead ends in its context.
- **One builder keeps the context.** The builder that wrote the change fixes red CI and review findings itself.
  Nobody hands off what it already knows.
- **Code decides what passed.** The console reads CI on the PR's latest commit. A script can't skip a check or
  misread it.
- **Problems come back early.** Reviewers run after every green gate, while the builder still has the context.
- **People spend their time where it matters.** Work a revert can fix merges on its own. A person gets only what a
  revert can't undo, with every review and the approver's reason attached.

## Stages

| Stage | Who decides | Does | Leaves to |
|---|---|---|---|
| **Intake** | the intake agent | Is it worth doing? What's the scope? Rates risk low / medium / high by what could go wrong in production, and picks the reviewers. Asks experts before people. Reads only. May first shape the ticket with a person | builder (`report_outcome build` with a brief), a split, a shaping round, or Needs Human |
| **Builder** | the builder agent, a fresh session | Writes the spec into the PR, a failing test first, then the fix. Starts the app and drives a browser when the change needs it | gate (`report_outcome to_review`) |
| **Gate** | the console | Reads CI on each PR's latest commit | reviews (green) or back to the builder (red) |
| **Reviews** | reviewer subagents | One lens each, in parallel; each reports its own verdict | approver (all pass) or back to the builder |
| **Approver** | the console's policy, then a model | Merge or escalate | Merged or To Review |

Every stage change is a `stage` event on the job, `{from, to, why}`, so the chat and the audit trail show where the
ticket is and how it got there.

## Intake

Intake investigates before anything else: the ticket, its comments and screenshots, linked tickets and threads, the
code end to end, and the data when the bug lives in data. Then it applies the **first** rule that matches:

1. **Unclear, or it needs a product, domain or schema decision:** ask the matching expert. Whether to do the work at
   all, and security or permission choices, are expert questions too. If the expert says escalate, the question goes
   to a person as a shaping round (see [Shaping](#shaping)), never as a decision no expert saw.
2. **Not worth doing, or a duplicate:** report `needs_human` and say why.
3. **A parent with open sub-issues:** sort them (see [Splitting](#splitting)).
4. **Too big for one PR:** report `plan_review` with one sub-issue per PR.
5. **Otherwise:** rate the risk, pick the reviewers, and report `build` with a brief: what to change and why, where,
   the acceptance checks, and what the experts decided ([`prompts/intake.md`](../prompts/intake.md)).

Before it reports, intake lists every choice it made that the ticket or the code didn't force, and sends each to the
expert that owns that area. It rates risk by what can go wrong in production, measured on a production snapshot
where it can; risk it can't measure is at least medium. Risky work adds the matching reviewers. The risk rating is
information for the approver, not a hold: what holds a merge is the [stop rules](#the-approver).

## Shaping

A ticket marked **Shape first** doesn't go straight to a build. Intake interviews a person in **rounds**: it works
out the open decisions, asks every one it can ask now with its recommended answer, and waits. Each answer can open
the next round. When nothing is left, it proposes a rewritten ticket with a `Decisions` section. Only a person's
**Start build** leaves shaping; until then a `build` report is refused. While it waits, the job parks: the sandbox
goes away and the session is kept.

New tickets are shaped by default, and a ticket that turns into an epic is always shaped before its plan. In
standard mode the experts decide instead and nothing waits. [`prompts/shaping.md`](../prompts/shaping.md) is the
add-on intake gets in shaping mode.

## Builder

On `build`, the console posts the brief on the ticket, moves the stage to `build`, ends intake's session and starts
the builder as a new session on the same sandbox ([`prompts/builder.md`](../prompts/builder.md)). Its first message is
the ticket plus the brief. Intake and the builder are sessions, not subagents of one orchestrator, because a subagent
can't start subagents of its own: both need the experts, and the builder needs the reviewers.

- It can raise intake's risk and add reviewers. It can't drop a reviewer. It can lower the risk only with measured
  evidence (`risk_evidence`); the console records the lowered rating and its evidence, and the approver checks it.
  Without evidence, intake's rating stands.

- It opens the PR first, then writes a short spec at the top: the problem, the approach, and how it proves the fix.
- It writes a failing test before any other edit, then the fix.
- It starts the app and drives a headless browser when the bug is visual or the fix needs the running app. A ticket
  queued in the second agent column (Agent Lab in my build) starts with the app already up.
- It runs a quick format and lint before pushing. That saves a CI round trip; the full suites belong to CI.
- It pushes and reports `to_review` with its PRs, the risk rating and the reviewers it wants. When the change touches
  the rules that decide a record's status, it also reports how many records get worse on a production snapshot
  (`records_worse`, null when it couldn't measure). Commands a person must run in production go in `prod_step`, marked
  `before_merge` or `after_merge`. The run stays up, the turn ends, and the gate takes over.

A builder that can't make the fix work reports `attempt_failed` and starts a fresh attempt. After three, the ticket
goes to Needs Human with every attempt summarized.

## The gate

CI already runs format, lint and the test suites. The gate doesn't repeat them. It decides **who says they passed**:
the console, not a model.

- The console polls CI on each PR's latest commit. A new commit re-arms it.
- **Red:** it hands the builder the failing jobs' log tails (the `gate-red` message) and the job goes back to stage `build`. The builder fixes,
  pushes, and the gate runs again.
- **Green:** reviews start.
- **Stops:** 5 red rounds, CI not finished within 90 minutes, or a PR merged or closed under it. Each sends the ticket
  to Needs Human with a comment saying which.

## Reviews

Each reviewer is a subagent with one lens and a fresh context ([`prompts/reviewers/`](../prompts/reviewers/)).
The console starts them with its `review-start` message, and sends findings back with `review-changes`
([`prompts/messages/`](../prompts/messages/)). They run in parallel inside the builder's job, and
each calls `report_review` with its own verdict. The builder can't report a verdict for them.

| Lens | Runs when |
|---|---|
| **Code** | every change |
| **Security** | auth, permissions, billing, secrets |
| **Data** | migrations, production data |
| **Product / UX** | UI changes, with screenshots |
| **Domain** | the rules your business depends on |

The lenses are code, plus the ones intake picked, plus any the changed paths call for. A finding has a severity:
`blocker`, `should_fix` or `nit`. A verdict is **changes** exactly when a finding is `blocker` or `should_fix`.

- **All pass:** the approver runs.
- **Any changes:** the findings go back to the same builder, then through the gate again.
- **A lens that didn't report** gets one nudge, then the ticket goes to Needs Human. So does a lens still missing
  after 60 minutes.
- **3 rounds** without passing: Needs Human, with the findings.

Reviewers run in the background, so the builder's turn ends while they work. The console waits for every running
reviewer before it counts who reported.

A later round re-runs the code lens plus any lens that asked for changes or whose paths the new commits touched.
The other lenses keep their pass.

Use a strong model for the code lens. A weaker reviewer that misreads good code sends it back to the builder, and
the extra rounds cost more than the cheaper model saved. I run the narrower lenses (security, data, product) on a
cheaper model.

## Changes after a verdict

Anything that changes a job after the approver's verdict sends it through the gate, the reviews and the approver
again: a person's message, a console follow-up, another agent. Resuming a build that ended at the gate, in review or
at approve puts it back at stage `build` with its round counts kept, and clears the verdict, unless it merged. If the
builder's turn ends without a new report while a PR is still open, the console asks for one, then re-submits the
last report at the PR's current commits.

## The approver

The approver has two parts, in this order:

1. **A policy in code.** Always: auto-merge isn't paused, CI is green on the latest commit, no PR is a draft, and every
   lens passed. A PR into main is also held by any of six **stop rules**, the changes a revert can't fix:
   1. **Data a revert can't take back:** a migration that drops, rewrites or backfills. A checker reads each new
      migration and passes only what it can prove is additive (a new table, a nullable column, an index built
      without locking). Anything it can't read holds. It fails closed.
   2. **Messages and billing:** billing paths, and who gets customer messages, when, or what they ask for.
   3. **Widened access:** sign-in, session, token and permission code, a grant to a role beyond your most trusted
      staff role, and changes to which tenant's data a user can reach. Docs about these don't count.
   4. **Results getting worse:** a change to the rules that decide a record's status, when the builder's
      `records_worse` count is over a threshold or wasn't measured.
   5. **How code ships:** CI, deploy and container setup, and the console's own merge rules.
   6. **A prod step before merging:** a `prod_step` of kind `before_merge`.

   And today's merges into main are under the daily cap.
2. **A model** ([`prompts/approver.md`](../prompts/approver.md)). It sees the diff, the risk rating, every review,
   the CI result, `records_worse` and any prod steps, and answers `{decision: merge | escalate, summary, reasons}`.
   It also writes a one-line "what it is" and a recommended action for the person's card. An answer it can't read is
   escalate.

The model can only narrow the policy, never widen it. Merge happens only when both say yes. The risk rating is
information for the model, not a rule.

- **Merge:** the console merges each PR at the commit the gate checked, and moves the ticket to Merged.
- **Escalate:** the console comments on each PR with the approver's view and the policy reasons, and moves the ticket
  to To Review. The person gets a card with the reasons and buttons to act (see [The human side](09-humans.md)).

**A merge to main deploys, so auto-merge is auto-deploy.** That's why the stop rules exist: a revert fixes anything
else, so anything else can merge. A PR into a feature branch deploys nothing, so it skips the stop rules, the cap
and the deploy watch. The epic's final PR into main is where they apply. This only holds if every repo deploys from
main alone; check yours.

I started with auto-merge off everywhere and read the approver's recommendations before trusting it.
Then I replaced per-repo risk limits with the stop rules: the risk limits held too much that a revert could fix.

## Merge conflicts

When the approver says merge and the code host reports a conflict, the job doesn't end. The console hands the
conflict to the same builder once per PR commit: merge the base in, never rebase or force-push. The fix goes
through the gate, then only the code lens reviews the diff from the old commit to the new one, then the approver
decides again. A second conflict on the same commit, or a builder that gives up, goes to a person.

A person's Merge button does the same: a clean PR merges, and a conflicting one starts a `conflict` job that fixes
it and merges at the reviewed commit ([`prompts/conflict.md`](../prompts/conflict.md)).

## After merge

After an auto-merge into main the console watches the deploy checks on the merge commit for two hours. A red deploy
sends the ticket to Needs Human and pauses every auto-merge until an admin resumes it.

A merged PR doesn't close the ticket: a command may still need to run after the deploy. The ticket waits in
**Merged** until the close check ([Board and routing](04-board-and-routing.md#closing)) decides. When the ticket
reaches Done, a model posts a short Problem / Fix comment in plain words (see [Scheduled work](10-scheduled-work.md)).
New errors the deploy causes reach the daily error sweep and become tickets.

## Splitting

When intake finds a parent, or a ticket too big for one PR, it splits instead of building. Each sub-issue runs this
whole pipeline as its own build job on its own sandbox. The console starts each one as it becomes ready.

- **Umbrella:** the sub-issues are independent. Intake sorts each one to an agent or a person, and the agent ones all
  start at once, up to the concurrency cap, each with its own PR to main.
- **Epic:** the sub-issues are parts of one feature. Intake shapes the epic first, a plan-reviewer agent checks the
  plan ([`prompts/plan-reviewer.md`](../prompts/plan-reviewer.md)), and a person approves it. Then they run one at a
  time, in order, on a feature branch, each starting after the last one merges into it. Their PRs merge themselves.
  A final job checks the whole feature with the app up, and its PR to main goes through the gate, the reviews and
  the approver like any other.
- **Nesting:** a sub-issue with its own sub-issues splits again when it reaches intake. A depth cap should stop a bad
  split from multiplying jobs. *Not in my build yet.*

Whether siblings run in parallel or in order is a property of their parent: one feature, or a bundle of unrelated
tasks. [Epics and umbrellas](08-epics-and-umbrellas.md) has the contract.

## PRs a person opened

A PR a person opened skips intake and the builder. Once its CI is green on the latest commit, it gets the same
reviewers in a `review` job ([`prompts/review.md`](../prompts/review.md)), and one comment with their findings, led
by a plain-language summary. The review rates the risk and then reaches the same approver, so it can merge on its
own. Two more holds apply: new commits since the review, and a paired PR that has to merge with it.

When the findings are small and low-risk, the console makes the fixes itself, within strict size limits, and has
them reviewed at the new commit. New commits after a finished review start one re-review at the newest green commit,
and decisions people already made carry forward. A dependency bot's PR that only changes version pins skips the CI
setup hold. See [Scheduled work](10-scheduled-work.md#pr-sync-and-intake-review).

## Settings to choose

These are yours to set. Mine are in the right column.

| Setting | Choose | Mine |
|---|---|---|
| **Pause** | one switch that stops every auto-merge; a red deploy sets it | off; an admin resumes after a red deploy |
| **Stop rules** | the changes a revert can't fix, held for a person on PRs into main | the six above |
| **Results threshold** | how many records may get worse before a rule change holds | 10 |
| **Daily cap** | auto-merges into main per day across all repos | 30 |
| **Gate** | red rounds, and how long CI may run | 5 rounds, 90 minutes |
| **Review rounds** | rounds of changes before a person | 3 |
| **Fix attempts** | fresh attempts before a person | 3 |
| **Split depth** | how many levels a split may nest | 2 |
| **Epic children** | whether the approver may merge them into the feature branch, or a person merges each | they merge themselves; the final PR to main faces the stop rules |
| **Person-opened PRs** | reviewers only, or reviewers and the approver | reviewers and the approver |
| **Deploy watch** | how long to watch after an auto-merge, and which checks count | 2 hours on the deploy checks |

Only admins change these, on a settings page.

## Contract

```ts
report_review({
  lens: 'code' | 'security' | 'data' | 'product' | 'domain',
  verdict: 'pass' | 'changes',
  summary: string,
  findings: { severity: 'blocker' | 'should_fix' | 'nit', where: string, what: string }[],
})
```

- Refused outside stage `review`. Stored on the job and as a `review` event.
- The console sets `verdict = changes` exactly when a finding is `blocker` or `should_fix`, whatever the reviewer
  wrote.

The job record carries `stage` (`intake` | `build` | `gate` | `review` | `approve`), `intake` (intake's brief, risk
and reviewers), `rounds` (`{gate, review}`) and
`gate` (the PRs and their commits, the lenses, the reviews, and the deploy watch). See [Jobs](05-jobs.md).

## Acceptance checks

- Intake can't edit files. It can report `build`, `plan_review` or `needs_human`; anything else is refused back to it.
- Intake's `build` posts the brief, moves the stage to `build`, and starts a new builder session on the same sandbox:
  no new sandbox, no second "job started" comment, and the ticket stays In Progress.
- The builder can report `to_review`, `needs_human` or `attempt_failed`. Its reviewers always include intake's. A
  risk below intake's without `risk_evidence` is refused, and intake's stands.
- In shaping mode, `build` is refused until a person presses Start build.
- A builder that reports `to_review` moves to stage `gate` and stays running.
- Red CI on the latest commit hands the builder the failing log. A new push re-arms the gate. Five reds end in
  Needs Human.
- Green CI starts reviews with the code lens plus intake's picks. A lens that never reports gets one nudge, then
  Needs Human.
- A reviewer's `should_fix` finding sends the work back to the builder, then through the gate again. Three rounds end
  in Needs Human with the findings.
- While auto-merge is paused, no path merges.
- A high-risk change into main that touches none of the stop rules merges when the model says merge, and the ticket
  goes to Merged.
- A migration that drops a column escalates even when the model says merge. So does one the checker can't read.
- A PR into a feature branch with a migration and a sign-in change merges once CI and the reviews pass.
- A PR judged against a feature branch and then retargeted to main can't be merged from the card; it goes through the
  gate, the reviews and the approver again.
- A `before_merge` prod step holds a PR into main.
- The merge past the daily cap escalates.
- A red deploy after an auto-merge sends the ticket to Needs Human and pauses every auto-merge.
- A message to a build after its verdict sends it through the gate, the reviews and the approver again.
- A merge conflict gets one fix round; a second conflict on the same commit goes to a person.
- `report_review` called during stage `build` is refused.
