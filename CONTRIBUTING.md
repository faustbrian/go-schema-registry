# Contributing

## Before Editing

1. Read [`AGENTS.md`](AGENTS.md) and the affected module's docs.
2. Run focused standalone Go tests for the affected package.
3. Preserve unrelated work and generated/corpus provenance.

## Changes

Keep commits focused and conventional. Update every affected changelog with
the behavior and migration impact. Public API changes require compatibility
evidence and documentation. Specification behavior requires a decision record,
fixture coverage, and interoperability evidence.

New direct dependencies and dependency updates must follow the
[dependency governance policy](AGENTS.md#dependencies-and-supply-chain). Package-local
update bots are forbidden; the root policy owns every module and action update.

Specification-backed changes must follow the
[specification governance contract](AGENTS.md#design), update
the affected stable decision entries, and complete the Specification Decisions
section of the pull request template. An unresolved interpretation or stale
source pin is release-blocking; peer behavior cannot silently select policy.

Review the affected decision register before changing observable behavior:
[core and formats](docs/specification-decisions.md),
[Confluent](providers/confluent/docs/specification-decisions.md), or
[AWS Glue](providers/glue/docs/specification-decisions.md).

Mutation testing is optional and local, not a required PR status.

Do not add machine-specific paths, bypass flags, broad mutation exclusions, or
aggregate quality metrics that hide a failing package.

## Verification

Use Go 1.27.2 for verification; all public module minimums remain Go 1.27.0.
Standalone untagged tests need no sibling repositories:

```bash
GOWORK=off go test ./... -count=1 -timeout=3m
```

Run the same command from an affected provider module. No module declares an
external service; `scripts/check.sh` sets the `integration` tag, which drives
Glue's actual SDK against a faithful local Smithy service without AWS
credentials. This does not certify a live cloud account or Confluent
deployment.

`scripts/check.sh` runs the same checks as CI: `go vet`, `go test -race`, the
glippy lint configured in `.glippy.toml`, govulncheck and gosec. Tool versions
are pinned in `tools/go.mod`, so the Go toolchain is the only prerequisite.
Run one step with `scripts/check.sh test` (or `vet`, `lint`, `vuln`, `gosec`).
`API_BASE=<commit> scripts/check.sh api` fails on incompatible API changes
since that commit; CI runs it against the pull request's base.

CI also runs a 100-iteration fuzz smoke for all eight fuzz targets, and the
386 Protobuf machine-integer admission regression in its own job. Normal Go
tests execute saved fuzz seeds, not active exploration. Select one changed
target for a two-second active run:

```bash
GOWORK=off go test . -run '^$' -fuzz '^FuzzCompileDefinitions$' -fuzztime=2s -timeout=2m
```

glippy accepts the existing findings recorded in each module's `.glippy-baseline.json`; new
findings fail. Fix a finding, or suppress it inline with
`//glippy:ignore <rule> <reason>`. Regenerate the baseline after fixing
findings with:

```bash
GOWORK=off go tool -modfile=tools/go.mod glippy lint --config=.glippy.toml --generate-baseline=.glippy-baseline.json ./...
```

Secret scanning runs gitleaks with `.gitleaks.toml`. Reviewed false positives
go in `.gitleaksignore` as exact finding fingerprints.

Agent-run Go commands must use and remove a task-owned disposable `GOCACHE`.

The provider service and wire checks are not part of CI; run them on request
from the repository root:

```bash
(cd providers/confluent && ./scripts/check-confluent.sh)
(cd providers/confluent && ./scripts/check-wire-reference.sh)
(cd providers/glue && ./scripts/check-wire-reference.sh)
```

The Confluent service check needs Docker, curl and its pinned Kafka and Schema
Registry images; both Java wire comparisons need Docker, the pinned Maven
image and artifact access. `make -C providers/confluent -f
verification/package.mk confluent-interoperability` and `make -C
providers/glue -f verification/package.mk glue-interoperability` run the same
scripts. Glue's optional `liveintegration` check is
separate read-only caller-selected AWS access, never ordinary CI. Use
[RELEASING.md](RELEASING.md) for explicit module-selected rehearsal and
deliberate publication. Report every unavailable or failed selected check.

## Adding A Module

Follow [repository structure policy](AGENTS.md#repository-structure). New modules
require an explicit purpose, ownership boundary, dependency review, full
quality gates, documentation, changelog, license, security policy and
compatibility plan.
