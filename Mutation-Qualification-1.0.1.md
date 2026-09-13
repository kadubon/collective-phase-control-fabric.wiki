# Mutation Qualification for 1.0.1

CPCF 1.0.1 strengthens the regression tests for onboarding blockers, OIDC device
polling and correlated epistemic inspection summaries. It retains the maintained
1.0 public API, the cpcf.io/v0.6 protocol identity and Beta classification.

Qualification passed in [PR 13](https://github.com/kadubon/collective-phase-control-fabric/pull/13), now merged.
The owner waiver for the released 1.0.0 package does not apply to 1.0.1.
All 40 physical parts of the five logical mutation shards must complete, the
full catalogue and source/import checks must match, and the unchanged aggregate
85% floor must pass. Interrupted results cannot be reused as passing evidence
for a different revision. Ordinary CI, security and coverage remain required.

The [canonical qualification procedure](https://github.com/kadubon/collective-phase-control-fabric/blob/main/docs/mutation-qualification-1.0.1.md)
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

## Completed PR qualification

[CI run 34708726084](https://github.com/kadubon/collective-phase-control-fabric/actions/runs/34708726084)
passed all 40 parts and the aggregate check: 17,601 terminal mutants,
15,015 killed, 2,569 survived, 16 timeout and 1 no-tests; score **85.31%**.
Timeout and no-tests results remain failures in the denominator. Independent
local reassembly matched the CI report bytes, and scope/membership checks passed.

All 13 required PR checks passed. CI reported 964 passed / 3 existing optional
configuration skips, 91.41% combined coverage, and 95.87% critical combined
coverage; all 17 critical groups met 95%. These are branch-enabled combined
metrics, not branch-only percentages. Required PostgreSQL integration passed
separately. Merge commit: `d38c8fa9f93f185b734cc0f0dbb9653b4f84e0cc`.

The owner-authorized administrator review exception is not independent review.
No CI gate was waived. GitHub/PyPI publication and fresh public-index verification
are the next steps; this qualification record does not claim they have occurred.


### Release preflight correction

[PR 14](https://github.com/kadubon/collective-phase-control-fabric/pull/14)
corrects the isolated release check's expected version from 1.0.0 to 1.0.1
and adds a package-metadata regression. Its fresh
[CI run 34730939611](https://github.com/kadubon/collective-phase-control-fabric/actions/runs/34730939611)
passed all 50 jobs, including all 40 mutation parts: 17,601 mutants,
15,015 killed, 2,571 survived, 14 timeouts and one with no tests; 85.31%.
Independent reassembly matched the CI report exactly. All 13 required checks
passed before the owner-authorized administrator review exception was used.
This is not independent review and does not waive publication gates.

The final merged source is `340b4899d5b0892e06d7d2c1ab1f1d48df15e981`.
GitHub release validation and public PyPI installation remain pending.
