# Epistemic Growth Control

**Released in CPCF 1.0.0 (Beta). Mutation qualification was explicitly waived, not passed; see [the release record](Contributing-and-Release-Boundaries).**

The opt-in fixed-model planner keeps a finite set of compatible model and complete
ledger pairs. The parameter stays fixed within an episode; remaining outcomes are
adversarial. A common policy uses declared observation symbols, not hidden model
IDs, unregistered timing or debug output. Multiple compatible states remain distinct.

Every action, entry decision and funded continuation must work in the entire
support. Independent checking reconstructs all observations, ledger prefixes and
frontier activations. It checks feasibility and objective values, not global
optimality. Exhaustion is unknown. Signed observations pass the existing original
admission path afresh; mathematical consistency does not establish scientific validity.

Receipt outcomes, recorded ledgers and visible symbols must fit one fixed-model
history together. That consistency check does not expose a privileged ledger or
discard ambiguity from the controller's declared observation support.

Run the released `cpcf growth example --scenario epistemic-integrated --json`
for synthetic probe, support, composition, proposal and checked continuation.

[Canonical 1.0.0 documentation](https://github.com/kadubon/collective-phase-control-fabric/blob/v1.0.0/docs/epistemic-growth-control.md).

No external empirical acceleration experiment was performed. These finite software
mechanisms do not establish real-world capability reproduction, collective intelligence,
AGI, ASI, causal acceleration or indefinite growth.
