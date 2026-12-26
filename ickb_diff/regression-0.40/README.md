# iCKB regression baseline for CellScript 0.40

This directory pins measured behavior for regression tests. Its status is
`NOT_PROVEN` and `production_equivalence_claim` is false. The production
gate still checks the [historical matrix](../matrix.json), its
[claim manifest](../claim_manifest.json) and the original binaries.

## Reproduction

Use a clean compiler checkout at `3581626c9e3b991f3f291c8fd6a523dee6799476`
with its pinned benchmark commit `d080bf6594e7fab301dcc9422ace792eadb81cd7`.
Run the following command twice from the compiler root.

```sh
cargo test --locked -p cellscript --test ickb_diff measurement::export_candidate_matrix -- --ignored --exact --nocapture --test-threads=1
```

[First](first.json) and [repeat](repeat.json) record the same runner and
inputs. [The matrix](matrix.json) is the first export verbatim. Only 142
pairs of transaction context hashes varied. To recover the second export,
replace each listed scenario's `execution.transaction_context_sha256` with
its value in [repeat-contexts.json](repeat-contexts.json). Serialize with
the exporter's pretty JSON writer and one final newline. The parent test
reconstructs the bytes and checks both SHA-256 digests. Fresh runs compare
every stable field and require both context hashes to have the expected form.

## Scope and observed differences

Each run recorded 37 paired accepts and 150 paired rejects. In 144 cases
the numeric exits differed between original iCKB and CellScript. Rejected
rows with zero reported cycles do not supply a measured rejection cost.

Compared with `d080bf6`, tracking candidate ordinals instead of absolute
output positions changed 65 primary CellScript artifact hashes. Seven
successful transactions cost 36 more cycles each and one cost 72 more.
The 57 changed error descriptions differ only in the script hash in their
documentation URLs. Every acceptance decision and numeric exit stayed the
same as in that regression.

## Earlier baseline transition

The transition from `181a007` to `d080bf6` changed all 187 primary CellScript
artifact hashes and all 37 measured successful transaction costs.
The original side also executes CellScript harness helpers. Their load
segments now exclude 128 header bytes each. The original side used 32 fewer
cycles in 32 single-helper cases and 64 fewer in five two-helper cases.
The test checks that exact difference against the historical matrix.

Four owned-owner fixtures changed with their related Type hashes. The
two-receipt wrong xUDT binding case changed its first CellScript failure
from 48 to -52. The input group returned 48 and the output group returned
-52 independently. The output group now sorts first by Script hash.
Original iCKB returned 11 in both regressions. No acceptance outcome changed.
