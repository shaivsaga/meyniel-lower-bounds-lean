# Cop-number lower bounds for Meyniel's conjecture

This repository provides a standalone Lean 4 / Mathlib formalization of three cop-number lower bounds complementary to Meyniel's conjecture: the **Aigner–Fromme** minimum-degree bound for graphs of extended girth at least $5$ (`girth_five_lower_bound`), the exact cop number $q$ of the affine point-line incidence graph over a field of order $q$ (`affine_exact`, following Baird and Bonato), and prime-order clique expansions covering every vertex count $n \ge 8$ (`all_orders`). Meyniel's universal upper bound remains open; see [PALOMAR-2026-11-22-000011](https://palomar-registry.org/entry/PALOMAR-2026-11-22-000011) and [PALOMAR-2026-11-26-000031](https://palomar-registry.org/entry/PALOMAR-2026-11-26-000031) for upper-bound formalizations.

## Formalized declarations

| Kind | Declaration |
| --- | --- |
| Theorems | `MeynielConjecture.meyniel_conjecture.variants.girth_five_lower_bound`, `MeynielConjecture.meyniel_conjecture.variants.affine_exact`, `MeynielConjecture.meyniel_conjecture.variants.all_orders` |
| Definitions | `MeynielConjecture.Step`, `MeynielConjecture.CopsCatchWithin`, `MeynielConjecture.CopsWin`, `MeynielConjecture.copNumber`, `MeynielConjecture.affineOn`, `MeynielConjecture.affineGraph` |

## Verification

Run `./verify.sh` at root (`v4.33.1`) or inside `palomar/` (`v4.35.0`) after `lake exe cache get`. Licensed under the Apache License, Version 2.0.
