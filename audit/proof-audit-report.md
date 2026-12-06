# Proof audit report (final)

Manuscript: An Explicit Re-Derivation of the Density-Dependent Quantum Bound for CNF-SAT, with a Note on QSETH at Bounded Density.
Audit basis: independent re-derivation; numeric checks (proofs/verify_v5_numbers.py); direct reading of prior work (literature/). Status labels: VERIFIED / PLAUSIBLE / UNVERIFIED / INCORRECT.

## Theorem 4.1
Claim: T(F) <= poly(L) 2^{n(1/2 - 1/(64 log_2(m/n+2)))}.
Status: VERIFIED, conditional on Fact 3.1 (Schoening's theorem) with an absolute constant, which is PLAUSIBLE (standard statement; if the constant is 2^{O(k)} it is still absorbed since k=O(log L)).
Checked: parameter definitions; integer rounding; all inequality directions; n,m,L relations and the n>L case (Remark 5.4 with N_0=N_0(c0,d)); extreme densities (m/n<2 and m/n large); polynomial absorption with the true margin 0.0045/x (large margin 0.0045/x, not n/8); degenerate inputs n=0, m=0, m=1.

## Section 5.1 (width reduction)
Status: VERIFIED. Tree structure and branch correctness; path counting over ALL left-branch counts (hockey-stick: sum_{l=0}^m C(l+r,r) = C(m+r+1,r+1) <= (m+1)C(m+r,r)); leaf count sum_r sum_l C(l+r,r) = C(m+q+2,q+1)-1 <= 2^{2M+2}=B; total weighted leaf cost <= (m+1)2^{sn+4M/2^{sk}}; construction/traversal/verification costs <= poly(n,m) Sigma; error budget delta/B with O(M) repetitions; union bound; one-sidedness.

## Section 5.2 (quantum implementation)
Status: VERIFIED (with Fact 3.1 PLAUSIBLE). Pointwise domination of budgeted rejection sampling: nu_c = (1-q_c)U + q_c delta_0, hence nu_c(j) >= (1-q_c)U(j); adaptive product bound for 6N samples; event-level bound p' >= (1-q)^{6N} p; q <= (NMk)^{-3}; (1-q)^{6N} >= 1-6Nq >= 1/2 (Bernoulli); seed length r = N + 6N R (l_M + l_k) = O(N log^2(NMk)) with fixed data-independent bit blocks; trial time poly(N,M,k); reversible simulation only polynomial (Bennett); oracle/phase oracle/inverse uniform; amplitude amplification O(sqrt(1/p')); one-sided verification; online control cost decomposition T_total <= T_tree + sum T_leaf + T_verify + T_ctrl absorbed by Sigma; P-uniformity with respect to circuit size, not L; polynomial space.

## Sections 5.3-5.4 (arithmetic)
Status: VERIFIED. s_k bounds; 2^{s_k k} >= 2^{k/2-1}; k = 2L0+20+2A; Delta cases; constant 0.04026; final 1/64; Remark 5.4 margin and absorption.

## Lemma 6.1
Status: VERIFIED. Conversion poly(L)2^{(1/2-eps)n} -> 2^{(1/2)(1-delta)n} m^{O(1)} with delta=eps/2; cases m=0,1, n=0,1, n,m>=2, finite small n; input encoding m = input clause count, L <= (n+m)^3.

## Proposition 6.2
Status: VERIFIED (conditional). Only for solvers with s_k >= 1/2 - 1/(2(k-1)ln2); sigma range and strict inequalities checked; real Delta handled by m = floor(Delta n) and n -> infinity; not a lower bound for arbitrary quantum k-SAT.

## Overall
The mathematical content is closed under the stated standard facts. Remaining uncertainties are external-textual, not mathematical: exact meaning of O(ln ln m) in DKW05/06 (UNVERIFIED); Schoening 1999 constant (PLAUSIBLE); Bennett 1973 exact overhead (we use only the standard polynomial bound).