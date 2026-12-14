# Paper XII · Review notes

## Source fixed for this edition

OpenAI, [The mean analytic rank of quadratic twists of elliptic curves](https://github.com/openai/math/blob/14ea6cac63e09eabec378c78c21b8c106640cc33/preprints/The-mean-analytic-rank-of-quadratic-twists-of-elliptic-curves-October-6-2026/paper.pdf). The cover reads October 6, 2026. The linked catalogue entry is item 12 in review order. The copy used has 41 pages and 549,633 bytes. Its length and SGL Prime C059 file fingerprint match the retained entry.

`sglp3:b2b512:v1:file:46006527d6b561a0be326e068650411abcb3db98aeece7db7b4acb9e3dbce49bcade5f49a610c2357d823c615112ac060e9b31f397f877f1d14be5e9c1d2bf0a`

The date identifies the manuscript. It does not establish the date of first public availability. The following companion, dated October 7, appears as [12] on page 41. The order of those dates supplies no evidence of priority or dependence beyond the explicit citation.

## What supports each conclusion

| Argument | Printed pages | Dependency and limit |
|---|---:|---|
| Theorem 1.2, weighted analytic tail | 5–38 | Reduction, the comparison and moment bounds of §3, the weighted identities of §4, model estimates of §5 and the counting and Jensen arguments in §§6.1–6.3. The analytic density theorem is not required for this step. |
| Theorem 1.1, analytic mean | 38–39 | Add the two signed squarefree densities of [12, Theorem 1.2]. Hold the rank cutoff fixed through the height limsup. Only then send the cutoff to infinity. |
| Corollary 1.3, algebraic moments | 39–40 | Use the same densities, agreement of analytic and algebraic ranks at density one from [12], and [9, Theorem 1.4] with the indicated specialization. The moment order or exponential parameter stays fixed. |

[12] is OpenAI’s *Goldfeld’s analytic density conjecture and the 2-converse for elliptic curves*. [9] is Peter Koymans and Alexander Smith’s *Tamagawa ratios and unbounded Selmer moments*, version 1, as cited in the source. All 19 bibliography numbers refer to the original list on pages 40–41. No separate verification of the external bibliography is claimed.

## Checks that changed the teaching

- In §3.3 an exercise assumed eight available primes in [32,64]. The actual list before any exclusions is 37, 41, 43, 47, 53, 59, 61. With U/M=1024 the squared-norm cost is 1024/7 if all seven can be used. The hypothetical eight-prime cost 128 understates it.
- In §4.1 an exercise meant to detect omission of |x| gave two inactive inputs at v=1/4. With threshold 1 and factors 17/8 and 2, use v=49/100. The products 833/800 and 49/50 now lie on opposite sides.
- In §5.3 the small-prime lower bound on printed page 32 uses modulus bars around a complex quotient. Plain-text extraction can drop them. The printed display confirms them.
- In §6.1 the fixed value c is χ_d(2). The sign of d, this local value and the root number serve distinct purposes.

These checks refine examples and guard against reading errors. They do not allege an error in the manuscript.

## Review boundary

The seven chapters cover the mathematical sections and cite the printed locators. The 106 passage panels contain 312 original-language and English verse pairs counting repetitions, with 42 distinct verse references. The text comparison accounts for the two Hebrew readings described in the notices. All 128 internal links resolve. Static layout samples were inspected at narrow and wide widths. Interactive behavior across devices remains untested.

Fifteen finite calculation sets were rerun and matched their saved results in the same environment. This verifies reproducibility there. In particular the induction and uniformity in §3, the analytic estimates over the entire stated range, and the cited theorems still require independent mathematical scrutiny. The examples do not certify any claimed resolution for all elliptic curves. Fingerprints identify files for comparison and do not authorize publication.
