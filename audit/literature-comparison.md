# Literature comparison (final)

Table: Dantsin et al. vs. current manuscript.

| Dimension | Dantsin 2005/2006 | This manuscript | Actually new here |
|---|---|---|---|
| Algorithmic framework | Grover amplification of the classical clause-shortening algorithm (DW05) | CIP06 width-reduction tree + Schoening-based quantum k-SAT at leaves | Alternative proof route only |
| Random process | Exponential runs of a polynomial-time randomised procedure S | Reduction tree; each leaf solved by an amplitude-amplified random walk | No new random process |
| Quantum speed-up | Grover/amplitude amplification over runs | Amplitude amplification over trial seeds | Same primitive |
| Density dependence | T = 2^{n(1-1/Theta(log(m/n)))}, T_Q = sqrt(T) | Explicit T <= poly(L) 2^{n(1/2-1/(64 log2(m/n+2)))} | Explicit constant, weaker than prior |
| Exponent constant | about 1/(2 ln(m/n)) | 1/(64 log2(m/n+2)) = about 0.0108/ln(m/n) | Not new (weaker) |
| Input encoding | not spelled out in the short note | explicit n,L relation; n>L case; unused variables | Technical completeness |
| Error probability | not detailed | one-sided; leaf budget delta/B; union bound; sampling domination | Technical completeness |
| Uniformity | not detailed | classical-control model; P-uniform in circuit size; explicit costs | Technical completeness |
| Complexity accounting | T_Q = sqrt(T) with polynomial factors implicit | full accounting: seed length, reversible simulation, online control | Technical completeness |
| QSETH discussion | predates QSETH (2005/2006) | corrected logical relation; formal conversion lemma | New formulation, elementary |

## Answers
1. Fully established by prior work: the density-dependent quantum exponent for general CNF-SAT, including the polynomial-density regime; the algorithmic ingredients (width reduction, Schoening amplification, Grover).
2. Merely reformulated: the fixed-density consequence (natural reading of prior formula entails it); the effect on QSETH's bounded-density restrictions.
3. More detailed proofs: everything in Sections 5.1-5.4 of the manuscript.
4. Genuinely new mathematical statements: none that improve the prior result. The conversion lemma (Lemma 6.1) and the restricted barrier (Proposition 6.2) are elementary statements not explicitly present in prior work.
5. Independent publishable contribution? Not as a research result; at most an expository/verification note. The explicit weaker constant is not an improvement.