# 2. Architecture

The console is one server process with a SQLite database and a web UI. It sits between your tracker, your
sandboxes and the agent runtime, and it owns nothing those systems already own.

## The pieces

```mermaid
flowchart TB
  subgraph Browser
    UI[Web UI<br/>Board · Jobs · Ticket pages · Usage · Schedules · Settings]
  end
  subgraph CVM["Console host (its own VM)"]
    AUTH[Login proxy<br/>adds a verified user header] --> API
    API[HTTP API + SSE]
    HOOKS[Hooks listener<br/>signed webhooks only]
    M[Job manager]
    P[People<br/>per-person credentials]
    DB[(SQLite<br/>jobs, events, settings)]
    SCH[Scheduler<br/>sweeper, syncs, watches]
    API --> M & P
    HOOKS --> M
    SCH --> M
    M --> DB
    P --> DB
  end
  UI --> AUTH
  TR[(Tracker)] -->|webhook| RELAY[Relay] -->|HMAC POST| HOOKS
  M -->|clone / tag / delete| SBX[Sandbox provider]
  M -->|"Agent SDK, transport"| JOBS[Job sandboxes<br/>agent + repos + stack + browser]
  M & P -->|API| TR
  M & P -->|API| CH[(Code host)]
  M -->|read-only| CHAT[(Team chat)]
  M -->|read-only| ERR[(Error tracker)]
```

| Piece | Responsibility | Must not |
|---|---|---|
| **API** | Jobs, the chat stream (SSE), board and ticket views, settings, usage, schedules | Hold business rules that belong in the manager |
| **Hooks listener** | Accept only signed webhooks on the one public port | Serve anything else |
| **Job manager** | Queue, provision, run the agent, handle tools, apply outcomes, run the gate and the approver, sequence epics, park, recover | Let an agent write to its own ticket, or let a model widen the merge policy |
| **People** | Each person's credentials and what they may do | Hand secrets to job processes |
| **Scheduler** | Every recurring tick in one registry (see [Scheduled work](10-scheduled-work.md)) | Overlap a run that's already going |
| **Sandboxes** | One per job, cloned from the template, deleted when the job ends | Be shared, or be long-lived |

## The interfaces to implement

Swap providers by implementing these. Everything else in the spec is written against them.

```ts
// Where tickets live.
interface Tracker {
  issue(id): Issue                           // title, description, comments, state, parent, children, attachments
  move(id, column): void
  comment(id, markdown, signature): void
  createIssue({ title, description, parentId?, state? }): Issue
  fileUrl(url): bytes                        // attachments behind auth
  history(id): Move[]                        // who moved it, for ownership
}

// Where jobs run.
interface Sandboxes {
  clone(jobId, name, opts: { stack: boolean }): void    // streams log lines
  tag(name, tags): void
  untag(name, tags): void
  list(): { name, tags }[]
  delete(name): void                                     // guarded, see Sandboxes doc
  exec(name, cmd): string                                // e.g. git ls-remote, ps
  copyOut(name, path) / copyIn(name, path)               // session files for parking
}

// Repos, PRs, CI.
interface CodeHost {
  pr(repo, n): Pr                            // head commit, base branch, draft, mergeable (true | false | unknown)
  checks(sha): Check[]                       // CI and deploy checks on one commit, with log tails for failures
  files(repo, n): ChangedFile[]              // path, previous path, status, patch (may be missing on big diffs)
  compare(repo, base, head): Diff
  comment(repo, n, markdown): void
  merge(repo, n, sha): void                  // only at the commit that was checked; fails if the head moved
  labels(repo, n): string[]
}

// How the agent process is started.
interface Transport {
  executable(job): string     // what the SDK spawns (a local binary, or a wrapper that ssh's into the sandbox)
  env(job): Record<string,string>
  cwd(job): string
}
```

**What I used:** Linear for `Tracker`, GitHub for `CodeHost`, exe.dev VMs for `Sandboxes`, and a generated ssh wrapper for `Transport`
(see [Sandboxes](06-sandboxes.md)). The runtime is Claude Code driven through the Claude Agent SDK's `query()` in
streaming-input mode, which gives the console a live message stream, mid-run user messages, interrupts and a
permission callback. Any runtime with those four features fits.

## A ticket's path

