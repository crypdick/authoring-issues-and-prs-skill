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

Title the change. If the verb is ambiguous, name the deliverable:
“Add a benchmark for sparse reader wakeups” distinguishes adding coverage
from running an experiment. If the PR resolves an issue, start the body
with `Closes #123` on its own line (`Closes owner/repo#123` across repos).
For a partial fix, link the issue and explain what remains.

Lead with the effect on callers or the result that justifies the change.
The issue owns the full repro. Explain implementation choices and costs
only where they affect review.

## Explain the results

Distinguish what this PR adds from what it measures. For example:

- Before: “The benchmark submits 400 readers, completes a producer and
  checks dispatch counts. We compared the old and new builds.”
- After: “The new benchmark shows that the earlier fix cut median CPU
  time for producer completion and dispatch by 44% with 600 outputs and
  400 waiting readers. With one output, both builds check one item per
  reader and we saw no measurable change.”

Label the control and explain what it isolates. Give sample counts,
units and before and after values. Distinguish runtime reduction from
throughput gain. Report uncertainty that affects the decision. Separate
unlike workloads and prototype results. Scope gains to the operation
timed. Without timings, describe work avoided, not speed gained. Link
the comparison and fold reproduction steps below the conclusion.

## Verify the link

On GitHub, verify the base, linked issue and any closing references.
A closing keyword on a PR targeting a non-default branch won't close
the issue when that PR merges into its parent. Flag where closure still
needs to happen.
