# Response to potential reviewers (pre-emptive)

1. 'The main theorem is due to Dantsin-Kreinovich-Wolpert.' Acknowledged: stated in the abstract, Introduction, Section 2, Section 6.2 and Conclusion. The paper claims no new asymptotic result.
2. 'The constant 1/64 is weaker.' Acknowledged explicitly; a quantitative comparison (factor about 46 in the exponent saving in the polynomial-density regime) is given in Section 6.2.
3. 'Why should this be published if it is weaker?' The paper does not argue for novelty; it offers a self-contained derivation with complete technical accounting (sampling domination, leaf count, uniformity, encoding). The final report states honestly that this is not sufficient for a research venue.
4. 'The QSETH discussion is elementary.' Correct: Section 6.1 is a logical clarification plus a formal conversion lemma (Lemma 6.1), not a new complexity-theoretic result.
5. 'The barrier is conditional and narrow.' Correct: Proposition 6.2 is explicitly restricted to solvers with s_k >= 1/2 - 1/(2(k-1)ln2); Remark 6.3 says it is not a general barrier.
6. 'The fixed-density statement may follow from the prior work.' Discussed in Sections 2 and 6.2: under the natural reading it does; under the literal reading the prior printed formula does not yield a fixed epsilon; the fixed-density priority is marked UNVERIFIED.
7. 'Where is the Schoening constant issue?' Fact 3.1 is stated with an absolute polynomial; the audit labels the absolute constant PLAUSIBLE. If the constant were 2^{O(k)} it would still be absorbed.
8. 'Uniformity?' Section 5.2 uses the classical-control model with P-uniformity in the circuit size (not in L); this is stated explicitly and the online control costs are counted.