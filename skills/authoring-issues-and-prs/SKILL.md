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

## Decide what matters before writing

Assume readers know the project but haven't seen the investigation.
Before drafting, identify their question, the answer, and what that
answer should change for them. Use these to choose what leads and what
to leave out. Don't turn them into a form for the reader.

For each finding, ask what a maintainer would do or understand
differently. Distinguish a failure to fix, work the system could avoid,
and a trade-off that changes how callers use the API. A striking number
alone isn't a reason to include an experiment.

Use impact, frequency and effort to rank findings. A large effect on a
synthetic input tells you little about how often it happens. Report
failures and performance problems on supported API paths even when
they're uncommon. A workaround doesn't invalidate the finding.

Organize around reader questions, not the order of discovery. Combine
findings that share a cause and explain what makes one worth fixing first.
In long reports, number findings continuously across sections. Use the
same numbers in supporting evidence so readers can refer to each item.

## Lead with the finding

Describe what happens, when, and why it matters. A measurement usually
supports that finding. If removing the numbers leaves no point, explain
the behavior before quantifying it. When the reader's question is itself
quantitative, name the operation and answer it directly.

- Measurement alone: “Peak memory fell by 40% in the import benchmark.”
- Finding: “Memory use grows with file size because the importer holds
  every row until parsing finishes. Processing rows in batches cut peak
  memory by 40% in the benchmark.”

Start with the simplest operation that exposes the problem. Explain what
the system does for the user and why, then show which step causes trouble.
Don't start halfway through the implementation.

- Symptom: “Long log lines make the worker rescan the same text.”
- Mechanism: “The worker looks for newlines to split what a task prints
  into log records. Each record holds at most 16 KiB. If a task prints
  a long line in one call, the worker searches the whole line, writes
  16 KiB, then searches the rest again. It could limit each search to
  the next 16 KiB.”

Make each finding understandable on its own. Use the project's terms
precisely. Introduce a change before reporting its results. Look for
questions a reader would have to answer by guessing:

- “Failure records”: Stored where?
- “The prototype”: What prototype? What did it change?
- “A large submission aborts the receiver”: Which receiver? Large in
  what dimension?
- “One job delays another”: Through what mechanism?

State the conclusion readers would otherwise have to derive by comparing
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
description instead of appending updates. Link selectively. A link should
help readers investigate further, not fill a gap in the explanation.
Say why a related issue matters (what its fix would leave broken,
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
use short headings and lead each bullet with the finding. Fold tables
and methodology under `<details>` in either case.

Correct errors and add missing results from the same experiment in your
original comment. On a thread tracking successive experiments, give each
new experiment its own comment. If it disproves an earlier hypothesis,
correct the earlier comment and link to the new evidence. Preserve the
original observations. Before deleting or merging a comment, check what
links to it.

For inline feedback, point to the exact line. Say what should happen, what
happens instead and why this line matters. State a known problem directly.
Distinguish a bug the PR introduces from one it preserves.

## Check what readers took away

**Read the whole post with all details collapsed.** Can a maintainer skim
the title, headings and start of each bullet or paragraph and tell what
changed, why it matters and what still needs action? If they have to
synthesize the findings themselves, rewrite before posting.

For investigations and other multi-finding posts, give the final draft
to a fresh subagent when delegation is available and permitted. Start
without inherited history (in Codex, `fork_turns="none"`). Send only the
[reviewer prompt](references/blind-review.md) followed by the title and
what a reader sees with details collapsed. Don't include your intended
takeaway, evidence files or earlier feedback.

Compare the reader's answers with your intended conclusion and priorities.
Resolve substantive objections before posting. Check disputed claims
against the evidence. Correct errors, narrow unsupported claims or explain
why the original conclusion holds.

If a finding confused the reader, fix the explanation. Try replacing
an abstract paragraph with a short example or code snippet. Don't demote,
fold or drop a finding just because it was hard to explain. If two
findings sound alike, show how their causes differ or combine them if
they share a cause.

Don't coach the reader. If you repeat the check, use a new reader.
Verify facts separately. If a blind read isn't possible, use the
questions for a self-check instead.

## Final edit and labels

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
