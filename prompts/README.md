# Prompts

These are the system prompts my console gives its agents, rewritten as templates. They hold most of the value in
this repo, because each one is the process for its job kind written down. Change them to fit your own process.

## How a job's prompt is built

The console builds each job's system prompt from parts. It never asks the agent to pick its own rules.

```mermaid
flowchart TB
  C[common.md<br/>hard rules, CI, tracker/chat reading,<br/>experts, self-check, writing rules, how to finish]
  K{Job kind}
  C --> P[System prompt]
  K -->|build: intake| IN[intake.md]
  K -->|build: after intake's handoff| B[builder.md]
  K -->|build on a parent| U[umbrella.md<br/>in place of intake.md]
  K -->|review| R[review.md]
  K -->|conflict| CF[conflict.md]
  K -->|test| TE[test.md]
  K -->|error sweep| E[error-sweep.md]
  K -->|grader| GR["grader.md<br/>+ graders/*.md for the kind"]
  K -->|improver| IM[improver.md]
  IN & B & U & R & CF & TE & E & GR & IM --> P
  A{Add-ons} -->|intake, not an umbrella<br/>or an epic's final job| SH[shaping.md]
  A -->|ticket is an epic child| EC[epic-child.md]
  A -->|build job is an epic's final check| EF[epic-final.md]
  SH & EC & EF --> P
  P --> J[Agent job]
  X[experts/*.md + experts/common.md] -->|registered as subagents| J
  RV[reviewers/*.md + reviewers/common.md] -->|registered as subagents| J
  PR[plan-reviewer.md] -->|registered as a subagent of intake| J
  F[First message:<br/>ticket, comments, links, sub-issues] --> J
  M[messages/*.md<br/>intake-brief, gate-red, review-start,<br/>review-changes, rerun-gate] -->|sent by the console mid-job| J
```

Order: `common.md`, then the kind's file, then any add-ons, then one generated line listing the repos the
sandbox can reach. `shaping.md` always rides along with intake (it has two modes, standard and shape); it decides
when a missing decision becomes a round of questions for a person instead of `needs_human`.

`plan-reviewer.md` stands alone: when intake reports a multi-PR plan, the console has intake start it, and it
approves, fixes or rejects the plan with `report_plan_review`. It doesn't get `reviewers/common.md`, whose rules are
for PRs. The first **user** message carries the ticket: title, description, comments with authors (agent
comments marked "(an agent, not a person)"), parent and sub-issues, and for an umbrella the sub-issues to sort.

The experts and reviewers are not part of the system prompt. Each `experts/<name>.md` (its own section followed by
`experts/common.md`) and each `reviewers/<lens>.md` (followed by `reviewers/common.md`) is registered with the agent
runtime as a named subagent, and the job calls it through its normal subagent tool. A builder starts reviewers only
when the console's `review-start` message names them; a review job picks them itself.

A build job is two agents in turn, each its own top-level session on the same sandbox: `intake.md`, then, once
intake reports `build`, `builder.md` in a fresh session whose first message is the ticket plus intake's brief
(`messages/intake-brief.md`). They are sessions rather than subagents of one orchestrator because a subagent can't
start subagents of its own: both need the experts, and the builder needs the reviewers.

## The pipeline's other prompts

A build job runs the [pipeline](../docs/03-pipeline.md). Three more kinds of file drive it:

