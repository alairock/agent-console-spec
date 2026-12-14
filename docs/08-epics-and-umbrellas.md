# 8. Epics and umbrellas

When intake finds a parent, or a ticket too big for one PR, it splits instead of building (see
[The pipeline](03-pipeline.md#splitting)). There are two kinds of split. An **epic** is one feature split into ordered
parts that land on a shared feature branch. An **umbrella** is a parent whose sub-issues are independent tasks that
just need sorting. Either way, each sub-issue runs the whole pipeline as its own build job.

| | Epic | Umbrella |
|---|---|---|
| Where it comes from | Intake shaped it with a person, reported `plan_review`, a plan reviewer checked it, and a person approved it | A person queued a parent that already has sub-issues |
| Children | parts of one feature, in order | independent tasks |
| Branch | `feature/<parent>` | each child on its own, to main |
| Runs | one child at a time | all at once, under the cap |
| Ends with | a whole-feature build job with the app up, and one PR to main | the parent moving to Merged when every child is closed, then the close check |

## Why

- **A person shapes and approves the plan once.** The decisions are made up front, in a shaping round, so each
  child doesn't stop to ask them again. Child PRs merge into the feature branch so the next child builds on them.
- **Only the PR to main needs the full gate.** Nothing deploys from a feature branch, so child PRs merge there on
  their own once CI and the reviewers pass. The final PR to main gets every hold the approver has.
- **Advance on a merge, not on a column.** A child is finished when its PR is **merged** into the feature branch.
  Starting the next child at To Review, or on a Done that has no merge behind it, would build on missing code.
- **Code sequences, not agents.** The console records the order and moves the next child. No agent has to remember
  where the epic is.
- **Sort before running.** Starting a job per sub-issue blindly would send infra changes, account settings and
  admin tasks to agents. Intake reads them all and routes each one.

## Contract: epics

```mermaid
sequenceDiagram
  actor P as Person
  participant T as Tracker
  participant C as Console
  participant J as Jobs
  J->>P: intake asks a shaping round (how to split, open decisions)
  P->>J: answers
  J->>C: plan_review + sub_issues, ## Decisions in the summary
  C->>J: plan reviewer subagent: approve / fix / reject
  C->>T: create children, comment the plan with the verdict, ticket → Plan Review
  P->>T: edit plan, move parent → Agent Queue
  T->>C: hook (from Plan Review, has children)
  C->>C: record epic_children in order
  C->>T: parent → In Progress, child 1 → Agent Queue
  T->>C: hook → build job, base_branch = feature/ENG-100
  J->>T: child 1 PR → feature branch, through the pipeline
  C->>T: approver merges child 1 PR, child 1 → Done
  C->>C: check: a PR of child 1 is merged into the feature branch, none left open
  C->>T: child 2 → Agent Queue
  Note over C,J: ...repeat for each child...
  C->>T: last child Done → parent → Agent Lab
  T->>C: hook → build job on feature/ENG-100, app up
  J->>T: one PR feature/ENG-100 → main, through the pipeline
```

- **Shaped first.** When intake would report a new epic, the console refuses `plan_review` until intake has asked the
  person at least one shaping round, and the plan summary has a `## Decisions` section. This holds even for a ticket
  that wasn't marked Shape first. If the ticket already settles everything, intake asks one short round that confirms
  the key decisions. Children then run in standard mode: their decisions come from the plan.
- **Plan reviewer.** Before anything is filed, a plan-reviewer subagent reads the plan, the ticket and the code
  ([`prompts/plan-reviewer.md`](../prompts/plan-reviewer.md)). It approves, fixes (rewriting the whole plan) or
  rejects. Either way the children are filed and the parent goes to Plan Review, with the verdict leading the plan
  comment. The reviewer catches a bad plan; the person still starts it.
- **Detection.** A ticket entering Agent Queue **from Plan Review** with children is an approved epic. No build job
  runs on the parent.
- **Record.** `epic_children (epic_issue_id, child_issue_id, position, status)`, in the tracker's sub-issue order.
- **Child jobs** are normal build jobs with `base_branch = feature/<parent>`. Their prompt gets an add-on: branch
  from and PR against the feature branch; if it doesn't exist yet, create it from main and push it (the console
  can't push). Each child's PR goes through the gate and the reviewers, then the approver. A PR into a feature
  branch skips the holds that only matter for main (data a revert can't undo, access, billing, deploy setup), doesn't
  count toward the daily merge cap, and gets no deploy watch. Once merged, the child goes straight to Done.
- **Retargeted PRs are checked again.** If a PR the approver judged against the feature branch now targets main,
  nothing merges. The job goes back through CI, review and approval as a PR into main.
- **Advance.** The console learns a child is Done from the hook, and as a fallback the sweeper polls active children.
  Done alone isn't enough: one of the child's PRs must be merged into `feature/<parent>`, with none still open or
  draft. A child with no PRs at all counts, since there is nothing to merge. Otherwise the epic doesn't move, and the
  parent gets one comment listing each PR and its state, with how to fix it. If the code host or tracker can't be
  read, nothing changes and the next event tries again. Then it moves the next child to Agent Queue.
- **Coordinator.** The parent's newest build chat coordinates the epic. It sleeps between turns. The console wakes it
  for one turn when a child reports an outcome, goes to Needs Human, or merges. It can't report an outcome, and
  ending it never moves the parent. Chats in one epic talk through `message_ticket`; `epic_status` shows the whole
  epic.
- **Final.** After the last child, the parent moves to Agent Lab. That build job starts with the app up. Its add-on:
  check out the feature branch, check the whole feature end to end, and open ONE PR to main. That PR goes through
  the gate, the reviewers and the approver.
- **A stuck child** goes to Needs Human like any ticket. The epic waits on that child only, and finished work stays
  merged on the feature branch.
- **Parking an epic.** A person stops an epic by moving its parent to Backlog, Canceled or Duplicate. The next time the
  epic would move anything, it parks instead: the parent gets one comment saying how to restart it, and nothing moves
  or starts. While parked, a child or the parent entering an agent column starts no job; the child gets one comment
  saying the epic is parked. A child that merges is recorded but moves nothing, and the sweeper doesn't call the epic
  stuck. Moving the parent back to Agent Queue restarts it: one "Restarted by a person" comment, the parent back to In
  Progress, and the active child started again if nothing is working on it. A park is a person's decision, so it
  lasts until a person undoes it.

## Contract: umbrellas

```mermaid
flowchart TD
  Q([Parent queued in Agent Queue]) --> L[Build job launches]
  L --> D{Open sub-issues?<br/>not closed, not in progress,<br/>no live job}
  D -->|no| N[Normal pipeline]
  D -->|yes| U[Umbrella sort: sort prompt,<br/>children listed in first message]
  U --> O{Outcome}
  O -->|umbrella| R[Route each child]
  R --> A1[agent → build job]
  R --> A2[agent_draft → build job +<br/>note: a person applies it after merge]
  R --> H[human → Needs Human]
  O -->|plan_review| PL[One feature after all:<br/>epic path once approved]
  O -->|needs_human or died| REL[Pending children → Backlog, released]
  A1 & A2 & H --> ALL{Every child Done,<br/>Canceled or Duplicate?}
  ALL -->|yes| M[Parent → Merged] --> CC[Close check decides<br/>whether it closes]
```

- **Detection at launch, not on the hook.** When a build job first starts (sandbox provisioned), for a ticket that is
  not an epic and not an epic child, the console fetches its sub-issues. Detection happens at launch because a parent
  is often created before its children, so its own hook event arrives with none yet.
- **Record.** Each open sub-issue goes into `umbrella_children (parent_issue_id, child_issue_id, child_identifier,
  child_title, status)` as `pending`. The job becomes `umbrella = true` and gets the sort prompt in place of the build
  rules.
- **Deferred child events.** While a parent is being sorted, hook events for its children create no job and
  return `202 {deferred_to_parent}`. A parent drives a child when the child isn't an epic child and either its row
  is `pending`, or the parent's live job is a sort or hasn't started, or the parent has no job and sits in Agent
  Queue. This check runs after the duplicate check, so the console's own moves never bounce.
- **The sort.** The agent reports `umbrella` with `children: [{id, route, reason}]`, **exactly one entry per
  pending sub-issue, by id**. Anything else is rejected back to the agent and nothing is recorded.
  - `agent`: comment the reason on the child, create its build job directly (with `hook_key` set so the relay's
    echo is a duplicate), then move it to Agent Queue. The cap queues the rest.
  - `agent_draft`: the same, after a comment saying what a person does after merge (for example, apply infra
    manifests).
  - `human`: move to Needs Human with the reason.
  - Then any open sub-issue in an agent column that wasn't in the sort (created after launch) and has no job gets a
    normal job for its column.
- **Other outcomes.** `plan_review` (they're one feature: the epic path takes over once a person approves) or
  `needs_human`, or the job ending with no outcome: every pending child still in an agent column → Backlog with a
  note, row `released`. The sweeper does the same for pending rows whose parent has no live job.
- **Completion.** When every sub-issue is Done, Canceled or Duplicate, the console comments on the parent and moves
  it to Merged. From there the close check decides whether it can close, the same as any merged ticket (see
  [Jobs](05-jobs.md)). It checks on a child's Done event and on each sweep (the only path for Canceled).

## On the parent ticket: the fan-out

A parent's Flow on its ticket page fans out. One source chip is wired to one chip per child:

- **Epic.** The source is the intake that planned it. Children come in epic order, each read from its column: Queued,
  Building, In review, Needs a person, Merged, or Skipped (canceled or duplicate). A "Whole feature" chip for the
  final check closes it. A parked epic's source chip reads Parked and says how to restart it.
- **Umbrella.** The source is the sort. Children are grouped by the route it gave them (agent, agent draft, a person).
  Each shows its own job's state, and a released child shows Skipped. An end chip reads "All closed → Merged (close
  check)" once every child is closed.

The page reads this from the API (each child's position and status, and the final job), never from the chat log.

## Contract: nesting

> **Not in my build yet.** I recommend this design, but my console doesn't do it. In mine, a sub-issue with its own
> sub-issues is sorted like any other child, there is no depth cap, and a person flattens deep trees by hand.

A sub-issue with its own open sub-issues splits again when its build job starts: an umbrella sort if they are
independent, a plan if they are one feature. Each level runs under the same rules, and completion rolls up: a parent
closes when every child is closed, at every level.

The console counts how many split parents sit above a ticket. At the depth cap you choose (mine: 2), a sub-issue with
children is not split again: its job reports `needs_human` and asks a person to flatten it. A bad split can't keep
multiplying jobs.

## Acceptance checks

- Approving a 3-child plan starts only child 1, on `feature/<parent>`. Its PR targets the feature branch.
- A new epic's plan with no shaping round first is refused. After a round, the plan reviewer runs, and the plan waits
  in Plan Review for a person even when the reviewer approves it.
- Moving child 1 to To Review does **not** start child 2. Merging its PR (child 1 Done) does.
- Moving child 1 to Done by hand, with its PR still open, does **not** start child 2. The parent gets one comment.
- A child PR into the feature branch merges without a person. The final PR to main goes through every hold.
- Moving the parent to Backlog parks the epic: a child moved to Agent Queue starts no job. Moving the parent to Agent
  Queue restarts it.
- With the hook disabled, the sweeper still advances the epic within one tick.
- After the last child, exactly one build job runs on the feature branch with the app up, and opens one PR to main.
- An umbrella with 7 sub-issues produces one sort (not 8 jobs at once), and each child gets a routed comment.
- A sort that omits a child or invents an id is rejected, and the agent is asked again.
- A child's hook event during the sort returns `202 {deferred_to_parent}`.
- Killing the sort job releases pending children to Backlog with a note.
- Closing the last child moves the parent to Merged, and the close check closes it.
- (Not in my build yet.) A sub-issue with children of its own is sorted again when its job starts. One past the depth
  cap goes to Needs Human.

## What I used

- The tracker's sub-issues and their order for both. No separate dependency graph: children run one at a time
  in order. Sequential is simpler, and it was enough.
- The code host's tracker integration moves a child to Merged when its PR merges. The console moves an epic child on
  to Done, and the epic advances only after its own check that the PR really merged into the feature branch. The
  tracker's Done alone isn't trusted: a person can set it by hand.
- First live umbrella: a security audit's 7 findings, sorted in about 20 seconds.
