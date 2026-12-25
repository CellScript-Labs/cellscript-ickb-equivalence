# iCKB regression baseline for CellScript 0.40

This directory pins measured behavior for regression tests. Its status is
`NOT_PROVEN` and `production_equivalence_claim` is false. The production
gate still checks the [historical matrix](../matrix.json), its
[claim manifest](../claim_manifest.json) and the original binaries.

## Reproduction

Use a clean compiler checkout at `fcd91aa246ba537d6feba70595b44e28a5841189`
with its pinned benchmark commit `181a0079ec30287afe6ef49bfc643a4190e5df1d`.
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

Compared with the previous 0.40 regression, all 187 primary CellScript
artifact hashes and all 37 measured successful transaction costs changed.
The original side also executes CellScript harness helpers. Their load
segments now exclude 128 header bytes each. The original side used 32 fewer
cycles in 32 single-helper cases and 64 fewer in five two-helper cases.
The test checks that exact difference against the historical matrix.

Four owned-owner fixtures changed with their related Type hashes. The
two-receipt wrong xUDT binding case changed its first CellScript failure
from 48 to -52. The input group returned 48 and the output group returned
-52 independently. The output group now sorts first by Script hash.
Original iCKB returned 11 in both regressions. No acceptance outcome changed.
