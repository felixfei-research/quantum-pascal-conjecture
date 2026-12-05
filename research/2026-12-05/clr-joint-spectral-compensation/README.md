# CLR spectral compensation and exact Pascal inheritance

2026-12-05. This interface update follows CLR f3a9ac177cb8fa74582711658b8e7b39703379a1 and preserves the complete Quantum Pascal parent 04530a67383f3ed8480a8264d1612849328286b9. It adds no Lean declaration, changes no formal proof, and makes no new Lean build claim.

## 1. Sharp conclusions available to the shared program

CLR now covers every reduction order for arbitrary finite-dimensional pure or mixed fermionic states with min(N,d−N)≤22, including all d≤45. Its previously proved two-body bound holds for every particle number. Pure G13 states separately satisfy all internal orders for every N; that structural qualification is not removed.

Sources: [N22 full closure](https://github.com/felixfei-research/carlen-lieb-reuvers/tree/f3a9ac177cb8fa74582711658b8e7b39703379a1/research/2026-12-05/n22-height-closure), [all-N two-body closure](https://github.com/felixfei-research/carlen-lieb-reuvers/tree/f3a9ac177cb8fa74582711658b8e7b39703379a1/research/2026-12-05/sharp-closure), and [G13 closure](https://github.com/felixfei-research/carlen-lieb-reuvers/tree/f3a9ac177cb8fa74582711658b8e7b39703379a1/research/2026-12-05/g13-compensation).

For pure N23 states, the central gaps obey
\[
\Delta_{23,11}=\Delta_{23,12}\ge\frac{29393}{12}(23-P_1).
\]
The exact odd-central Pascal identity is
\[
552g_{23,11}(s)-(552-s(s+1))g_{22,11}(s)=s(s+1).
\]
Its deleted-parent term is nonnegative because the ordinary N22 central theorem has already been proved for every child state. The child does not inherit the extremal assumptions used to prove that mother theorem. This is a forward use of Pascal inheritance, not a circular sharpness argument.

## 2. New shared spectral and moment interfaces

The [joint spectral package](https://github.com/felixfei-research/carlen-lieb-reuvers/tree/f3a9ac177cb8fa74582711658b8e7b39703379a1/research/2026-12-05/joint-spectral-compensation) derives a general zero-weight Jacobi formula from the original GT action and calibrates it independently against the Fischer representation. For every N≥29, its whole-band construction pays all physical blocks with κ≤N/3. It also gives a strictly positive limiting gap on the specified symmetrized highest-weight test vector for every fixed axis ratio 3<x<6. An actual nonaxis family rigorously excludes the particular whole-band and bounded two-scale templates.

The ordinary Q3 kernel has an exact least concave majorant. Together with the same-filter complementary Gram and parent two-body cap, this yields two explicit linear high-Casimir credits. They can be combined with an Euler identity at one actual complete parent stationary point and its own height. The statement is a sufficient tail budget; it does not establish the remaining low-region matrices.

Full-form Gaussian deletion has an exact Wick/CP interface and a complete Slater contact kernel. It must be distinguished from successive one-body deletion. These distinctions matter whenever a Pascal-generated child inequality is used as a parent matrix source.

## 3. Verified scope and remaining gap

The new CLR package actually replayed five exact checks in a clean temporary copy: 309 rational trace comparisons, 68804 raw-CAR integer entries, 61 onebody CAR matrices, 5415 cubic entries, and all 1492 low-shape multiplicities using an independent S3-character calculation.

The complete N105 diagnostic includes 1355 physical blocks and 4359 multiplicities. Even after deeper deletion, Q3 and the strengthened same-height tail budget, its last numerical phase-I value remains about 0.01135738. Both full floating-point dual records are preserved. They are not rational separation certificates and do not constitute a CLR counterexample.

General CLR and general Yang remain open. The Quantum Pascal theorem, its original authorship, and its existing machine-verification claims are preserved exactly. This commit synchronizes the proved interfaces and their limits.
