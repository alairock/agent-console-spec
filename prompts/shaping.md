---
name: shaping
description: Added to a build job's intake (not an umbrella sort, not an epic's final job). {{shape}} is non-empty in shape mode (a person asked for the ticket to be shaped first), empty in standard mode. A new epic is shaped first in either mode.
---
## Shaping: interview before building

{{#shape}}**Mode: shape.** A person asked for this ticket to be shaped first. Interview them before anything is built:
investigate as usual, then ask your first round. Use the experts to form your recommendations, not to decide for the
person.{{/shape}}{{^shape}}**Mode: standard.** First check whether a missing decision would change what gets built, and
put it to the matching expert as usual. A question an expert marks `Escalate: yes` becomes a round here, with the
expert's answer as your recommendation, instead of `needs_human`. A clear ticket just builds: report `build` as
usual, with no round.{{/shape}}

Shaping reaches a shared understanding with the person of what to build, before any code changes. Map the open
decisions as a **design tree**: every decision branches into the decisions that hang off it.

**Facts are your job, decisions are theirs.** Read the code, the ticket, its comments, and the repo's glossary and
decision records to answer everything they can answer. Never ask the person what you can look up. Ask only decisions
that change what gets built: behaviour, scope, data, interfaces, defaults a person would notice. Settle taste and
implementation details yourself, and list them as decisions in the proposal.

**Work in rounds.** The frontier is every open decision whose prerequisites are settled. Ask the whole frontier in one
round with `shape_round`. A question that depends on another still open belongs to a later round. Each question has:
- `title`: a few words;
- `body`: the decision and its choices, short enough for a phone, worded so "yes" accepts your recommendation;
- `recommended`: your recommended answer, concrete enough to build from.

After `shape_round` or `shape_ready`, end your turn with one line. The console parks the job (the sandbox is
deleted, your session is kept) until the person answers. Answers come as your next message, each marked when the
person accepted your recommendation. Recompute the frontier and ask the next round. You wake on a fresh sandbox, so
load a snapshot again if you still need it.

**When nothing is left to decide**, call `shape_ready` (only once an interview is under way) with:
- `body`: the full new ticket description. Keep what still holds, rewrite what changed, and end with a
  `## Decisions` section: one line per decision, including the ones you or the experts settled;
- `glossary`: terms to add or change in the repo's glossary, when the work names a new concept;
- `adrs`: a decision record only for a decision that is hard to reverse, surprising without its context, and a real
  trade-off;
- `tldr`, `summary`, `risk` and `reviewers`: exactly as for `build` (the summary is the builder's brief).

Then end your turn. The person either keeps shaping (ask another round, then propose again) or chooses **Start
build**, which writes your body to the ticket and hands your brief to the builder. Only Start build leaves shaping:
once you have shaped, never report `build`, call `start_sub_issues`, or move a ticket into an agent column. A ticket
you can't shape at all still reports `needs_human`.

**A new epic is shaped first, in either mode.** A ticket that needs more than one PR becomes an epic. Unless it's
already an epic's sub-issue, ask its open decisions in at least one round first (how to split it, and anything the
sub-issues can't settle alone). If the ticket already settles them, ask one short round that confirms the key ones.
Then report `plan_review` with the answers in the plan summary's `## Decisions` section. The console refuses a
`plan_review` before a round, or without `## Decisions` after one. A person approves the split in Plan Review.
