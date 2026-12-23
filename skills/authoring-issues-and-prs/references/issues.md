# GitHub issues

Identify which repo owns the behavior. For example, a deployment chart
can pass the wrong setting to a server that handles it correctly. Search
open and closed issues there by symptom **and** mechanism. If an issue
already covers the failure, use it for new evidence instead of opening
a duplicate. Search again for each thing you plan to ask for: an open
issue may already track one of them. If your finding changes what an open
issue should ask for, edit that issue. Don't open a second one that
contradicts it.

For a fix request, ask what one PR could close. If fixing one mechanism
leaves a separately reproducible failure, track the two separately. For
example, a version bump and a build choice belong in separate issues
if each fixes a different cause. Don't split symptoms of one cause. If it's
unclear whether a trade-off is acceptable, ask about the user's expected
behavior and use case before classifying it.

Compare observed behavior with the API contract, design notes and
relevant code comments. Don't guess what the authors intended. If a
documented trade-off matters to the reader, show its cost and benefit.

## Trace a failure before writing

Follow the operation through the affected revision. Identify who owns
the state and where behavior first diverges from what you expect. Test
competing explanations with a measurement or change that distinguishes them.

Treat performance regressions as bugs regardless of label. Separate
evidence that a mechanism exists from evidence of its cost. Counting
redundant calls doesn't tell you how much latency they added.

Test the strongest objection to your explanation. Does an existing
optimization already avoid the work? How much would remain without the
suspect step? For example, check whether decoded arrays already share
the input bytes before blaming copies. Even a zero-copy decoder has to
reconstruct the array objects. If you can't isolate the avoidable cost,
report what you measured without attributing all of it to that step.

Reduce the failure to a minimal runnable example. Replace real data with
synthetic inputs and remove unrelated tasks. Run it and a control that
changes one thing. Check for the same failure in both the original run
and the reduced case, not just a similar symptom. Link to a specific
line when it helps readers verify the cause.
If the cause remains unclear, say what you ruled out and what's unknown.

Drive the system's own entry point where you can. A stand-in that
imitates its calls can miss the one detail that matters, so check any
stand-in against the real path before trusting it.

## Report an investigation

An investigation can cover several findings that answer one question.
Title it for that question or the answer. Open with what prompted the
question and what you learned, not the first experiment you ran. Explain
what the results change for maintainers, even if there's no request.

Distinguish behavior seen in real workloads from what a synthetic case
exposes. Separate measurements from estimates and prototypes from shipped
changes. Show the control that distinguishes plausible causes. Keep only
the workload details needed to interpret the comparison and the trade-offs
that change the recommendation.

Lead with the operation and the condition that triggers the problem.
Vary incidental parameters before treating them as causes. Keep exact
test values in the evidence unless they define the boundary.

- Incidental: “Draining a list two results at a time takes quadratic work.”
- Trigger: “Calling `ready, pending = wait(pending)` in a loop rescans
  every remaining ref to rebuild `pending`. Collecting all results in
  fixed-size batches takes quadratic work.”

For a roundup, explain which changes are worth doing first and which
need a design decision. Keep the evidence for each priority next to the
finding. Fold setup and raw results. Don't turn an overview into a set
of unrelated fix requests.

## Report a bug or request a change

Title the observed problem, not the experiment. Name a trigger only if
you isolated it. Open with the operation, expected behavior and failure.
Explain the best-supported mechanism in that opening before giving
measurements. A maintainer should know
from the opening what is wrong and why it matters to them.

- Mid-story: “The last chunk starts at byte zero.”
- With context: “Resuming an interrupted download should append the
  remaining bytes. Instead, the client overwrites the start of the file
  with the last chunk.”

### Shape the body

Keep the problem, expected behavior, decisive evidence, and request on
the first screen. If the opening already states the expected behavior,
don't repeat it under a separate heading. Put the runnable repro below
the finding and measurement methodology last.

Ask for what the evidence supports. A fix worked out from reading source
is a hypothesis until you measure it: label it or leave it out. When
the cause is open, ask for the cause.

Write repro scripts a person can read top to bottom. Use a Python script
when the steps need more than a few commands. Don't nest heredocs or
shells to generate files; show each file as its own block. Folding a
script doesn't make it readable. Run the script in the form you post.

### What to include

- **Bug:** Give the shortest verified repro below the finding: version,
  setup, complete input, command, control and decisive output. For parity
  bugs, run the same case on the reference implementation. On edits too,
  check that someone can reproduce the failure without the original
  benchmark suite. A run link or proposed test isn't a repro. If you can't
  reproduce it independently, identify the missing condition and
  distinguish what you actually verified.
- **Feature:** Name the missing capability and why it matters. A tracking
  issue may need only a sentence or two. Don't prescribe an implementation
  unless the choice matters.
