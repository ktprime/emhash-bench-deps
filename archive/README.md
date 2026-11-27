# Archived Variant Files

This directory contains historical/experimental hash table variant files that are
**not referenced by any active code** (tests, benchmarks, CI, or examples).

## Why These Files Were Archived

During the multi-dimensional improvement assessment (2026-08), an audit found that
`thirdparty/emhash/` had accumulated ~60 variant files (e.g. `hash_table55.hpp`,
`hash_table551.hpp`, `hash_table5o.hpp`, `hash_table60-65.hpp`, `hash_table8v2.hpp`)
and `thirdparty/emilib/` had ~20 variant files — none of which were `#include`d by
any compiled source file.

These files represent historical experiments, optimization attempts, and version
snapshots. They are preserved here for git-history traceability and manual reference,
but are excluded from the active development tree to reduce noise and improve
navigability.

## Directory Structure

### `emhash/` (60 files)

Historical variants of the official `include/emhash/` headers:
- `hash_table2/3/4*.hpp` — pre-v5 implementations
- `hash_table5/55/551...559/5o/5s.hpp` — v5 experiment variants
- `hash_table6/60-65.hpp` — v6 experiment variants
- `hash_table7/71/73/7o/7s.hpp` — v7 experiment variants
- `hash_table8/81/82/83/8_/8o/8v/8v2.hpp` — v8 experiment variants
- `hash_set*.hpp` — historical hash set variants
- `ktprime_hash.hpp` — legacy alias header

**Official versions**: `include/emhash/hash_table{5,6,7,8}.hpp`, `hash_set{2,3,4,8}.hpp`

### `emilib/` (20 files)

Historical variants of the SIMD-accelerated `emilib` implementations:
- `emilib.hpp`, `emilib2.hpp`, `emilib3*.hpp` — old namespace versions
- `emilib2{f,m,q,s,sm,so,ss,os,ox,o2}*.hpp` — optimization experiment variants

**Official versions**: `include/emilib/emihmap{1,2,3,4}*.hpp`, `emihset{2,3}.hpp`
**Active experiment files** (kept in `thirdparty/emilib/`): `emilib2o.hpp`,
`emilib2o_opt.hpp`, `emilib2o_v2.hpp`, `emilib2ss2.hpp`, `emiset2.hpp`, `emiset2s.hpp`

## Restoring a File

If you need to use an archived variant (e.g., for a historical comparison benchmark):

```bash
git checkout HEAD~1 -- thirdparty/archive/emhash/hash_table551.hpp
# or move it back:
mv thirdparty/archive/emhash/hash_table551.hpp thirdparty/emhash/
```

## Audit Method

The audit was performed by grepping all `.cpp`/`.hpp` files in the repository for
`#include` directives referencing variant filenames. Only files with zero active
references were moved here. The audit command:

```bash
grep -rn '#include.*hash_table5[0-9]\|#include.*hash_table6[0-9]\|...' --include='*.{cpp,hpp}' .
```
