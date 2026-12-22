# Pull requests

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

Lead the prose with the result. For performance work, give the measured
before and after values, units and test conditions, then link the comparison.
Distinguish a prototype from the exact patch. If you only measured a single
operation, don't claim an end-to-end speedup. Without timings, describe
the work the patch avoids rather than claiming a speedup.

Explain the failure, how the patch changes behavior and what you verified.
Link the issue instead of copying its history. Omit unrelated checks.

On GitHub, verify the base, linked issue and any closing references.
A closing keyword on a PR targeting a non-default branch won't close
the issue when that PR merges into its parent. Flag where closure still
needs to happen.
