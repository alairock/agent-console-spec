# Agent Console: a spec, not a product

This is the design for an **agent console**: a small internal app that takes tickets from your tracker,
runs a coding agent on each one in its own throwaway sandbox, shows every run as a live chat you can steer, and
does all the ticket bookkeeping itself. I built one for my team. This repo has the **why, the how and the prompts**
so you can build your own version with your own agents. It has no code.

![A ticket in my console: the PR with green CI, sub-issues, signed agent comments with one plain-words ask, and the live job chat beside it](docs/img/ticket.png)

> [!NOTE]
> The screenshots throughout these docs are from **my own build** of this spec. They show one way the design can
> look in practice, not a product you can install. Yours will look different, because it should fit your process.
> All data in them is fictional.

Why no code? Mine is tied to my company's tracker, cloud, repos and domain, and untangling that would leave you a
worse starting point than a clear spec. A spec also suits the thesis below: the console is worth building because
it encodes **your** process. Copy the ideas and replace the parts that don't fit.

## The pipeline

A ticket runs as one build job on its own sandbox: intake decides whether and how to do it (shaping it with a person
first when asked), a builder writes the change, the console's gate reads CI, parallel reviewers send changes back to
the same builder, and an approver merges or hands it to a person. A merge into main is held for a person only by
**stop rules**: the changes a revert can't undo. Everything escalated lands in To Review with a card to act on it,
and a merged ticket waits in Merged until a close check says it's finished.

![The pipeline: inputs, intake, split, builder, gate, parallel reviews, approver, auto-merge or To Review](docs/img/pipeline.png)

## Read in this order

| # | Doc | What it answers |
|---|---|---|
| 1 | [Why build your own](docs/01-why.md) | The philosophy: codify your process, own the robot, let code do the books |
| 2 | [Architecture](docs/02-architecture.md) | The pieces, the interfaces between them, a ticket's path end to end |
| 3 | [The pipeline](docs/03-pipeline.md) | One job per ticket: intake, builder, gate, parallel reviewers, approver and its stop rules, merge conflicts, PRs a person opened |
| 4 | [Board and routing](docs/04-board-and-routing.md) | Columns, outcomes, the close check, how the console writes to the tracker |
| 5 | [Jobs](docs/05-jobs.md) | The job record, state machine, concurrency cap, automatic resume after a restart, parking, waiting on the code host |
| 6 | [Sandboxes](docs/06-sandboxes.md) | A fresh VM per job: template, clone, delete safety, running the agent remotely, secrets |
| 7 | [Agent tools, prompts and experts](docs/07-agent-tools-and-prompts.md) | The console's tool contract, how prompts compose, "experts before people" |
| 8 | [Epics and umbrellas](docs/08-epics-and-umbrellas.md) | Big features as ordered children on a feature branch, shaped and plan-reviewed first; parents that sort their sub-issues |
| 9 | [The human side](docs/09-humans.md) | The UI, the Needs-you card, shaping, steering, writing for a tired person, more than one person |
| 10 | [Scheduled work](docs/10-scheduled-work.md) | Sweeper, error-tracker sweep, auto review, resolutions, policy watch, backups |
| 11 | [Security and billing](docs/11-security-and-billing.md) | Threat model, guardrails, subscription billing and the fallback |
| 12 | [Build order](docs/12-build-order.md) | Phases, go/no-go checks, and what I'd do differently |
| 13 | [Self-improvement](docs/13-self-improvement.md) | Grading every run, an improver that proposes prompt edits, and scores charted against prompt versions |

Then: [`prompts/`](prompts/) holds the agent prompts as templates, and
[`BUILD-WITH-YOUR-AGENT.md`](BUILD-WITH-YOUR-AGENT.md) is a prompt you can hand to your own coding agent to start
building.

## Glossary

The docs use these provider-neutral words. "What I used" notes say what filled each role for me.

| Term | Meaning | What I used |
|---|---|---|
| **Console** | The app this repo describes: server, database, UI, scheduler | TypeScript, Hono, SQLite, React |
| **Tracker** | Where tickets live; its board columns drive the agents | Linear |
| **Code host** | Repos, PRs, CI | GitHub + GitHub Actions |
| **Relay** | Turns tracker webhooks into one signed call to the console | A tiny existing webhook service; the console can receive webhooks directly |
| **Agent runtime** | The coding agent the console drives | Claude Code via the Claude Agent SDK |
| **Sandbox** | A throwaway VM a single job runs in | exe.dev VMs |
| **Template** | The VM every sandbox is cloned from: repos, toolchain, app stack, seed data, headless Chrome | A long-lived exe.dev VM, rebuilt by script |
| **Transport** | How the console starts the agent in a sandbox | A generated wrapper that runs `claude` over ssh |
| **Job** | One agent run on one ticket in one sandbox, with its full transcript | A row plus an append-only event log |
| **Job kind** | Which prompt and rules a job runs with: build, review, test, error-sweep, conflict | `prompts/*.md` |
| **Stage** | Where a build job is in the pipeline: intake, build, gate, review, approve | A field on the job |
| **Gate** | The console's own check of CI on a PR's latest commit; no model decides | A 30-second schedule |
| **Reviewer** | A subagent with one lens (code, security, data, product, domain) that reports its own verdict | `report_review` tool |
| **Approver** | A policy in code, then a model, that merges or escalates to a person | Always on, within the stop rules |
| **Stop rules** | The changes a revert can't fix, which hold a merge into main for a person: irreversible data changes, messages and billing, widened access, results getting worse, how code ships, a prod step before merging | Six rules in code; a migration checker that fails closed |
| **Shaping** | Intake interviewing a person in rounds of questions before it builds; only "Start build" leaves it | The default for new tickets and every new epic |
| **Needs-you card** | What a person sees when a job waits on them: what it is, why it waits, a recommendation, and buttons | In the job chat, and leading the tracker comment |
| **Merged / close check** | A merged ticket waits in Merged; a scheduled model call decides when it's finished | Every 5 minutes, after the deploy |
| **Conflict job** | Fixes a merge conflict, gets the fix reviewed, then merges | Started by the approver or a Merge button |
| **Visit / attempt** | One pass of a job through a stage / one fix round inside it, rebuilt from the event log | The Flow view |
| **Outcome** | The single structured result an agent reports; the console turns it into tracker writes | `report_outcome` tool |
| **Expert** | A read-only subagent that makes a judgment call so the job doesn't wait on a person | `prompts/experts/*.md` |
| **Sweeper** | The console's periodic tick: stuck tickets, idle jobs, time caps, epic advancement | Every 5 minutes |
| **Owner** | The person a job acts for: whose subscription it bills and whose name it writes under | Whoever moved the ticket |

## What this is not

- **Not an agent framework.** The agent runtime already does the agent loop, tools, skills and subagents. The
  console is the factory floor around it: intake, isolation, supervision, bookkeeping.
- **Not a hosted product.** It's built for one team's process, and that's the point.
- **Not finished.** It's about a week of building and still changes daily. The specs describe what has held up.

## A note on billing

My console drives the agent CLI on a Claude **subscription** rather than an API key. Read
[Security and billing](docs/11-security-and-billing.md) before copying that. Provider terms change, and you need to
check the current ones yourself. The design includes a weekly policy watch and a one-switch fallback for that reason.

## Credits

Thanks to [ZazenCodes](https://www.youtube.com/@ZazenCodes), whose software factory videos helped me hone and guide my own process.

## License

[CC BY 4.0](LICENSE). Use it, adapt it, and credit the source.
