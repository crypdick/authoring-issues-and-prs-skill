---
name: authoring-issues-and-prs
description: Draft or edit GitHub issues, pull request titles and descriptions, thread replies, and inline review comments. Use for bug reports, feature requests, and investigations headed upstream.
---

# Write for the maintainer

Drafting doesn't authorize posting. Follow the target repo's contributor
instructions and templates. Read the guidance for the item you're writing:

- [Issues](references/issues.md): triage, reproduce and write a bug report,
  feature request or investigation. Use this for rewrites too.
- [Pull requests](references/pull-requests.md): check the patch, assess its
  tests and write the title and description, including for stacked PRs.
  Before opening any PR, find or open the issue it addresses.
- For a thread reply or inline review, use the comments section below.

## Give the reader context

Assume readers know the project but haven't seen your investigation.
Lead with what matters for their decision. When a measurement is the
point, name the operation and give the strongest supported result before
explaining the setup. For a bug, establish the failure before the numbers.

## Synthesize before writing

Organize the post around the questions readers need answered, not the
order of experiments, components or discoveries. For multiple findings:

- Group findings by what they mean for the reader. Combine those that
  share a cause.
- Lead each bullet with the outcome. Where relevant, give the size of the
  effect, the best-supported cause and what is fixed or still needs action.
- State the conclusion readers would otherwise have to derive by comparing
  numbers, interpreting a table or connecting separate paragraphs.

Account for every trial in the analysis. Keep the summary focused on what
readers need to know. Fold what they need to verify it.

- **Keep visible:** what changes, why it matters, decisive evidence, and
  contrary evidence or limits that change the conclusion.
- **Fold under `<details>`:** material needed to reproduce or audit the
  result, such as scripts, setup, full measurements, and control setup.
- **Cut:** investigation history, routine checks, and details obvious
  from the diff. Keep an assertion or setup detail if it rules out a
  plausible alternative explanation.

Read the thread before editing. Integrate new evidence in the original
description instead of appending updates. Link evidence where it supports
a claim. Say why a related issue matters (what its fix would leave broken,
for example) or omit it. Don't end with a list of issue numbers. Prefer
descriptive links to bare URLs or long SHAs.

Use evidence the intended audience can access. For a public report, replace
private links and data with a sanitized excerpt or synthetic example.

When retesting a bug, distinguish “did not reproduce” from “fixed.”
Check that the test reached the original trigger. Another change can mask
the bug, or an earlier failure can prevent the test from reaching it.

For comparisons, account for the full set of trials, including failures,
timeouts and missing results. Scope speed claims to matched completions:
“Faster on all eight jobs both systems finished; two others timed out on
ours,” not “Faster on all ten.”

## Comments and reviews

Read the relevant code at the reviewed revision. Add only what's new:
a correction, trigger, measurement or specific request. If the thread
already covers it, tell the user instead of posting a recap.

For one finding, say what's new in one to three sentences. For several,
use short headings and outcome-first bullets. Fold tables and methodology
under `<details>` in either case.

Correct errors and add missing results from the same experiment in your
original comment. On a thread tracking successive experiments, give each
new experiment its own comment. If it disproves an earlier hypothesis,
correct the earlier comment and link to the new evidence. Preserve the
original observations. Before deleting or merging a comment, check what
links to it.

For inline feedback, point to the exact line. Say what should happen, what
happens instead and why this line matters. State a known problem directly.
Distinguish a bug the PR introduces from one it preserves.

## Final edit and labels

**Read the whole post with all details collapsed.** Can a maintainer skim
the title, headings and start of each bullet or paragraph and tell what
changed, why it matters and what still needs action? If they have to
synthesize the findings themselves, rewrite before posting.

Name the operation before referring to “that step.” Cut sentences that
repeat a neighbor or recite table entries. Keep the interpretation.

For a bug or performance regression report, point to both of these in
the issue body itself:

- The opening states the operation, expected and actual behavior, and
  best-supported mechanism before the numbers. If the cause is unknown,
  name the observed failure instead of guessing.
- The reader can run the tested repro and one-variable control at the
  affected revision, see the decisive output, and tell what it proves.
  If blocked, name the missing condition and narrow the claim. Benchmark
  links alone don't count.

Fix gaps before posting. For delegated work, review the actual draft or
read back the posted body against the same checks, not just the agent's
summary, URL or labels.

Recompute each visible number from the supporting evidence. A range
in the opening should match the table. When revising, replace weaker
context rather than stacking new material on top of it.

Use the `unslop` skill if available. Cut repetition, investigation history
and disclaimers against claims nobody made. Scope the finding directly:
“The new parser was faster on all 13 files both parsers could read.”
Keep uncertainty that changes the diagnosis or decision: “Memory pressure
looks likely; exit reasons are unknown.”

When creating or editing an issue or PR on GitHub, add appropriate existing
labels from that repo unless the user limits the edit to specific fields.
Check their definitions and usage: e.g. `bug` for broken behavior, `enhancement`
for a feature request, `perf` for a performance problem, `fyi` for a report
that asks for no change. Preserve existing labels. Don't infer release
priority, blockers or review status.

Update the intended item in place. Read back the title, body and labels.
Check that they describe the same problem. Leave other people's comments alone.
