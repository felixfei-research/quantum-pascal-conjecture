# Quantum Pascal verification

The project proves Gutiérrez–Krattenthaler Conjecture 2 in the [original rational character order](https://arxiv.org/html/2509.22648v1). The main declaration is `QuantumPascal.paper_conjecture_two`; `QuantumPascal.strong_schur_log_concavity` gives the zero-extended integer-parameter form.

## Run

Install [Elan](https://github.com/leanprover/elan), Git, Python 3, and Bash. From this directory in a fresh checkout:

```sh
bash verify.sh
```

The script fetches the required Mathlib cache, checks dependency revisions, builds the local library, and runs [Audit.lean](Audit.lean). Its final line starts with `PASS`. [lean-toolchain](lean-toolchain) selects Lean 4.24.0; [lake-manifest.json](lake-manifest.json) pins Mathlib to [f897ebcf72cd16f89ab4577d0c826cd14afaafc7](https://github.com/leanprover-community/mathlib4/commit/f897ebcf72cd16f89ab4577d0c826cd14afaafc7) and fixes the remaining dependencies.

## Proof map

| Part of the argument | Source |
| --- | --- |
| Original statement and boundary conventions | [Concordance.lean](QuantumPascal/Concordance.lean), [Diagonal.lean](QuantumPascal/Diagonal.lean) |
| Character positivity | [SingleEntry.lean](QuantumPascal/SingleEntry.lean) |
| Centered product identity | [Pfaff.lean](QuantumPascal/Pfaff.lean) |
| Aligned expansion and Euclidean descent | [Expansion.lean](QuantumPascal/Expansion.lean), [Descent.lean](QuantumPascal/Descent.lean) |
| Signed-shift identity and counterexample | [SignedProduct.lean](QuantumPascal/SignedProduct.lean) |

[QuantumPascal.lean](QuantumPascal.lean) imports the full project. The [recorded build](logs/clean-build.log) and [axiom audit](logs/axioms.log) accompany the [preprint](https://doi.org/10.5281/zenodo.24681495). The audit checks the named declarations against the standard Lean axioms `propext`, `Classical.choice`, and `Quot.sound`.
