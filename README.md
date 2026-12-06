# An Explicit Re-Derivation of the Density-Dependent Quantum Bound for CNF-SAT

**Author:** Yue Wang

**Status:** preprint / expository note — not peer-reviewed.

## Summary

The density-dependent quantum upper bound for general CNF-SAT is due to
Dantsin, Kreinovich and Wolpert (ACM SIGACT News 36(4):103–108, 2005;
SAC 2006, pp. 1640–1644). They obtain
$T_Q = 2^{(n/2)(1-1/\Theta(\log(m/n)))}$, with a stronger constant than the one proved here.

This note gives a self-contained alternative derivation of a weaker, fully explicit version:
$$T \le \mathrm{poly}(L)\,2^{\,n(1/2-1/(64\log_2(m/n+2)))}.$$
The proof composes the Calabro–Impagliazzo–Paturi width reduction with Schöning's
algorithm via amplitude amplification.

**Technical content.** Finite-precision random sampling with pointwise domination;
leaf count and error budget of the reduction tree; uniformity and online classical-control
costs of the quantum algorithm; input encoding and polynomial absorption; a formal conversion
lemma for the fixed-density QSETH format; and a restricted, conditional barrier for the
Schöning-type width-reduction route.

**Non-claims.** No new asymptotic result, no improvement of the prior constants, no proof or
refutation of the basic QSETH, no lower bounds for general quantum $k$-SAT, and no hardware claims.
The manuscript states this explicitly throughout.

## Contents

| Path | Description |
|---|---|
| `paper/manuscript-final.pdf` | final PDF (16 pages) |
| `paper/manuscript-source.tex` | LaTeX source |
| `paper/references.bib` | bibliography |
| `audit/proof-audit-report.md` | independent proof audit with VERIFIED/PLAUSIBLE statuses |
| `audit/literature-comparison.md` | item-by-item comparison with Dantsin et al. |
| `audit/contribution-and-novelty-statement.md` | honest contribution statement |
| `audit/response-to-potential-reviewers.md` | pre-emptive responses to likely objections |
| `audit/submission-checklist.md` | venue/format/type checks |
| `audit/reviews/` | internal simulated reviews and editor decision (not external peer review) |

## Build

The manuscript builds with [Tectonic](https://tectonic-typesetting.github.io/):

```
cd paper
tectonic -X compile manuscript-source.tex
```

The first build downloads the required TeX packages. The PDF in `paper/` is the compiled output.

## Citation

See `CITATION.cff`. Until the authors finalize author identifiers, cite as:

```
Yue Wang. An Explicit Re-Derivation of the Density-Dependent Quantum Bound for
CNF-SAT, with a Note on QSETH at Bounded Density. Preprint, 2026.
```

## Prior work (DOIs / identifiers)

- Dantsin, Kreinovich, Wolpert, *On quantum versions of record-breaking algorithms for SAT*, ACM SIGACT News 36(4):103–108, 2005 — 10.1145/1107523.1107524
- Dantsin, Wolpert, Kreinovich, *Quantum versions of k-CSP algorithms...*, SAC 2006 — 10.1145/1141277.1141663
- Dantsin, Wolpert, *An improved upper bound for SAT*, SAT 2005, LNCS 3569:400–407 — 10.1007/11499107_31
- Calabro, Impagliazzo, Paturi, *A duality between clause width and clause density for SAT*, CCC 2006 — 10.1109/CCC.2006.6
- Schuler, *An algorithm for the satisfiability problem of formulas in CNF*, J. Algorithms 54(1):40–44, 2005 — 10.1016/j.jalgor.2004.04.012
- Schöning, *A probabilistic algorithm for k-SAT and constraint satisfaction problems*, FOCS 1999 — 10.1109/SFFCS.1999.814612
- Ambainis, *Quantum search algorithms*, ACM SIGACT News 35(2):22–35, 2004 — 10.1145/992287.992296
- Boyer, Brassard, Høyer, Tapp, *Tight bounds on quantum searching*, 1998 — arXiv:quant-ph/9605034
- Buhrman, Patro, Speelman, *A framework of quantum strong exponential-time hypotheses*, STACS 2021 — 10.4230/LIPIcs.STACS.2021.19
- Aaronson, Chia, Lin, Wang, Zhang, *On the quantum complexity of closest pair and related problems*, CCC 2020 — 10.4230/LIPIcs.CCC.2020.16
- Chen, Chen, Kumar, Patro, Speelman, *QSETH strikes again...*, APPROX/RANDOM 2025 — 10.4230/LIPIcs.APPROX-RANDOM.2025.6

## License

No license has been chosen by the authors yet. Until a license is added, all rights are reserved.
Suggested options: CC BY 4.0 for the manuscript text, MIT for scripts.

## Contact

Please open an issue in this repository.