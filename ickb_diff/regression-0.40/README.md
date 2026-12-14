# iCKB regression baseline for CellScript 0.40

This directory pins measured behavior for regression tests. Its status is
`NOT_PROVEN` and `production_equivalence_claim` is false. The production
gate still checks the [historical matrix](../matrix.json), its
[claim manifest](../claim_manifest.json) and the original binaries.

## Reproduction

Use a clean [compiler checkout](https://github.com/CellScript-Labs/CellScript/commit/cae740f44ecd1664331f320bfbfec4c02bce860b)
with its pinned benchmark commit `9120a799eec0636f863fc11617a6e5f37bae1505`.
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

Against the historical matrix all 187 primary CellScript artifact hashes
changed, 12 CellScript cycle values changed and four owned-owner normalized
fixtures changed with their related Type hashes. The two-receipt wrong
xUDT binding case changed its first CellScript failure from -52 to 48.
The two groups still fail separately with -52 and 48. The transaction
reports the first failing group in Script hash order. Original iCKB
reported 11 in both matrices. The regression test pins the observed error,
cost and artifact for each case.
