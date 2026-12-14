# 9. The human side

The console is where people watch, steer and decide. Agents do the work. The UI's job is to make the few moments
a person is needed fast and obvious.

## Why

- **Steerable beats observable.** A batch job you can only read afterwards wastes the moments where one sentence
  from you ("it's the other endpoint") saves an hour. Every job is a live chat.
- **People read the top and stop.** Reports, comments and chat replies lead with the answer in plain words and
  ask for at most one decision.
- **Some days you orchestrate, some days you watch.** On some days twenty jobs run and you only see outcomes.
  On others you sit on one job and watch every step. The UI supports both: a board for the first, a dense chat for
  the second.

## Screens

```mermaid
flowchart LR
  SB[Sidebar<br/>sections by tracker state,<br/>PR cards, family filter] --> TP
  B[Board<br/>tracker columns, filters,<br/>Mine / Everyone] --> TP[Ticket page<br/>tabs: Flow, Pull requests,<br/>Description, Comments, Related]
  TP --> CH[Job chat<br/>stream, steer, stop, approve,<br/>answer, end, Needs-you card]
  NJ[New ticket<br/>files a ticket, starts a job] --> CH
  J[Jobs list<br/>labelled by what each run did] --> CH
  U[Usage<br/>tokens, limits, cost, by person]
  S[Schedules<br/>every recurring job: pause, run now]
  ST[Settings<br/>connect accounts]
```

