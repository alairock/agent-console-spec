# 10. Scheduled work

Some work starts on a timer, not a ticket move. All of it goes through one registry so you can see it, pause it
and run it on demand.

## Why

- **The console keeps the books.** Stuck tickets, idle sandboxes, time caps, epic advancement and the gate are
  rules, so code enforces them on a tick. No agent is asked to remember.
- **Replace scattered automations.** Several separate scheduled agent routines (error triage, PR review
  assignment) were folded into the console as job kinds, so they get the same sandbox, tools, outcomes and chat as
  everything else.
- **One place to look.** When something didn't happen, the Schedules page says when it last ran, what it returned,
  and whether it's paused.

## The registry

![The Schedules page: each recurring job with status, last run, next run, pause and run now](img/schedules.png)

<sub>The Schedules page. Real UI, fictional data.</sub>

```mermaid
flowchart LR
  REG[Schedules registry] --> SW[Sweeper · 5 min]
  REG --> GT[Gate · 30 s]
  REG --> DW[Deploy watch · after an auto-merge]
  REG --> PR[PR sync + auto review · 5 min]
  REG --> RES[Resolutions · 5 min]
  REG --> CC[Close check · 5 min]
  REG --> ES[Error sweep · daily per project]
  REG --> SN[Prod snapshot · scheduled]
  REG --> PW[Policy watch · weekly]
  REG --> GR[Grader · on job end]
  REG --> IM[Improver · daily]
  REG --> PT[Proposal tickets · 10 min]
  OS[OS timers, read-only in UI] --> RP[Sandbox reaper · hourly]
  OS --> BK[Console backup · nightly]
```

**Contract.**

- Every recurring job registers with `{id, cadence, describe, tick()}`. The registry records the last run (time,
  trigger, result or error) and the next run.
