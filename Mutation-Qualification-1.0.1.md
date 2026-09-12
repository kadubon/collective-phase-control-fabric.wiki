# Mutation Qualification for 1.0.1

CPCF 1.0.1 strengthens the regression tests for onboarding blockers, OIDC device
polling and correlated epistemic inspection summaries. It retains the maintained
1.0 public API, the cpcf.io/v0.6 protocol identity and Beta classification.

Qualification is in progress in [PR 13](https://github.com/kadubon/collective-phase-control-fabric/pull/13).
The owner waiver for the released 1.0.0 package does not apply to 1.0.1.
All 40 physical parts of the five logical mutation shards must complete, the
full catalogue and source/import checks must match, and the unchanged aggregate
85% floor must pass. Interrupted results cannot be reused as passing evidence
for a different revision. Ordinary CI, security and coverage remain required.

The [canonical qualification procedure](https://github.com/kadubon/collective-phase-control-fabric/blob/codex/cpcf-1.0.1-mutation-qualification/docs/mutation-qualification-1.0.1.md)
describes the exact checks and the distinction between catalogue membership
and completed execution. Final release notes must identify the actual successful
workflow and score; this page does not itself establish a passing result.

No external empirical acceleration experiment was performed. Mutation testing
checks software regressions; it does not establish real-world capability
reproduction, collective intelligence, AGI, ASI or operational assurance.

The initial 20-part run did not qualify: nine parts succeeded, eleven exceeded
the 300-minute job limit, and 266 assigned mutants were unchecked. The current
schedule uses eight parts per logical shard without changing catalogue membership,
test selection, mutation timeouts or the 85% floor.