| Screen | What matters |
|---|---|
| **Board** | Your tracker's columns, served from the API (search and filters run server side). Snooze hides a ticket until a time. A card that is shaping shows "Shaping · round N". |
| **Sidebar** | Always beside the page. See [The sidebar](#the-sidebar). |
| **Ticket page** | A header with the ticket's state and its Start button, then tabs (below). A banner "Needs you: <first sentence>" with Go to card when a job on it waits on a person. |
| **New ticket** | See [Starting work](#starting-work). |
| **Job chat** | See below. |
| **Jobs list** | One row per run, labelled by what it *did* ("opened PR", "asked a question"), not by the column it set. |
| **Usage** | Tokens per job, subscription limit windows per account, sandbox cost, per person. The billing proof (`apiKeySource`) per job. |
| **Schedules** | Every recurring job with cadence, last result and next run. Pause, resume and run now. |
| **Production access** | Every production read an agent asked for: the query or ids, the reason, who approved or denied it, the result. See [Production tools need a person](07-agent-tools-and-prompts.md#production-tools-need-a-person). |
| **Self-improvement** | Scores per job kind over time with a marker at each prompt version, the proposals inbox, grader runs and failure themes. See [Self-improvement](13-self-improvement.md). |
| **Settings** | Each person connects their own accounts. See [More than one person](#more-than-one-person). Admins set the pipeline: the daily merge cap, and the list of what stops an auto-merge (see [Settings to choose](03-pipeline.md#settings-to-choose)). Auto-merge is always on; a red deploy pauses all of it until an admin resumes it. |

### The ticket page

Tabs keep a long ticket readable. A tab with nothing in it is hidden. The page opens on Flow when the ticket has runs,
else on Description, and the open tab lives in the URL.

| Tab | What's in it |
|---|---|
| **Flow** | The Flow graph of the chosen job (a run picker switches jobs). One row per attempt through Intake, Build, Gate, Review and Approve, with arrows back where a stage sent the work back and a short reason on each. Reviewer lenses show as their own chips, and the live visit is marked. Clicking a chip opens that visit's part of the chat in a drawer beside the page (a tab on a phone). On a parent it is the [fan-out](08-epics-and-umbrellas.md#on-the-parent-ticket-the-fan-out) instead. |
| **Pull requests** | Each PR with CI and deploy status, review and merge. |
| **Description** | The ticket text. |
| **Comments** | Agent comments colored by speaker and linked to their job. A comment box whose send menu can also message the ticket's live agent or start a build job. |
| **Related** | Parent, siblings, and tickets this one blocks or is blocked by. |

A **visit** is one unbroken stretch of a job in one stage ("Gate 3"). An **attempt** is one pass from build until the
work is sent back or approved. The graph shows both, so "it failed review twice, then passed" is one glance.

The Start button starts a standard build (intake, then builder). Its menu also has "Start with the app running" and
Shape first.

### The sidebar

Rows are grouped by the ticket's **tracker state**, never by the job's internal phase, so a row moves only at a real
handoff. Top to bottom, empty sections hidden:

| Section | Rows |
|---|---|
| Needs you | Your review, Plan Review, Needs Human, an agent's open question or shaping round, and any closed ticket whose agent or sandbox is still running ("end it") |
| Agents working | A job mid-turn, or queued for a slot ("n ahead") |
| Waiting on sub-issues | A parent between turns with open children: progress bar, "x of y done", a chip when a child needs you |
| Shipping | Merged tickets, and Done tickets whose PRs are still deploying: Deploying, Deploy failed, Merged into the feature branch, or Awaiting close check |
| Not started | Triage and next up |
| Chats | Jobs with no ticket |

Collapsed below: Snoozed, Recently closed, and **Pull requests**: every open PR as a card with its CI, age, author and
ticket. A PR whose ticket is already closed is flagged red. A PR whose ticket has no card anywhere else is flagged
too, and PRs already on a card fade. Sub-issues are not nested under their parent; each carries a "Part of <parent>"
label, and clicking it filters the sidebar to that family. In To Review and Needs Human, a card's grey line is the
first sentence of its Needs-you recommendation.

## The job chat

![The start of a job chat: the ticket as the first message, provisioning, step summaries and expert calls](img/job-chat-start.png)

<sub>A chat from the start: the ticket, provisioning folded into one card, plain-language step summaries, two expert calls in parallel. Real UI, fictional data.</sub>

Contract for what a person can do to a job:

| Action | Allowed in | Effect |
|---|---|---|
| **Send** a message | running, waiting_input, and terminal or parked jobs with a session | Mid-run: delivered into the stream. Idle: starts the next turn. Ended: resumes the session (parked: on a fresh sandbox). Resuming a build that was already approved puts it back at build: the agent may push commits nobody checked, so its PRs go through gate, review and approval again before it ends |
| **Stop** | running | Interrupts the current turn; the job goes to waiting_input. "Continue" is just the next message |
| **Approve / Deny** | a pending permission request | Answers the runtime's permission callback and records who answered. A production tool shows a red badge, can be edited before approving, and is never "always allow" (recommended; not in my build yet, see [Production tools need a person](07-agent-tools-and-prompts.md#production-tools-need-a-person)) |
| **Answer** | a pending question from the agent | A form built from the question's options |
| **End** | any live job | If the job already reported an outcome (a follow-up run), the agent is first asked for a short "what changed since the outcome" note, which is posted to the ticket unless it replies `NOTHING`. Ending a job with no outcome sends the ticket to Needs Human, unless a person already merged or closed all its PRs. End really stops it: a session that keeps going (a background subagent, a scheduled wake-up) is force-closed with its processes after a 30s grace, and the chat shows "Ending…" until then |
| **Act on the Needs-you card** | a job waiting on a person | See [The Needs-you card](#the-needs-you-card) |
| **Answer a round / decide a proposal** | a shaping job | See [Shaping in the chat](#shaping-in-the-chat) |

Making a long transcript readable:

- **Step summaries.** A small, cheap model turns each run of tool calls (up to ~8 calls between the agent's messages)
  into one or two plain sentences. The chat shows the summary and expands it to the calls. Only generate these for
  jobs someone opens.
- **Fold noisy output.** Long scripts (stack start, snapshot load) fold into one line with duration and line count.
- **Header:** work time (provisioning + running across all turns), job kind, the pipeline stage, the repos touched,
  and a "waiting on you · 12m" line when it's your turn.
- **Lab app card.** `start_app` gets its own card with its steps and a link to the running app.
- **Pipeline events** show inline: each stage change with its reason, the gate's red log, and each reviewer's verdict
  as a card with its findings.
- **"What's running?"** The runtime reports that a tool is running, not its output. A peek button runs `ps` in the
  sandbox and shows the process tree under the tool call.
- **Screenshots** show as thumbnails under the tool call that took them.

### The Needs-you card

When a job waits on a person, one card is pinned at the bottom of its chat, above the message box. It has three
parts, in plain words: **What it is**, **Why it's waiting**, and **My recommendation** (the action in bold, then why).
The buttons depend on why it waits. The recommended one is filled and comes first.

| Why it waits | Buttons |
|---|---|
| The approver says the PR is safe, but policy held it | Merge · Send back · Hold · Close |
| The approver isn't sure | Merge anyway · Send back · Hold · Close |
| The job failed | Retry · Hold · Close |
| Red CI, reviews stuck, or the builder gave up | Retry · Send back · Hold · Close |
| A merge conflict | Fix conflict · Hold |
| Merged, but production commands are left (shown in a code block) | Mark done · Hold |
| A red deploy paused all auto-merge | Resume auto-merge (admins only) · Hold |
| A shaping round or proposal | That round's answer form, or the proposal's buttons (below) |

- **The message box is the note.** Send back needs one and delivers it to the agent; the other buttons take one if
  you wrote it. The note is recorded with your choice.
- **Merge into main and Close need two clicks.** The button turns red and reads "Confirm merge into main" or "Confirm
  close" for a few seconds.
- **A card goes stale.** If the PR's head moved since the approver judged it, the buttons are disabled ("The PR changed
  after this card was written") while the console checks the new commit. A merge also refuses if the head moved under
  it, or if a PR the approver judged against a feature branch now targets main: that one goes back through CI, review
  and approval.
- **Clicks run as the person** who clicked, inside the job's lock, and each is recorded in the chat as "<name>: <choice>
  · <note>" before anything happens. Any console member may act; only Resume auto-merge needs an admin.
- **The same card leads the tracker comment.** When a job goes to Needs Human, or to To Review with a verdict, its
  comment opens with a quoted "Needs you" block: the three parts, any production commands, the options, and a link
  straight to the card. The old comment follows under a rule. So a person reading the tracker on a phone sees the
  same decision with the same words.

### Shaping in the chat

Shaping is intake interviewing a person before anything is built (see [The pipeline](03-pipeline.md)). The chat
shows it as cards above the message box:

- **A round**: numbered questions, each with the agent's recommended answer and a field to change it. Buttons: Accept
  all recommended, or Send answers. The chat line reads "Round N · M questions: answer on the card below".
- **A proposal**: the whole new ticket description with its Decisions section. Buttons: **Start build**, the only way
  into the build, which writes it to the ticket and starts the builder; or **Keep shaping**, which re-reads the ticket
  and asks another round.

Between rounds the job parks and frees its sandbox, with no time limit, and shows in Needs you. Only the job's owner or
an admin can answer.

## Starting work

**New ticket** (the sidebar's new-job form) files a ticket for the chat (title from the prompt's first line, assigned to whoever started it) and
ties the chat to it, so its outcome moves the ticket and it shows on the ticket page. If the tracker refuses, the
chat still starts, without a ticket, and says why. The form takes:

- the prompt, typed or **dictated** (a microphone button records a clip and a speech service turns it into text);
- **screenshots**, by button, paste or drop, which the agent sees with the prompt;
- priority and project for the ticket;
- **Shape it first**, ticked by default: the ticket gets the Shape first label and intake interviews you before it
  builds. Untick it for a ticket that already says what to build.

On an existing ticket, Start runs the standard pipeline, and Shape first is in its menu.

## Writing for a tired person

This rule goes in every prompt (see [`prompts/common.md`](../prompts/common.md)) and the console's comment format
enforces it:

```mermaid
flowchart TB
  T["tldr: 1–2 plain sentences.<br/>The result and what it means."] --> A["ask (optional): ONE yes/no question,<br/>with a recommendation and its cost or risk"]
  A --> D["Details (folded): evidence, what ran,<br/>numbers, what couldn't be checked"]
  D --> X["Decided by experts: question → decision · expert · confidence"]
```

Good tldr: *"The spot check passed: the new flags changed nothing on the one document I tried."*
Bad tldr: *"Ran `scripts/check.sh --flags=a,b` against doc 4821; diff empty (see below)."*

Good ask: *"Can I run the same check with the flags off (about $0.50) to compare? I recommend yes."*
If an agent has several questions, it asks the one that unblocks it and holds the rest.

The same rules cover chat replies, plan-review notes, the approver's reasons and the Needs-you card. Write the way
you'd say it out loud to a coworker:

- Say each thing once, in everyday words. Name things by what a user sees, not by code, files, functions or internal
  roles.
- No file paths, line numbers, function names or PR numbers in a chat reply or tldr unless asked. Leave out how you
  know (tests, reviewers, what ran); that goes in the details.
- At most three bullets, each one short sentence, none nested.
- Answer first, detail only when asked. If the person asks you to simplify, every later reply stays at that level.

The prompt carries one before/after pair, because an example moves agents more than a rule does. Too complicated:
*"The equivalence now lives only in scoring, not in what we record."* Right: *"Old records saved the long way now
fail a check they used to pass. The fix is filed, waiting on a decision."*

Before reporting, every agent re-reads its draft as a skeptical reviewer. Every "I didn't check X" that is within
reach gets checked. Every claim needs evidence (file:line, a query, a link). Every question left must be one an
expert said to escalate. Every tool call that failed or was denied is named, with what the agent did instead. The
report describes the final state of the work, not an earlier attempt it moved past.

## Comments name their speaker

![A ticket page with agent comments colored and labelled by speaker](img/ticket.png)

<sub>Signed comments render as the agent that wrote them, linked to its job. Real UI, fictional data.</sub>

The console usually writes to the tracker as one account (or as the job's owner). Without a marker, every comment
looks like a person wrote it. So every console-written comment ends with a signature line:

- `— Agent Console · <kind> job [<id>](<link>)` for the console's own bookkeeping
- `— Build agent · job [...]`, `— Sort agent · job [...]`, `— Review agent · ...` for an agent's own words

The UI strips the line, renders the comment with an agent author and a job link, and colors it by speaker. Agents
reading a ticket see `<name> (an agent, not a person)`.

When a ticket is Done and all its PRs are merged, a model writes a short **Problem / Fix** comment in plain words for
people who don't read code.

## More than one person

```mermaid
flowchart LR
  subgraph Person
    S[Settings]
  end
  S -- "agent CLI token" --> DB[(console DB)]
  S -- "tracker / code host / chat tokens" --> PX[Credential proxy<br/>one integration per person]
  JOB[Their jobs] -->|bill to| DB
  JOB -->|write as| PX
  CLICK[Their clicks: moves, comments,<br/>reviews, merges] --> PX
```

- **Every job has an owner:** whoever started it in the UI, whoever moved the ticket (read from the tracker's
  history when the move happened outside the console), or the epic/umbrella parent's owner.
- **The owner pays and the owner signs.** The job runs on the owner's agent subscription token. Their tracker
  moves and comments, PR reviews and merges go out under their own accounts. Limits are shown per account.
- **The setup gate.** A teammate who hasn't connected everything sees only a setup page with step-by-step
  instructions (and a prompt they can hand to their own agent to help). The API refuses everything else for them, and
  their tracker-started jobs wait in the queue with a note instead of failing or running on someone else's plan.
- **Admins** fall back to the console's own credentials until they connect their own. Ownerless work (a webhook from
  an unknown mover) runs on the console's setup.

**What I used:** the sandbox provider's login proxy put a verified email header on every request, so the console
needed no auth code of its own: an allowlist of emails, plus an admin list.

## Acceptance checks

- A message sent while the agent is mid-tool changes what it does next.
- Stop, then "continue", resumes the same session with nothing lost.
- A permission request shows in the UI within a second, and approving it unblocks the run.
- A follow-up run's End posts a "Follow-up after the outcome" comment, and the ticket stays where the outcome put it.
  The exception: a build that had reached the gate with a PR still open goes through gate, review and approval again,
  and the ticket goes where that new verdict puts it.
- End on a session with a background subagent still running reaches `done` within the grace period, with no agent
  process left on the sandbox.
- A job waiting on a person shows one Needs-you card, and its tracker comment opens with the same three parts.
- Merge on the card needs a confirm click. After a new commit lands on the PR, the card's buttons are disabled until
  the approver has judged the new head.
- Send back with an empty message box is refused.
- New ticket with Shape it first files a labelled ticket and starts an intake that asks a round before building.
- A teammate with no connections can't start or see jobs, and their tracker-started job waits in `queued`.
- Every comment the console writes has a signature line, and the UI shows it as an agent comment.
