---
name: rerun-gate
description: Sent to a build job that a person's message resumed after the pipeline ended it at the gate (a verdict, a gate timeout or the review cap), when it ended its turn without reporting. {{who}} is who messaged it.
---
[Console: changed after approval]
{{who}} messaged this job after the pipeline ended it, so any approver's verdict was cleared. Approval is always the last step: the PRs go through CI, review and approval again, even if you changed only the PR description or nothing at all.

Push anything left, then call report_outcome to_review again with every field: the same pr_urls, risk, risk_evidence (if you lowered the risk) and reviewers, and the summary rewritten in full for the PRs as they are now. Don't watch CI. If you don't report, the console re-submits your last report at the current PR heads.
