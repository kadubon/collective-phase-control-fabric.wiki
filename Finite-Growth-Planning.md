# Finite Growth Planning

The 0.7.0 release adds an optional [endogenous capability frontier](Endogenous-Capability-Frontier).
The complete action super-catalogue stays finite and immutable; only its model-enabled subset
changes after declared outcomes. Pass the separate `--frontier` document consistently to the
growth commands. Without it, the earlier fixed-catalogue behavior is unchanged.

The following frontier commands are available in the published
[0.7.0 package](https://pypi.org/project/collective-phase-control-fabric/0.7.0/).
Install it with `pip install collective-phase-control-fabric==0.7.0`. A fresh base-package
installation from the public index passed both preparation and frontier-chain examples.

```text
cpcf growth example frontier-demo --scenario frontier-chain --json
cpcf growth plan frontier-demo/contract.json --objects frontier-demo/objects --frontier frontier-demo/frontier.json --output frontier-plan.json
cpcf growth check-plan frontier-demo/contract.json --objects frontier-demo/objects --frontier frontier-demo/frontier.json --plan frontier-plan.json --json
```

Activation counts never enter the growth objective. The independent checker reconstructs
lineage and every active state; restricted comparators reoptimize all remaining reachable
activation paths. New unsigned evidence-driven proposals retain lineage, depth and expiry.
No model activation is an observed capability, admission decision or execution authorization.

The explicit offline `cpcf growth` mode chooses a paid capability investment and a
funded contingent continuation in a declared finite model. It tracks task and research
capacity together with verification, quality, coverage, shared resource reservations,
queues, repair obligations, evidence costs and physical time.

The ordinary repair planner and the thirteen-dimensional operational organization
profile retain their meanings. A growth plan is an unsigned modelling result and does
not establish measured acceleration, causal attribution or operational assurance.

## Run a synthetic example

```text
cpcf growth example growth-demo --scenario preparation --json
cpcf growth inspect growth-demo/contract.json --objects growth-demo/objects --json
cpcf growth plan growth-demo/contract.json --objects growth-demo/objects --output growth-plan.json
cpcf growth check-plan growth-demo/contract.json --objects growth-demo/objects --plan growth-plan.json --json
cpcf growth compare growth-demo/contract.json --objects growth-demo/objects --json
cpcf growth replay growth-demo/contract.json --objects growth-demo/objects --plan growth-plan.json --branch prepare:success --branch reuse:success --json
```

The base wheel provides these commands without a server or solver extra. The executable
catalogue includes preparation, verification bottleneck, communication cost, all-failure
and no-advantage scenarios. In the preparation example, a zero-immediate-gain calibration
action enables reuse, modelled entry occurs at time 2, and a paid continuation reaches
task/research capacities 4/4 at time 3. These are synthetic model quantities.

The all-failure and no-advantage examples have no guaranteed entry. A feasible safe
fallback remains distinct from growth continuation. A permitted single-process action
earns no reward from process or agent count.

## Exact scope

The solver enumerates a finite AND-OR game with exact rational arithmetic, observed
successor IDs, deterministic policies and rectangular adversarial uncertainty. It
minimizes worst-case supported entry time with a funded continuation, maximizes the
guaranteed terminal minimum normalized task/research attainment, and then orders typed
costs, debt, duration and canonical identifiers. Every prefix is checked.

Comparators are reoptimized with the same information, checkpoint, time and resource
allowances after the declared interaction is removed. The comparison is one finite
worst-case scalar; it does not combine marginal optima into an unattainable vector.
Incomplete search has no comparator upper bound. Computation or witness-size exhaustion
stays unknown, and an empty model set is inconsistent.

## External evidence path

`growth export` checks an operator-prepared job draft and emits an unsigned proposal. It
does not sign, lease, dispatch or execute an adapter. `growth ingest`, `reassess` and
`replan` require complete original generation/CAS/trust/time material and independently
supplied root fingerprints. They recompute DSSE/quorum, registered trial compatibility
and runner receipt conformance. A cached successful assessment is not admission material.

Reassessment separates model condition, conservative arithmetic, external evidence
compatibility and empirical attribution. It compares end lower bounds with start upper
bounds over a registered window, widens intervals for declared bias/drift, and checks a
new prospective continuation against the remaining budget. Hypothetical output, pending
projection, receipt-backed observation and admitted capability remain separate.

Signatures establish provenance and role approval under declared policies. They do not
certify measurement constructs, statistical coverage, causality, endogenous attribution
or indefinite growth. Replanning emits a new unsigned modelling proposal that requires
registration before external use.

## References

- [Complete command and contract guide](https://github.com/kadubon/collective-phase-control-fabric/blob/main/docs/growth-planning.md)
- [Executable comparison results](https://github.com/kadubon/collective-phase-control-fabric/blob/main/docs/examples/growth-comparison.json)
- [Paper-to-code mapping and P1 boundaries](https://github.com/kadubon/collective-phase-control-fabric/blob/main/docs/growth-research-mapping.md)
- [Takahashi (2026), Observing and Accelerating Collective Capability Growth](https://doi.org/10.5281/zenodo.22604358)
- [Evidence and Authority](Evidence-and-Authority)
- [Operational Profile and Scientific Scope](Operational-Profile-and-Scientific-Scope)

## Fixed-model candidate mode

The 1.0 candidate adds `--epistemic` to select fixed-model observation semantics.
Without it, the released rectangular-adversarial path remains unchanged. See
[Epistemic Growth Control](Epistemic-Growth-Control),
[Information Value](Information-Value), and
[Checked Workflow Composition](Checked-Workflow-Composition).
