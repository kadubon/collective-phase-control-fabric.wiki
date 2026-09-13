# Contributing and Release Boundaries

## Development environment

Contributors use the checked-in universal lock rather than resolving a new dependency set:

```text
uv sync --frozen --all-extras --group dev --group security
```

The project documents formatting, linting, type checking, tests, coverage, schema, fixture,
reference, security, and packaging checks in its repository guidance. Changes to public v0.6
semantics require a closed schema change, a failure code, a negative test, and an audit-registry
update; documentation must not imply a broader claim than the implementation supports.

## Publication hygiene

Before any source push intended for publication, the repository requires checks of the source tree,
staged content, Gitleaks scan, and built wheel/source-distribution archives. Initial staging is built
from `publication-files.txt`; broad staging is intentionally excluded because it can capture local
databases, credentials, caches, coverage artifacts, build products, or private paths.

The relevant documented commands are:

```text
uv run --frozen python scripts/check_publication_hygiene.py --source-tree
uv run --frozen gitleaks git --redact --config .gitleaks.toml
uv run --frozen python scripts/check_publication_hygiene.py --staged
uv build
uv run --frozen python scripts/check_publication_hygiene.py --archive dist/FILE.whl --archive dist/FILE.tar.gz
```

## A source push is not an operational claim

Pushing source code does not authorize a tag, a release, deployment, PyPI publication, or an
operational-assurance claim. The repository's 0.7.0 release is a Beta research package using
protocol `cpcf.io/v0.6`. The additive frontier kinds preserve the preceding native schema
identities; package versions do not rename signed historical protocols. External
security review, restore and soak evidence, live integration evidence, independent review, and
other release gates remain distinct requirements.

The 0.7.0 release adds eight synthetic frontier scenarios, independent activation checking and
fresh evidence advancement. The full coverage floor remains 90%, each critical subsystem and
the aggregate critical suite remain at 95%, and mutation remains at 85%. Wiki updates precede
release. Trusted PyPI publication uses the existing OIDC workflow after required repository
checks and the authorized merge decision. A fresh public-index install and artifact/provenance verification
are required before publication is reported complete.

The current published version is [0.7.0](https://pypi.org/project/collective-phase-control-fabric/0.7.0/).
The implementation was merged through
[PR #10](https://github.com/kadubon/collective-phase-control-fabric/pull/10) using an explicitly
authorized administrator exception after all 13 required checks succeeded. This did not create
an independent approving review or bypass any CI check. The
[release workflow](https://github.com/kadubon/collective-phase-control-fabric/actions/runs/34280433746)
succeeded and published through the existing PyPI OIDC trusted publisher after the authorized
environment approval. Fresh public-index installation, all five import versions, offline
examples, archive hashes and exact source/tag/workflow provenance were verified.

The release build passed 853 tests with 3 existing database-service skips. Branch-enabled
combined statement/branch coverage was 91.08% overall and 95.99% in the 557-test critical suite;
all 14 critical subsystem gates passed. These software results do not establish independent
operational assurance or empirical acceleration.

Mutation assurance uses five disjoint shards and verifies their complete catalogue against the
reviewed 12,284-name fingerprint before applying the unchanged 85% gate. A missing, failed,
overlapping or incomplete shard cannot establish a passing aggregate result.

Read the repository's [security guidance](https://github.com/kadubon/collective-phase-control-fabric/blob/main/docs/security.md)
and [release readiness report](https://github.com/kadubon/collective-phase-control-fabric/blob/main/docs/release-readiness.md)
before publishing changes.

## 1.0 release qualification

Version 1.0 remains Beta and defines a maintained public API. M8/M9/M10 are
implemented; the release workflow and fresh public-index verification succeeded.
The owner explicitly authorized an administrator review exception and subsequently
waived completed mutation qualification for the 1.0.0 merge, release and PyPI
publication. Local mutation was still incomplete; no passing score is claimed.

All other platform, integration, coverage, security, provenance and protected PyPI
approval checks remain mandatory. The release-only mutation exception is bound to
v1.0.0 and is visibly recorded as waived/skipped, not passed. Normal CI and future
versions retain the complete catalogue and 85% gate. See the
[canonical exception record](https://github.com/kadubon/collective-phase-control-fabric/blob/v1.0.0/docs/mutation-exception-1.0.md)
and [maintained API](Public-API-1.0).

The release run passed 946 tests with 3 existing optional PostgreSQL-configuration
skips, 91.39% overall combined coverage, and 96.16% critical combined coverage.
All 17 critical groups passed their 95% gate. These combined metrics are not
branch-only percentages. Required PostgreSQL integration passed separately.
The native mutation report was incomplete (12,951 evaluated / 4,630 incomplete)
and is not a passing score. The temporary release exception variable was removed
and the PyPI publication switch restored after successful public verification.

For the 1.0.1 patch, follow [Mutation Qualification](Mutation-Qualification-1.0.1).
All physical parts must succeed for the same revision. No interrupted 1.0.0
result can stand in for a missing 1.0.1 result or establish the aggregate score.

The complete 1.0.1 PR qualification passed: all 40 parts, 17,601 terminal mutants,
and an 85.31% score. All 13 required checks passed before the owner-authorized
administrator review exception was used for PR 13. This is not independent review.
