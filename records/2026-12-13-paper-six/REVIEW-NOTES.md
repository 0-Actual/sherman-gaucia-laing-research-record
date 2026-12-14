# Paper Six · Review of the return argument

**Question from the opening reading.** Proverbs 21:5 and Luke 14:28–33 put the cost of finishing in view. The manuscript reduces one bound to a family of bounds. Can the family come back with the correct row, total scale and smoothness allowance, every time?

## Scope and source

This edition follows OpenAI’s [October 5, 2026 manuscript](https://github.com/openai/math/blob/14ea6cac63e09eabec378c78c21b8c106640cc33/preprints/The-Quasi-Riemann-Hypothesis-October-5-2026/paper2.pdf), 49 pages. The 38 section and subsection headings in the reading were located in that revision. All 51 numbered bibliography entries were located by number in the retained source. The numerical references in the reading use that bibliography. Locating an entry verifies its identity in the manuscript only. No independent review of the cited publications is represented here.

The author’s mathematical claim is a strict common zero-free region with real part greater than 11/12 for finite-order Hecke characters over the stated field, and hence for Dirichlet characters. Source theorem numbers below identify claims of that manuscript. The QEL contribution is the teaching sequence, exposition, worked examples and tests.

## Dependency review

| Pages | Obligation | What can be checked here | What the deduction still uses |
| --- | --- | --- | --- |
| 1–11 | Define the half-plane and explain the proposed reduction | Separate the absolute error, the conductor-independent width and the schematic auxiliary-free comparison | The explicit formula and further arithmetic consequences require their own inputs |
| 11–12 | Deduce Theorem 1.1 from (3.1) | Sample distinct primary primes, bound the puncture, choose the loss for a compact subregion and choose a transform nonzero at a proposed zero | Prime ideal counting, continuation and the premise (3.1) |
| 12–18 | Prove (3.1) from (4.12) | Check conjugations, the inverse substitution, the product XF, both smooth coordinates and the count of b | Primitive Gauss identities, Poisson summation and the smooth separation lemma |
| 18–22 | Establish (4.12) by finite induction | Check both cube thresholds, ε allocation, support enlargement, empty ranges and the strict fall of H | The completed estimate and transfer bound |
| 22–29 | Establish (5.5) | Check the three exceptional branches, the quadratic transform and the repeated-prime reduction | Cusp formulas, the transformation law and the quadratic large sieve |
| 29–35 | Establish (5.11) | Track both diagonals, reassemble signed preimages before enlargement, and check each shifted test | Arithmetic conversions and uniform kernel bounds |
| 35–44 | Supply the arithmetic and theta identities | Follow the Jacobi unit, ray factors, local exponent, scalar and contour shifts | Reciprocity, cited automorphy, cusp and Bessel identities, and analytic continuation estimates |
| 44–46 | Separate and recombine smooth tests | Check the two-dimensional integrability threshold, common majorant and total mass | Fourier inversion and the assumed uniform row bounds |

The recursive call is on a smaller induction level. Under H≤ΣD^(−κ), every retained return has H′<H D^(−2κ). The ratio bound preserves the hypothesis. The new product is at most the old column length. The order grows by m↦4m+12, or more if the completed estimate requires it, for a bounded number of levels depending on C₀ and κ. Neither input to this step calls on the desired zero-free conclusion.

## Readings resolved from the printed formulas

- In (5.7), the factor D^ε multiplies the entire parenthesis. The long supremum therefore carries the allowance for logarithms.
- In (4.3), G uses the conjugate of χ(4). The last part of Appendix A.1 conjugates G(a) in the inverse-class formula. At 1+3ω the value is iω.
- In (7.1), the y-character carries the bar. In (7.6), the second coefficient carries it. The condition on w in the preimage calculation is needed even when the exclusion will later be removed.

These are checks of the printed text. No amendment of the source manuscript is proposed.

## Edition design and limits

The original six-step overview remains as an entry point. The source has seven numbered sections and two technical appendices. Separating them keeps the theta transformation, the two Poisson sums and the kernel argument available for direct inspection. This yields 43 paired studies and 86 context panels, compared with 44 and 88 in the opening volume of this series. The source notices have their own disclosure panel. The original-language and English passages were compared separately against the retained witnesses, with the reading forms in the [source notices](THIRD-PARTY-NOTICES.md).

The [finite study](FINITE-STUDY.md) tests specific failure modes. The independent second reading addressed selected formulas and examples. This edition makes no claim of complete independent peer review, formal verification, or proof of the Riemann hypothesis. The argument stops at an open half-plane. Extending the conclusion to its boundary would require a further argument.