```mermaid
sequenceDiagram
  actor You
  participant T as Tracker
  participant R as Relay
  participant C as Console
  participant S as Sandbox
  participant G as Code host
  You->>T: Move ticket to Agent Queue
  T->>R: Webhook
  R->>C: POST /hooks/tracker-event (HMAC)
  C->>C: Create job (owner = mover), queue it
  C->>S: Clone template (~30s)
  C->>T: Comment "job started" + link, move to In Progress
  C->>S: Start agent (prompt = ticket + comments + kind rules)
  S-->>C: Messages, tool calls, permission asks (streamed to UI)
  You-->>C: Steer, answer, approve in the chat
  S->>G: Push, open PRs
  S->>C: report_outcome to_review (PRs, risk, reviewers)
  loop Gate and reviews
    C->>G: Read CI on the latest commit
    C->>S: Red: the failing log. Green: run the reviewers
    S->>C: report_review, one per lens
  end
  C->>C: Approver: policy and stop rules in code, then a model
  C->>G: Merge if allowed, else comment the reasons
  C->>T: Signed comment, move to Merged or To Review
  C->>S: Tag job-ended, delete
  C->>G: Watch the deploy
  C->>T: Close check: Done, or Needs Human with what's left
```

## Where state lives

The console stores as little as possible. Everything a person would look for elsewhere stays elsewhere.

| Data | Lives in | Why there |
|---|---|---|
| Tickets, comments, sub-issues, column | Tracker | It's the shared memory between people and agents |
| Code, PRs, reviews, CI | Code host | Same |
| Jobs, the full event log, outcomes, reviews, epic/umbrella bookkeeping, pipeline settings, schedule state | Console DB | Only the console needs it; it's the audit trail of every run |
| Agent sessions for parked jobs | Console disk | So a parked job can resume on a new sandbox |
| Per-person credentials | Credential proxy where possible, else console DB | See [Security](11-security-and-billing.md) |
| Secrets for the console itself | One env file, mode 600 | Never inherited by jobs |

## Who acts as whom on the code host

The console reads the code host constantly: CI polls, the approver, PR lists. Give those reads their own
**read-only identity**, separate from the identity that writes (approver reviews, merges). Track the rate-limit
budget the code host reports for each identity, send conditional requests so unchanged answers are cheap, and pause
background polls when a budget runs low. A rate limit or outage should make a step wait and retry with backoff, not
fail the job; after a cap (8 tries or 2 hours in my build) the job goes to a person.

**What I used:** a read-only GitHub App for the console's reads, and the admin's own token for its writes.

Back up the DB and the session folder nightly. Losing them loses transcripts and in-flight bookkeeping, but not
the work, which is in the tracker and on branches.

## Code layout that worked

You don't have to follow this, but these boundaries kept the code easy to change:

| Module | Owns |
|---|---|
| `server` | Wiring from env: clients, manager, listeners, schedule registry |
| `app` | HTTP routes and SSE |
| `manager` | Job lifecycle, tool handlers, outcomes, the pipeline's stages, epics, umbrellas, parking |
| `approver` | The merge policy and stop rules in code, and picking review lenses from the changed paths |
| `migration-check` | Reading a new migration and passing only what it can prove is additive; everything else holds |
| `closer` | The close check: when a merged ticket may leave Merged |
| `needs-you` | The person's card: what it is, why it waits, the buttons, and acting on a press |
| `codehost-backoff` | Waiting and retrying on rate limits and outages |
| `outcome` | The tool definitions the agent sees (one MCP server, in process) |
| `transport` | Local and remote process start |
| `sandboxes` | Clone, tag, delete, copy |
| `tracker`, `codehost`, `chat`, `errors` | Thin API clients |
| `sweeper`, `schedules` | The periodic ticks (sweeper, gate) and the registry around every recurring job |
| `prompts` | Loading and composing prompt files |
| `people` | Who's who, their connections, the setup gate |

## Acceptance checks

- A tracker move into an agent column produces exactly one job, even if the webhook is delivered twice.
- While auto-merge is paused, no code path merges a PR, whatever the approver model answers.
- A change to a stop rule's code is itself held by the "how code ships" rule.
- A job's whole transcript can be replayed from the event log alone after a console restart.
- Replacing the `Sandboxes` implementation with a local "run in a temp dir" stub runs the same job end to end.
- No job process can read the console's env file or DB.
