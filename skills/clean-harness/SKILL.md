---
name: clean-harness
description: Coordinate a three-agent cleanup of a personal assistant or long-lived agent harness to halve maintained code, simplify prompts, and make context and cache behavior inspectable.
---

# Clean the harness

For a full cleanup, start the thread with a persistent goal where available:

```text
/goal Use $clean-harness to cut the scoped harness to at most half its baseline maintained lines, including replacements and the explorer. Preserve supported behavior and pass the affected checks. Complete the prompt and explorer work within that budget.
```

Keep the target active across checkpoints. Mark it complete only when the
combined tree meets it and the checks pass. Report any shortfall with the
evidence below and leave the goal incomplete.

## Set the baseline

Read the host repository's instructions and any local harness reference they
identify. Trace the actual entry points through the agent loop, context,
tools, storage and model transport where present. Record the revision, local
edits, entry points, capabilities and contracts. Fix the production source
and prompt asset scope up front. Count
nonblank maintained lines, with generated code, tests and fixtures reported
separately. Break the baseline down by package to find where the lines are.
Include replacement code and the explorer in the net total wherever they land.

Use these design lenses. Keep the core extensible as in [Pi](https://github.com/earendil-works/pi),
look for shared runtime paths as in [nanobot](https://github.com/HKUDS/nanobot),
and compose a small set of primitives with translation at the edges as in
[tinygrad](https://docs.tinygrad.org/developer/developer/). Use the ideas where
they remove real complexity here.

## Convene three delegates

Run the three briefs in parallel as a read-only council on the same baseline.
Use the host's delegation tools and council guidance where available. Give
each delegate the source scope, contracts and existing
checks. Ask for concrete edits, evidence, tradeoffs and a candidate one-sentence
formulation for the same prompt issue. Report unavailable delegates, cover
missing briefs directly and record how many received independent review. The
parent owns integration.

1. **Halve the code.** Target a 50% net reduction in scoped production lines
   while preserving supported behavior. Trace restrictions to their authority
   and identify which callers benefit from removing accidental constraints.
   Rank redesigns across the largest packages by estimated net savings,
   including replacements. Show which packages and paths each redesign would
   delete, what it would reuse and how it would preserve their contracts.
2. **Simplify prompts.** Trace the rendered system and user messages, memory,
   retries, tool descriptions and schemas. Find regex patches, per-bug rules,
   repeated examples and mid-turn rewrites. Rank sections by rendered tokens,
   including tool metadata. Put real invariants at their typed enforcement
   boundary and express shared intent once. Workshop competing one-sentence
   formulations using precise, established terms that cover the examples.
   Preserve frozen profiles and report any change in benchmark policy identity.
   Exercise shorter wording on regressions and held-out task variants. Use
   authorized model runs for task performance and transfer claims. With fakes
   alone, report assembly coverage and leave model quality unverified.
3. **Expose the prompt graph.** Trace supported requests and background triggers
   through context assembly, message and tool ordering, routing and
   the final provider request. Derive supported event and route combinations
   from the runtime and show which the mocks exercised. Start with existing
   traces and mock entry points. Budget explorer lines against expected cuts
   before adding a new surface. Derive a human-readable graph and a
   machine-readable request trace from the same capture. Show source, role,
   ordering, token counts with their method, and which inputs can change.
   Provide editable text inputs for prompt
   fragments and event payloads. Let readers select alternate routes, rerun the
   isolated mock and compare the assembled requests and their first divergence.
   Use synthetic data and keep run traces outside Git.

## Drive the reduction

Compare the briefs and resolve overlaps before editing. Translate 50% into a
line budget for the final tree. If the proposed cuts cannot plausibly fit that
budget, challenge the design before polishing local edits. Ask which parallel
paths, state owners or compatibility layers could share one implementation
and what evidence would prove it safe.

Before implementation work on the explorer, run an end-to-end prototype from
one of the largest code concentrations. Remove or replace the old path in the
prototype and exercise its normal entry points. A review or a line estimate
alone leaves this step open. Measure behavior, compatibility, hot-path cost and
net lines after each verified batch. When a candidate fails, isolate the
constraint and test a cheaper version or a different design for the next
largest savings. Keep the original scope and count replacement code wherever
it lands.

Finish the reduction only when the verified tree fits the budget or evidence
shows why the remaining high-impact options are blocked. For a shortfall,
account for the largest code concentrations still in scope with estimated
savings, the alternatives tried, and the specific failing check, contract or
missing authorization for each blocked option. A rejected prototype, passing
tests on a small cut, or a draft PR is a checkpoint. Keep going while an
in-scope candidate can materially close the gap.

## Integrate and verify

Integrate the verified reductions with the prompt and explorer changes, then
recount the combined tree against the budget. Preserve declared contracts and flag
any proposed policy changes that need authorization. Reuse the host's
integration tests, fake-model runs and request-boundary checks where present.
Mock external systems and clocks for reproducible experiments.

Measure before and after on matched inputs using the same counting method.
Verify capabilities and affected fallback and error paths through their normal
entry points. Measure rendered tokens by section and compare the actual
provider-bound reusable prefix across wakes, tool calls, retries and routes
where reuse is expected. Identify intentional
invalidations such as changed pinned notes or compaction. Report provider cache
counters only when observed. Prefix stability is the evidence available from
mocks. Run the affected checks and exercise the graph and mock entry point.

Report runtime cuts, explorer additions, all-in net percentage and distance
from 50%. Separate prompt section savings from total request savings. Include
capability, regression and cache evidence, the largest unresolved gaps, and
links to the graph, mock runner and commands that reproduce the comparisons.