| File | Who reads it | What it is |
|---|---|---|
| [`reviewers/`](reviewers/) | reviewer subagents | One lens each: `code` (every PR), `security`, `data`, `product`, `domain`. Each ends by calling `report_review`. `domain.md` is a template, like the domain expert |
| [`messages/`](messages/) | the builder | What the console sends: `intake-brief` (the builder's start), `gate-red` (CI failed, with log tails), `review-start` (CI green, start these reviewers), `review-changes` (the findings to fix), `rerun-gate` (a person messaged the job after the pipeline ended it, so it goes through CI, review and approval again). `{{slot}}`s are filled by the console |
| [`plan-reviewer.md`](plan-reviewer.md) | a subagent intake starts | Checks a multi-PR plan before it's filed: the right thing, true to the code, each sub-issue buildable alone. Approves, fixes or rejects it |
| [`approver.md`](approver.md) | a one-shot model call, not an agent | The approver's prompt. The console fills in the ticket, risk, records-made-worse count, prod steps, policy result, reviews, CI, diff and the PR's earlier comments, and reads back `{decision, summary, reasons, what_it_is, recommend}`. It runs only after the stop rules in code have passed |
| [`conflict.md`](conflict.md) | its own job kind | A person clicked Merge and the PR conflicts with its base: merge the base in, push, and run the code reviewer on the merge. The console then merges as that person |
| [`closer.md`](closer.md) | a one-shot model call, not an agent | "Can we close this ticket?" for a merged ticket once its merges are deployed: done, canceled, duplicate, human (with what's left) or wait |

## Frontmatter

| Field | Meaning |
|---|---|
| `name` | Job kind, expert or reviewer name |
| `description` | One line; for experts this is what the calling agent reads to choose one, so write it as "ask it before…" |
| `model` | Model for this kind; omit to use the runtime default. I use the strongest model for intake, the builder, the code and domain reviewers, the plan reviewer, the approver and experts, because that's where judgment lives. The security, data and product reviewers, the grader, the improver and the closer run on a cheaper model to save usage |
| `disallowedTools` | Tools removed for this kind, e.g. no file edits for a read-only sort, no browser for review |
| `system` | One-shot calls only (approver, closer): the system prompt for the call |
| `tools` | Experts, reviewers and the plan reviewer only: an allowlist. All are read-only; reviewers add `report_review`, the plan reviewer `plan_to_review` and `report_plan_review` |

## Placeholders

Fill these in from your config when the prompt is built, or replace them once by hand.

| Placeholder | Example |
|---|---|
| `{{owner}}` | The person the job acts for (whoever moved the ticket) |
| `{{admin}}` | The person who owns the console and approves anything paid or risky |
| `{{org}}` | Your code-host org |
| `{{repos}}` | The repos checked out in the sandbox, with their paths |
| `{{product}}` | One sentence on what your product is and who uses it |
| `{{base_branch}}` | An epic's feature branch, e.g. `feature/ENG-123` |
| `{{app_urls}}` | Where the app runs inside the sandbox, e.g. API `:8080`, frontend `:3000` |
| `{{shape}}` | Shaping: non-empty when a person asked for the ticket to be shaped first |
| `{{quick_checks}}` | Your fast per-repo checks (fmt, vet, lint, typecheck) |
| `{{targeted_test}}` | How to run a single named test |
| `{{risky}}` | What your team counts as risky: migrations, auth and permissions, billing, deleting data, customer-facing messages, records whose status gets worse… Rated high risk. The rating is information for the approver; the stop rules in code decide what holds a merge |
| `{{identifier}}`, `{{title}}`, `{{ticket}}`, `{{risk}}`, `{{records_worse}}`, `{{prod_steps}}`, `{{policy}}`, `{{reviews}}`, `{{ci}}`, `{{diffstat}}`, `{{diff}}`, `{{earlier}}` | Approver: filled by the console for each PR |
| `{{prs}}`, `{{subs}}`, `{{deploy}}`, `{{prod_steps}}` | Closer: filled by the console for each merged ticket |
| `{{round}}`, `{{max}}`, `{{failures}}`, `{{reviewers}}`, `{{prs}}`, `{{sha}}`, `{{findings}}`, `{{who}}` | Messages: filled by the console when it sends one |
| `{{min_failures}}` | Improver: how many failures a theme needs before it's worth a prompt edit, e.g. 3 |

## The tools these prompts mention

All are served by the console itself as an MCP server named `console`. See
[docs/07](../docs/07-agent-tools-and-prompts.md) for the full contract.

`report_outcome`, `report_review`, `report_wip`, `report_plan_review`, `plan_to_review`, `attach_screenshots`,
`tracker_issue`, `tracker_file`, `tracker_search`, `create_ticket`, `update_ticket`, `update_ticket_relations`,
`start_sub_issues`, `epic_status`, `message_ticket`, `shape_round`, `shape_ready`, `chat_search`, `chat_thread`,
`errors_list`, `error_issue`, `error_resolve`, `file_error_ticket`, `start_app`, `lab_login`, `load_snapshot`,
`fetch_prod_documents`.

Two more are recommended design, not in my build yet: `prod_query` (a read-only production query behind a person's
approval) and `propose_prompt_edit` (the improver as an agent with a tool; mine is a one-shot call that returns its
proposal as JSON).

`lab_login` returns a throwaway login for the sandbox's local app, after checking it works, and repairs it if it
doesn't. `load_snapshot`, `fetch_prod_documents` and `prod_query` reach production, so each call waits for a
person's approval.

## Graders

`grader.md` is the frame and output format. Each file in `graders/` is one rubric with a `kinds` list in its
frontmatter, and the console gives the grader the rubrics for the finished job's kind. Rubrics are versioned like
prompts, because editing one changes the scores. See [docs/13](../docs/13-self-improvement.md).
