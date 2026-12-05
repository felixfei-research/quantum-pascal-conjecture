# Joint extremal rigidity

2026-12-05. This record continues `dd01b1d4cfb76f3ea50fc988d9c462f42fc577ef` and synchronizes the [Yang joint extremal package](https://github.com/felixfei-research/yang-conjecture/tree/90ef1a48fd45656323f173bd406ee4f0972dc0f7/2026-12-05/joint-extremal-rigidity) at immutable commit `90ef1a48fd45656323f173bd406ee4f0972dc0f7`.

The released quantum Pascal theorem, original attribution to Felix Dongting Fei and Chenxi Shan, Lean sources, and recorded build remain intact. This update records research interfaces and adds no formal declaration.

## Coherent sums of occupancy spaces

For `V=C^{2(k+l+h)}`, the original exterior-product constant is
\[
Y(k,l,h)=\frac{(k+l)!(k+h)!(l+h)!}{(k+l+h)!k!l!h!}.
\]
The new integer local estimate gives the complete-partner squared capacity `(6/5)^{l+h}` on each arbitrary-dimensional fixed single-occupancy space. It permits arbitrary entanglement in that first-input space and an unrestricted independent complex partner.

More generally, actual orthogonal projections satisfying
\[
\sum_s w_sP_{H_s}\succeq\eta P_W
\]
transfer the full capacities `κ_s` to the entire coherent span:
\[
K_W\le\frac{\sum_s w_s\kappa_s}{\eta}.
\]
A single Riesz contraction vector preserves overlap and all interference. For common orbital coordinates, up to `floor(Y(k,k,k)/(36/25)^k)` complete occupancy spaces can be added coherently at the original balanced constant. This gives 73 spaces for degree 24 in dimension 72, 184 for degree 28 in dimension 84, and 468 for degree 32 in dimension 96.

The corresponding CLR interface is the full compressed inequality `P_W Γ_{2k}(ρ)P_W≤K_WP_W` for every parent density, with the combinatorial normalization. It retains off-diagonal matrix elements within the joint testing space. No general CLR purity theorem follows from that compression alone.

## Exact common-source relations and method boundaries

At a genuine balanced Euler source, the same two-form creation operator `L` and its adjoint `c` generate
\[
T(L^ra,L^sa,c^{r+s}a)=M\|c^{r+s}a\|^2.
\]
The actual cubic containing one negative degree layer and all corresponding positive layers has been optimized exactly, including every boundary. On every flat paired contact state and its leading two-body mode, deeper single negative layers are strictly weaker than the adjacent layer. The proof uses a factorial recurrence with a positive difference, not finite extrapolation.

The package also proves two all-parameter limitations:

- Even optimal local capacities cannot make a source-independent nonnegative projection cover by complete single-occupancy spaces attain the full balanced Yang constant.
- After substitution of the actual Euler equation, all higher isotropic single-channel Hessian trace inequalities are already strictly implied by ordinary RDM positivity and trace. The one-body channel gives the inherited flat one-body density.

These results do not exclude source-dependent weights, signed cancellations, full cross-channel matrices, or the shared Fock defects. The package explicitly realizes negative multi-layer cross terms at a genuine degree-two global optimum, and separately exhibits a principal-mode saddle and a fixed-basis occupancy-coupled state rejected by the full Euler equation. Their different qualifications are not conflated.

## What remains open

The all-degree quantum Pascal character-order theorem does not automatically imply the operator positivity needed for arbitrary Yang inputs. The two shared-source Fock defects are nonnegative, but their sharp fixed-degree sum has not been bounded below by the required difference.

**The general original Yang conjecture remains open in this work.** The new sharp domains, conditional extremal constraints, and exact obstructions are not a proof for arbitrary coherent forms.

Nine new exact replay entries passed and matched frozen receipts; two inherited common-Fock entries were independently replayed. The analytic proofs carry all infinite quantifiers. The three repositories' 103 existing branches were refreshed and the latest cumulative histories retained. No old large certificate or Lean build was rerun in this update. Full sources and collaboration attribution are recorded in the Yang package.
