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

## 1.0 candidate qualification

The 1.0 target remains Beta and adds a maintained public API. All three milestones
must complete before publication. New critical code must meet the unchanged
coverage and mutation floors with a complete expanded catalogue; the historical
0.7 measurements above do not qualify changed source. Actual Wiki updates, normal
required review/checks, environment approval, OIDC trusted publication and a fresh
public-index installation are prerequisites. No administrator exception is
authorized for this release. See [the candidate API](Public-API-1.0).
