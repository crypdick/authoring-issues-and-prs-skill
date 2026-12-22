# Pull requests

Write for someone deciding whether to merge, not someone reconstructing
the investigation.

## Issue first

Every PR needs a related issue, including draft and stacked PRs. Follow
the [issue guide](issues.md) to search open and closed issues. Reuse one
that covers the change. If none does, open an issue first and wait for
its URL before creating the PR. Link it in the PR body. A related PR
or an issue about a different cause doesn't count.

For a draft requested only in chat, don't post either item. If there's
no matching issue, draft the issue alongside the PR.

## Check the patch against its base

Check nearby code, tests and comparable merged PRs for conventions the
contributor instructions and PR template don't spell out.

Read the diff against the PR's actual base. For a stack, name the prerequisite
and explain what this PR adds. Don't credit it with changes or test results
from another branch.

## Match each claim to evidence

Ask what plausible broken implementation would still pass the test. Check
that the inputs distinguish the cases and that the assertion observes the
result callers depend on. For example, identical bytes can hide a write
that copies the first byte over the last.

Name the check that catches the bug. If a test would also pass before the
patch, explain what it protects and how you verified the change separately.
A file readback checks contents and length. A syscall trace can show which
write path ran. Only a timed comparison shows how much faster it was.

## Write the title and description

Title the change, not the investigation. If the PR resolves an issue, start
the body with `Closes #123` on its own line (`Closes owner/repo#123` across
repos). For partial fixes, link the issue and explain what's left instead.

Lead with what changes for the caller and why. The issue owns the problem,
root cause and runnable repro. Link to it rather than repeating them.
Use the PR to explain how the patch works, what it costs and how you
verified it. Omit unrelated checks.

## Explain the results

Report the conclusion and the strongest evidence for it. Cut preliminary
estimates, abandoned hypotheses and the order you ran experiments. Keep
contrary results that affect the decision.

Before a table, say what each comparison tests. Label the control and
explain what it isolates. Interpret the result in words: what does it
establish, and why does that matter for merging? For example, “The control
skips the scan in both builds, so it measures the cost of maintaining the
new index. We saw no slowdown in that case.”

For repeated measurements, prefer means, sample counts and percentage
changes to raw trials. Give before and after values, units and conditions.
Say whether a percentage measures runtime reduction or throughput gain.
Keep unlike conditions separate when pooling would hide a trade-off.
Report uncertainty when it affects the conclusion.

Distinguish a prototype from the exact patch. If you timed one operation,
don't claim an end-to-end speedup. Without timings, describe the work
the patch avoids. Link the comparison where it supports the claim.

Keep the conclusion visible. If readers need more detail to evaluate or
repeat the comparison, put just those details in a short `<details>`
section. Omit the experiment log.

## Verify the link

On GitHub, verify the base, linked issue and any closing references.
A closing keyword on a PR targeting a non-default branch won't close
the issue when that PR merges into its parent. Flag where closure still
needs to happen.
