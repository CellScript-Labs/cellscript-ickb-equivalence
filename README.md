# CellScript iCKB Equivalence

This repository contains the iCKB equivalence evidence used by CellScript.

It is not a marketing benchmark. It is a set of executable specs, fixtures, original binary references, and reports for checking whether CellScript models the intended iCKB behaviour closely enough to support a production-equivalence claim.

## How To Read This Repository

The [0.40 regression baseline](ickb_diff/regression-0.40/README.md) records
two executions of all 187 cases. Its status is `NOT_PROVEN`. The historical
production checks continue to use `ickb_diff/matrix.json` and its claim manifest.

The active `ickb_specs/*.cell` sources use the Edition 2027 authoring-v17
grammar on the `0.40` branch. They use public resource, invariant, action
and Lock declarations, explicit entry-source
prefixes, inline named Cell output ports, statement terminators, list commas,
`new` value construction and `::<...>` calls.
Bare aggregate targets inherit the invariant scope and explicit views agree with it.
Boolean Lock entries return an explicit success value after their guards.
The parent compiler's `ickb_benchmark` target compiles all three specs and
checks the existing entry/helper inventory (5 tests). This source migration
does not regenerate the historical transaction matrix, original binaries,
cycle reports or production-equivalence evidence below. Those records retain
their stated compiler revision and evidence limits.

The 0.40 security follow-up states each retirement as an explicit destruction
policy: `redeem_mature`, `cancel_order` and `melt_owned_owner` destroy their
inputs with `destroy_singleton_type`, and a resource that a path converts or
retires declares `burn`. The compiler accounts for every consumed value on
each success path; a bare `consume` without a successor is no longer accepted.

## Earlier signature migration

The signature migration used the reference compiler's lossless parser,
exhaustive semantic AST comparison after explicit source-role elaboration,
and migration/formatter idempotence. All three specifications retain identical
assembly before/after signature migration under that reference compiler.
The current compiler retains all 77 action/Lock parameter layouts, with source
provenance made explicit. Limit-order and owned-owner assembly also remain
byte-identical across compiler versions. The iCKB logic's 48-byte token model
does not satisfy the raw-u128 helper's exact 16-byte domain: the current compiler
does not insert that helper as a conservation prelude or claim its evidence.
Its source group aggregates retain their runtime-required boundary. This is
distinct from the signature migration and supplies no new equivalence claim.