- `POST /schedules/:id/paused {paused}` pauses or resumes. It's stored in settings so it survives restarts.
- `POST /schedules/:id/run` runs the job's own tick once now. The tick's own rules still apply ("once a day", "only
  when due"), so it may return "nothing to do". A run never overlaps one already in progress.
- A job turned off by config is listed with the reason and can't be run.
- The page also shows what each job does in plain words and the prompts it uses.
- The page shows the console's own code-host API budget above the jobs: what's left, when it resets, and calls per
  caller over the last hour. Schedules that only poll the code host (PR sync, close check, error sweep, resolutions)
  pause while that budget is under 15%, until it resets. A run stopped only by the pause is recorded as "paused until
  <time>". The gate and the sweeper never pause.

## Sweeper (every 5 minutes)

```mermaid
flowchart TD
  T([tick]) --> A{Ticket in an agent column,<br/>quiet > 10 min, no live job?}
  A -->|yes| A1[Move to Needs Human with a note]
  T --> B{Sandboxed job idle > 2h,<br/>no pending permission?}
  B -->|yes| B1[Ask agent to push WIP and call report_wip]
  B1 --> B2{Verified within 15 min?}
  B2 -->|yes| B3[Copy session, delete sandbox → parked]
  B2 -->|no| B4[needs_human, keep sandbox]
  T --> C{Epic child Done?}
  C -->|yes| C1[Start next child, or the final job]
  T --> D{Umbrella: all sub-issues closed?}
  D -->|yes| D1[Parent → Merged,<br/>for the close check]
  T --> E{Run older than 8h?}
  E -->|yes| E1[End it, delete sandbox → needs_human]
```

A long job you're chatting with isn't "stuck". The stuck rule only fires when **no job** is live for the ticket.

## The gate (every 30 seconds)

For every build job in stage `gate`, read CI on each PR's latest commit. Red hands the builder the failing log;
green starts the reviews; the caps send the ticket to Needs Human. After an auto-merge, the same loop watches the
deploy checks on the merge commit. See [The pipeline](03-pipeline.md#the-gate).

## PR sync and intake review

- Every 5 minutes, list open PRs across your repos. A PR names its ticket by ID (in its branch, title or body)
  or is attached to one in the tracker.
- Any PR with no ticket (a person's, an agent's, or a dependency bot's) gets one (To Review, or In Progress for a
  draft), so every change is on the board. A bot PR's ticket keeps only the first paragraph of its body.
- **Intake review:** a non-draft PR a person opened (say, a designer or a teammate new to the codebase) gets a
  `review` job once it has a ticket and its CI is green on the latest commit. CI is that PR's gate. The job runs the
  same reviewers a build job uses and posts one comment with their findings, led by a plain-language summary. It also
  rates the risk, so its `to_review` goes to the [approver](03-pipeline.md) under the same stop rules and daily cap as
  a build job. The approver merges only the head that was reviewed; otherwise the ticket goes to To Review with the
  reasons. A PR labelled as needing a person to finish it skips the approver and goes to Needs Human.
- **Console follow-up.** When the reviewers asked only for small, low-risk changes (no blocker, nothing above a nit
  from the security, data or domain lens, nothing in a reserved file, nothing that reads as the author's call, at most
  5 findings), the console fixes them instead of sending the PR back. An agent pushes to a staging branch, never to
  the teammate's. The console checks the change against hard limits (a few commits, a few source files and lines, no
  dependency, config or reserved files) and then fast-forwards the PR's branch, so a push made meanwhile wins. The PR
  then goes through CI, every lens and the approver again. Two rounds at most; one retry when the limits refused a
  fix. Anything else stops at To Review with why.
- **New commits.** Once every earlier review of the PR has ended and the author pushed again, the sync starts one
  more intake review at the new head, once its CI is green. A head the console reviewed or pushed itself never starts
  one. The new review gets the PR's earlier comments, so reviewers don't raise again what a person already settled.
- **Dependency bot.** A dependency bot's PR gets an intake review too, so a version bump can auto-merge under the same
  policy. The "changes the CI setup" stop rule is waived only when the PR does nothing but move version pins (pinned
  action SHAs, manifest versions within the same major, lockfiles), and only when every commit is the bot's own,
  verified by the code host. Nobody pushes fixes to the bot's branch. The bot's own cooldown (I use 7 days, monthly
  grouped updates) is the release-age control.
- A build agent's PR never gets one: its own job's gate and reviewers cover it.
- A manual Review button on a PR can start more reviews. Only a few reviews start per pass, so a batch of dependency
  bumps doesn't start a sandbox each at once.

## Close check (every 5 minutes)

A merged PR doesn't close a ticket: a script may still have to run after the deploy. So a merge moves the ticket to
**Merged**, not Done. Every 5 minutes the close check takes each Merged ticket whose PRs are all merged or closed and
whose merges are deployed, and asks a model "can we close this ticket?" ([`closer.md`](../prompts/closer.md)) with the
whole ticket, its PRs, sub-issues and deploy state.

- `done`, `canceled` or `duplicate`: comment, and move the ticket there.
- `human`: Needs Human, with a comment naming what's left. A person moves it to Done once it's done.
- `wait`, or an answer it can't read: nothing. It asks again only when the ticket or its PRs change.

A builder names commands a person must run in production in its outcome (`prod_step`). Once the deploy is out, a
ticket with after-merge commands goes straight to Needs Human with them, without asking the model. An epic child
merged into its feature branch goes straight to Done. A person moving a ticket to Done themselves is final.

## Error-tracker sweep

Once a day per project, a ticketless `error-sweep` job (no app stack, can't edit files):

1. Lists unresolved production issues over the last 14 days, ranked by events.
2. Drops anything assigned to a person, with a fix in flight (an open PR, or one merged in the last 3 days),
   not a code bug (extension noise, network drops, third-party outages, correct 4xx), or already fixed on main.
   "Already fixed" needs all three: the raising code was changed by a traced commit, merged at least 48h ago, and no
   events since. Only then does it resolve the issue, with the commit as the reason.
3. Reads the top 3 survivors in depth and files a ticket for each: link, counts, what happens, where it fails
   (file:line on main), suspected cause and confidence, and "fix the cause, not the symptom".
4. Each filed ticket gets a build job straight away. From there it's an ordinary ticket.

One ticket per error-tracker issue, ever. That's tracked in the console DB.

## Policy watch (weekly)

Fetch each watched page (the provider's terms for using the agent SDK with a subscription, and its legal and compliance
page), reduce it to text and hash it. A changed hash shows a banner until someone acknowledges it. See
[Security and billing](11-security-and-billing.md) for why.

## Sandbox reaper and backups

These are OS timers on the console host. The UI shows them read-only, since changing them needs root.

- **Reaper (hourly):** deletes sandboxes tagged `ephemeral` past their age limit, skipping any tagged `keep`. It's
  the safety net for crashes; the console normally deletes its own.
- **Backup (nightly):** the console DB (using SQLite's online backup), its env file and the saved sessions go to
  object storage, using keyless workload identity rather than a stored key.

## Grading and the improver

Every ended job is measured and graded, and once a day an improver reads the failures and proposes prompt edits for
a person to approve. Every 10 minutes, the proposal-tickets schedule reads the tracker state of each approved
proposal's ticket and files the proposal under Done or Closed when its ticket finishes (or back under Ticketed when
it reopens). That loop has its own doc: [Self-improvement](13-self-improvement.md).

## Acceptance checks

- Pausing a schedule survives a console restart.
- "Run now" on a once-a-day job that already ran today returns "nothing to do" and doesn't start a job.
- A ticket left in Agent Queue with no job for 10 minutes reaches Needs Human with a comment, and a ticket with a
  live, chatty 3h job does not.
- An error-tracker issue that already has a ticket is never filed again.
- A sandbox tagged `keep` survives the reaper.
- A merged ticket with an after-merge production step lands in Needs Human with the commands once its deploy is out,
  and is never closed by the close check until a person says the step ran.
- A teammate's push after an ended intake review starts exactly one new review at the new head; a console follow-up
  commit starts none.
- With the code-host budget under 15%, the PR sync records "paused" and makes no calls, and the gate still runs.
