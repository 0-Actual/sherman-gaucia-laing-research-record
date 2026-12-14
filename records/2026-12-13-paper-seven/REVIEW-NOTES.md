# Paper Seven · Conditional proof review

Proverbs 11:1 and 2 Corinthians 8:20–21 frame the test of accountability. To compare an upper estimate with a lower one, name the quantity, keep its normalization unchanged, and show why each operation preserves it.

The mathematical source is OpenAI’s [October 1, 2026 manuscript](https://github.com/openai/math/blob/14ea6cac63e09eabec378c78c21b8c106640cc33/preprints/Uniform-exclusion-of-Landau-Siegel-zeros-October-1-2026/paper.pdf). The [reader](Paper-Seven-QEL-Reading-Edition.html) follows all six numbered sections. The references occupy pages 8 and 9. The two bracketed bibliography identifiers used in the reading, [3] and [9], were located among the eleven entries in that manuscript. This checks their placement. The external publications were not independently verified.

## Claim and dependencies

Theorem 1 concerns real zeros strictly between zero and one of primitive nonprincipal real Dirichlet characters of conductor q≥3. The proposed absolute lower bound is on (1−β)log q. Its scale is conductor dependent. No numerical value of the constant, result on all complex zeros or fixed-width half-plane is claimed by this reading.

| Pages | Check | Remaining dependency |
| --- | --- | --- |
| 1–2 | An exception in a window measured by log Q is different from excluding a sequence measured at each conductor. | Classical context and prior results cited in the manuscript |
| 2–3 | The zero sum is subtracted. Keeping β gives an upper bound. Euler coefficients detect positive primes. Subtract conductor primes separately. | The completed logarithmic derivative, pole expansion and Mertens estimate |
| 3–5 | The lattice box count is strict. A nearest point exposes a face, a translate removes its complement, and three affine coordinates isolate one vertex. | Surjectivity and rational independence of the four kernel coordinates |
| 5–6 | The explicit minor and field basis supply those hypotheses. Every selected prefix spans all preceding rows. The weight count controls S₂/S₁ uniformly. | The correspondence with fundamental discriminants and exclusion of the fixed field of conductor eight |
| 6–8 | Hadamard supplies the upper estimate. A triangular operation over the field preserves the determinant. Entrywise divisibility in the order then supplies a lower estimate on the same norm. | Euler’s criterion, strict p>H under unrestricted ties, the prime bias bound and Chebyshev’s estimate |
| 8 | The conductor escapes every bounded set. Fix H, then γ, then let the conductor grow on the hypothesized sequence. Both normalized rounding errors vanish. | Nonvanishing at one for the finitely many fixed characters and the preceding uniform estimates |

The prime argument assumes a proposed exceptional zero. The interpolation and rank argument does not use that zero. The estimates meet on one quarter of the logarithm of the absolute field norm. The contradiction 1≤7/8 belongs to this comparison.

## Additional checks in the QEL edition

The [finite study](FINITE-STUDY.md) gives enough information to reconstruct the determinant examples and degree counts. The 81-row example with larger first exponents first violates the proposed extension to p=H. Independently computed signed products agree. The strict version remains intact. In a separate calculation at the same tied weight, putting smaller first exponents first preserves the determinant. The algebraic reason is the earlier position of every correction.

The alternative multiplier nine is proved using the same sufficient condition as Corollary 4 and a triangular count for Lemma 6. It is a teaching refinement. The printed proof uses 32 and does not require this change. No priority or optimality claim is made.

The six-step opening is followed by six numbered sections. The 23 studies and 46 expandable contexts reflect the length and distinct proof obligations of this nine-page manuscript, compared with 44 and 88 in the opening volume of the series. The notices have a separate disclosure panel. The original-language passages and English readings were checked against their respective retained witnesses. See the [source notices](THIRD-PARTY-NOTICES.md).

The independent second reading covered the local arguments, selected exact calculations and the scope of the teaching edition. This is a conditional exposition with supplementary checks. It makes no claim of machine-checked proof or independent human certification.