The 0.31 cost-backend refresh was measured on September 22, 2026. The matrix
pins the compiler implementation at
[`fe5bc5cd`](https://github.com/CellScript-Labs/CellScript/commit/fe5bc5cdeb9db70d9f9aacdbb657746a9b8f81bc).
Its 187 execution records retain the original Rust-side evidence and the same
accept/reject results. Measured CellScript transaction-success cycles do not
increase. Generated artifact hashes, transaction identities and cycle counts
were refreshed from execution.

The wrong-xUDT-args receipt transaction now reports xUDT exit -52 before the
CellScript exit 48. The pinned verifier orders Type groups by Script hash; the
new ELF changes that order. The parent regression test replays both groups and
requires their original exit codes, with measured cycles of 18,097 and 8,706
respectively. This refresh does not claim that every transaction keeps the
same first reported error after recompilation.

Zero cycles on a rejected transaction in this legacy matrix remain unavailable
measurements. The parent's cost-report v2 separately measures selected-group
nonzero exits and enforces rejection-cycle budgets.

The evidence is organised around behaviour, not speed. A useful row says that an original iCKB binary and a generated CellScript artefact were run against the same normalised CKB VM/testtool scenario, then produced matching accept/reject status with named reject reasons where relevant.

That gives the repository a stricter shape than an ordinary benchmark suite:

- `ickb_specs/` describes the CellScript model surface.
- positive and negative fixtures make accepted and rejected behaviours explicit.
- `ickb_diff/matrix.json` records row-level differential evidence.
- `ickb_diff/claim_manifest.json` declares which rows are allowed to support a production-equivalence claim.
- carried reports explain what is proven, what is supporting evidence, and what remains outside the claim boundary.

Compile success alone is not enough here. A claim row needs executable evidence, original-side evidence, generated-side evidence, matching status, hashes, cycle and transaction measurements, and a clear branch-level manifest entry.

## External Audit Path

This benchmark line grew out of a public Nervos Talk discussion with phroi about using iCKB as a realistic CellScript maturity benchmark. The useful starting point was phroi's cleanup of iCKB artefacts around DAO, header, witness, deployment, replay, and test-suite details:

- [CellScript - A DSL for Cell-Based Contracts, post 18](https://talk.nervos.org/t/cellscript-a-dsl-for-cell-based-contracts/10193/18)
- [iCKB Contracts Revisited: Old Code, New Audit, post 3](https://talk.nervos.org/t/ickb-contracts-revisited-old-code-new-audit/10225/3)

The review flow is:

```mermaid
flowchart TD
    A["Public discussion with phroi"] --> B["Upstream iCKB artefacts clarified"]
    B --> C["Select an iCKB branch or scenario"]
    C --> D["Normalise semantic inputs, capacities, deps, headers, witnesses, and output data"]
    D --> E1["Original iCKB binary"]
    D --> E2["CellScript model and generated artefact"]
    E1 --> F["Run the paired scenario in CKB VM or ckb-testtool"]
    E2 --> F
    F --> G{"Do pass and fail statuses align?"}
    G -- "yes" --> H["Record hashes, exit codes, cycles, tx size, capacity, fees, and reject mode"]
    G -- "no" --> I["Treat as a model gap or out-of-scope row"]
    H --> J["Commit row evidence in matrix.json"]
    J --> K["Map the branch in claim_manifest.json"]
    K --> L["External auditor spot-checks hashes and reruns the gates"]
```

For an external auditor, the intended review is:

1. Read the public discussion and the carried reports under `docs/` to understand the claim boundary.
2. Inspect `ickb_diff/claim_manifest.json` and confirm that every claimed branch maps to committed differential rows, hardening thresholds, or explicit out-of-scope notes.
3. Inspect `ickb_diff/matrix.json` and check that each selected equivalence row contains original-side execution, CellScript-side execution, matching pass/fail status, hashes, cycle counts, transaction size, occupied capacity, fees, and named reject modes where applicable.
4. Recompute or spot-check the hashes for fixtures, original binaries, generated artefacts, and transaction contexts instead of trusting the JSON by inspection.
5. Confirm that paired scenarios keep semantic inputs, capacities, output data, cell deps, header deps, and witnesses aligned, with only the script-under-test code cell or hash differing where the comparison requires it.
6. Run the manifest checker and the Rust differential test from a CellScript checkout with this repository mounted at `tests/benchmarks`.

```bash
cargo run --locked -p cellscript --bin cellc -- \
  verify-ckb-fixtures tests/benchmarks/ickb_diff/claim_manifest.json --json
cargo test --locked -p cellscript --test ickb_diff
```

The forum discussion is useful provenance for why iCKB was chosen and which upstream artefacts made the comparison practical. It is not a substitute for local verification, and it should not be read as phroi certifying the CellScript evidence.

## Repository Map

| Path | Purpose |
| --- | --- |
| `ickb_specs/` | CellScript benchmark specs for the iCKB model surface. |
| `ickb_diff/claim_manifest.json` | The branch-level claim manifest consumed by `cellc verify-ckb-fixtures`. |
| `ickb_diff/matrix.json` | Differential evidence matrix. |
| `ickb_diff/ckb_vm_fixtures/` | CKB VM fixtures for direct pass/fail checks. |
| `ickb_diff/original_binaries/` | Original binary evidence used for comparison. |
| `ickb_positive/` | Accepted model fixtures. |
| `ickb_negative/` | Rejected model fixtures. |
| `docs/` | Carried reports and branch notes explaining the claim boundary. |

## Quick Check

From a CellScript checkout with this repository mounted at `tests/benchmarks`:

```bash
cargo run --locked -p cellscript --bin cellc -- \
  verify-ckb-fixtures tests/benchmarks/ickb_diff/claim_manifest.json --json
```

From this repository alone, keep a neighbouring or otherwise accessible CellScript checkout and pass the manifest path to `cellc` from there.

## What The Evidence Means

The positive fixtures describe behaviours that should be accepted. The negative fixtures describe behaviours that should be rejected. The matrix and manifest connect those scenarios to the concrete iCKB claim surface.

The useful question is not "does this compile?" The useful question is:

```text
Does the CellScript model accept and reject the same cases that the iCKB claim requires?
```

That is why this repository keeps specs, fixtures, binaries, and reports together.

## Start Here

- `docs/CELLSCRIPT_0_17_ICKB_PRODUCTION_EQUIVALENCE_GATE.md`
- `docs/CELLSCRIPT_0_17_ICKB_FINAL_REPORT.md`
- `ickb_specs/README.md`
