# Bounded Endogenous Capability Frontier Expansion

The CPCF 0.7.0 release supports finite planning in which successful research or preparation can enable
another action that was declared in advance. That action may enable a verifier or a further
investment. This is called **Bounded Endogenous Capability Frontier Expansion**.

The current published version is [0.7.0](https://pypi.org/project/collective-phase-control-fabric/0.7.0/).
[PR #10](https://github.com/kadubon/collective-phase-control-fabric/pull/10) was merged after all
required checks succeeded, using the owner's authorized administrator exception. The
[release workflow](https://github.com/kadubon/collective-phase-control-fabric/actions/runs/34280433746)
then passed, including mutation assurance at 87.50% across all 12,284 mutants.
A fresh public-index installation passed dependency and offline command checks; both archive
hashes matched PyPI, GitHub assets and SHA256SUMS, with provenance verified against the exact
release source and workflow invocation.

The feature is a finite model and software-control mechanism. No external empirical acceleration
experiment was performed. It does not establish real-world capability reproduction, collective
intelligence, AGI, ASI, causal acceleration or indefinite growth. The release remains Beta.

## What changes during a plan

All possible actions belong to one immutable finite super-catalogue. A separate frontier
document distinguishes initially enabled actions from latent actions and binds each action to
its capability, output schema, lifecycle and execution policy. A rule binds an exact producer
and outcome to an explicit activation, subject to model, evidence, resource and time conditions.
No rule creates executable code or an undeclared action.

The model tracks enabled IDs, activation depth and lineage in the state digest. The checker
reconstructs them from the original inputs. Success-only activation does not carry into failure
or timeout branches. Duplicate activation has no benefit, and zero-progress cycles cannot
manufacture growth. Activation cannot remove outstanding queues, repair debt or evidence costs.

The objective still prioritizes time to model-supported growth entry with a funded continuation
on every declared branch, then joint task/research attainment and typed costs. More enabled
actions are not an intelligence score. A restricted comparator receives the same model and
resources and may discover any legally reachable alternative activation path.

## Try the finite examples

```text
cpcf growth example frontier-demo --scenario frontier-chain --json
cpcf growth inspect frontier-demo/contract.json --objects frontier-demo/objects --frontier frontier-demo/frontier.json --json
cpcf growth plan frontier-demo/contract.json --objects frontier-demo/objects --frontier frontier-demo/frontier.json --output frontier-plan.json
cpcf growth check-plan frontier-demo/contract.json --objects frontier-demo/objects --frontier frontier-demo/frontier.json --plan frontier-plan.json --json
```

`frontier-chain` selects preparation, activated research, then activated continuation. The
maximum activation depth is two. `frontier-verifier` selects preparation, verifier investment,
research and continuation; increased model verification capacity clears the declared queue.
The other scenarios exercise failed discovery, useless candidates, cycles, an alternative
comparator route and safe fallback without guaranteed growth.

The witness reports where the selected policy first uses an activated action. Its continuation
flag concerns that selected policy, not a proof that every possible continuation depends on the
same action. No marginal causal contribution or empirical capability gain is inferred.

## Evidence and authority

Keep latent, model-enabled, receipt-backed candidate, admitted capability and externally
authorized execution distinct. Offline planning and replay create no admission, receipt,
signature, lease or execution authorization.

The existing `ingest`, `reassess` and `replan` commands accept `--frontier` with original signed
observation, generation, CAS, trust/time and root-pin materials. They freshly validate the
existing admission path, require the frontier's registration quorum and admitted target
capability materials, and reconstruct the receipt-compatible activation state. Ambiguity stays
unknown. A cached successful assessment is not an input authority.

Replanning creates new unsigned modelling proposals, retaining historical signed records,
activation depth and prerequisite expiry. New proposals need registration before external use.
Admitted evidence may support a candidate without proving growth entry or paying for a future
continuation. Attribution remains undetermined.

The assessment carries the same unsigned proposal pair that was used to check continuation;
replanning returns that pair after fresh evidence validation. This keeps the proposal and its
proof consistent. A funded continuation of one observed episode does not guarantee another
complete growth window in the new plan.

## Canonical documentation

- [Exact semantics, examples and limitations](https://github.com/kadubon/collective-phase-control-fabric/blob/main/docs/endogenous-capability-frontier.md)
- [Generated synthetic results](https://github.com/kadubon/collective-phase-control-fabric/blob/main/docs/examples/frontier-comparison.json)
- [Validation scope and release measurements](https://github.com/kadubon/collective-phase-control-fabric/blob/main/docs/frontier-validation.md)
- [Paper-to-code mapping](https://github.com/kadubon/collective-phase-control-fabric/blob/main/docs/growth-research-mapping.md)
- [Takahashi (2026), Observing and Accelerating Collective Capability Growth](https://doi.org/10.5281/zenodo.22604358)

The next formal research step is fixed-parameter, set-valued uncertainty with observation-driven
model-set contraction and prior-free value-of-information planning. It is not part of 0.7.0.

## 1.0 candidate integration

[Epistemic Growth Control](Epistemic-Growth-Control) maintains frontier state per
compatible model/ledger pair. An action enabled in only some pairs is not generally
available. [Workflow composition](Checked-Workflow-Composition) preserves the
primitive horizon and accumulated depth; new names do not earn growth credit.
This candidate work does not change the historical scope of 0.7.0 above.
