---
name: improve-harness-design
description: Iteratively redesign a personal assistant or long-lived agent harness to improve measured task outcomes. Use for changes to agent loops, context, memory, proactive behavior, or durable execution.
---

# Improve harness design

For sustained work, use a persistent goal where available:

```text
/goal Use $improve-harness-design to measurably improve the selected workflows while preserving supported behavior. Keep implementing and testing the next promising redesign until the verified targets pass.
```

## Find the constraint

Read the host repository's instructions and local harness reference, if any.
Trace representative tasks from input or trigger through the agent loop,
context, tools, and outcome. Include restart or later-session behavior when
it matters. Find the highest-impact recurring failure that evidence ties to
the harness. Fix a baseline and measurable success thresholds before editing.
Choose representative development cases and reserve held-out cases for
verification. Record supported behavior, permissions, and latency or cost
limits that the redesign must preserve.

## Replace and measure

1. **Choose a hypothesis.** Use the trace to identify the design decision that
   causes the failure. Rank plausible replacements by expected improvement and
   the strength of the evidence. Pick the simplest candidate that could meet
   the target. If incremental fixes cannot get there, test a different design.
2. **Exercise the replacement.** Implement a reversible slice through a real
   entry point. Run the baseline and candidate with matched inputs, models and
   budgets. Check outcomes, failure recovery and relevant costs. Measure
   held-out behavior and repeat stochastic cases when variance could change the
   decision. Use fakes to verify control flow and authorized model runs to
   measure model behavior.
3. **Use the result.** Keep changes that improve the target while preserving
   required behavior. When a candidate misses, use the trace to distinguish a
   bad hypothesis from a broken implementation or test. Fix the experiment or
   test the next promising redesign. A prototype, draft PR or failed approach
   is a checkpoint. Keep iterating while a viable in-scope path remains.

## Test memory by what it does

Use this section when past experience affects the failure. Start with
searchable history drawn from events the agent was allowed to see. Preserve
source links through summaries and indexes. Respect access and retention
policies. Add a mechanism only when it addresses a failure seen in the
baseline. Test the relevant outcome:

- **Recall.** Find a consequential detail omitted from a summary and recover
  its source. Measure retrieval effort and decision accuracy.
- **Current state.** Prefer the owning system's state where available. For
  inferred facts, track evidence and freshness. Test a contradicting event
  that never repeats the old wording, including a restart where relevant.
- **Initiative.** Test bounded cues against the same task without cues. Judge
  whether an unsolicited cue improves the decision or distracts from it.
- **Transfer.** Test whether a revisable lesson improves behavior on a new task.
  Keep supporting evidence and counterexamples. Compare generated and
  human-written notes when it would isolate the source of failure.

The [Hatchery experiments](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)
motivate searchable history as a baseline. Evaluate learned memory or changes
to model weights as separate hypotheses when they are in scope.

## Verify completion

Complete the goal only after the integrated change meets the thresholds on
representative and held-out tasks, and the affected checks pass. If blocked,
leave the goal incomplete and name the remaining failure, attempts and
evidence that prevents further progress. Report the baseline, the measured
change, the validation commands and what remains unverified.
