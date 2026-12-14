# Paper Six · Five attempts to break the calculation

Proverbs 18:17 invites a second examination. Acts 17:11 describes hearers who checked what they were taught. Here the examination begins by choosing something that should fail if a condition is removed. The reader can reproduce each test from the ranges below. The examples use the notation of the [reading edition](Paper-Six-QEL-Reading-Edition.html).

## 1. A sixth power can vanish

**Before calculating**, try a prime dividing the column. Does the exponent six undo the zero extension?

Represent a+bω by the integer pair (a,b), multiply with ω²=−1−ω and take N=a²−ab+b². For an upper bound Q enumerate both coordinates from −⌊√(4Q/3)⌋ to its positive counterpart. Keep 0<N≤Q. A primary generator has a≡1, b≡0 modulo three. To find primes away from six retain odd primary nonunits in increasing norm and remove multiples of earlier primes of norm at most the square root of the candidate norm. For division by p, multiply by its conjugate and test both coordinates for divisibility by Np.

For each of 59 primary primes up to 300 pair each of the 1,074 nonzero elements through the same norm. Raise the element to the sixth power and evaluate the symbol by modular exponentiation to (Np−1)/6. Of the 63,366 pairs, 1,158 give zero and the other 62,208 give one. Zero occurs exactly at a shared prime. A separate test used 14 sample primes with 60<Np≤120 and 36 odd primary columns with 120<Nn≤240. In all 504 pairs the prime factor tests give precisely the same mask.

With ϑ=h/1000 for h from 1 through 100 and residual exponent loss k/2000 for k from 1 through 20, compare 11/12+5ϑ/12+k/2000 with 15/16 by clearing denominators. In 1,264 of 2,000 trials it fails to be strictly smaller, including four equalities. These are unsuitable loss choices for this target. They give no zeros.

## 2. The modulus cannot distinguish opposite phases

**Before calculating**, ask whether an incorrect conjugation can survive an absolute-value test.

For the 23 eligible primes up to norm 100, enumerate one representative of each residue and evaluate χ using the six powers of 1+ω. Sum the exact ring elements χ²(x(1−x)), with zero for x=0 or 1. All 23 Jacobi sums equal −p. At p=1+3ω the predicted G is iω.

Use e(x/p)=exp(2πi b/Np), where b is the coefficient of ω in x times the conjugate of p. Compare the normalized finite transform at each h to γ₁(p) times the conjugate of χₚ(h). For these and the transform checks below, complex numerical agreement uses an absolute tolerance of 2×10⁻¹⁰. All 1,079 frequencies agree. Omitting the bar fails 704 comparisons. In the product γ₁γ₂=−αG, substituting χₚ(4) for its conjugate fails at 18 primes.

There are 506 ordered distinct prime pairs. For each, compare the sextic reciprocity ratio with Γ(pr)/(Γ(p)Γ(r)) from (A.1). The ratios agree. In 352 of these pairs the fourth-power twist is nontrivial. The 12 unit classes modulo 4 also give 1,728 triples checking symmetry and multiplicativity in the second argument.

For the inverse in §4 choose five formal primes. At each choose absence, membership in b, membership in e or membership in v. Give h valuation 0, 1 or 2, only 0 when the prime belongs to v. The ten choices per prime give 100,000 reversible assignments. Of these, 67,232 have a prime shared by e and h. A ban on that overlap would remove admissible inputs.

## 3. An extra coprimality condition breaks inversion

**Before calculating**, let a total cube index contain p². The divisor p and the complementary factor p can coincide.

In three formal prime positions choose cube exponents 0 to 3 and a binary exclusion mask. Sum (−1) to the number of selected prime divisors over all squarefree divisor choices, with the mask applied to each of the divisor and its complement. The coefficient is one only for the empty total cube and zero otherwise in 512 trials. Omitting just the divisor mask changes 19 outcomes.

Take integers 1≤H≤40, 1≤X≤56, 1≤F≤6 with H≤XF and trial norm b from 1 to 5. These are formal positive scales. Compare b³ with min(X,X²/H²). There are 13,290 short cases, 28,634 long cases with X/b³≤1 and 16,071 other long cases. On the last group check H/(b³F²)<H(H/(XF))². All pass. The left side reaches one or more in 3,537 cases. This is an upper bound on a possible row, with no assertion of arithmetic support.

## 4. Only the conjugated multiplier gives the quadratic twist

**Before calculating**, put j=1. Would changing the multiplier sign still give a quadratic character?

Use the nine eligible primes through norm 31 and all six exponents j. Compute the coefficients C in (A.5) by summing directly and invert them at every residue. All 990 numerical reconstructions agree, including the zero frequency of the unit indicator.

For each v=1,2,3 put σ=λ²v and ε=−(λ³vσ)⁻¹ modulo p. For each residue x sum C(h)χₚ(σh)^(−2)e(εh⁻¹x/p) over nonzero h. Compare with χₚ(σ)^(−2) times the unit factor in (A.12) times Bₚ,ⱼ(x). The 2,970 sums agree. Replacing only the multiplier exponent −2 with +2 changes 2,766 results.

For j=4 choose the exponent of n in {0,1} and of b in {0,1,2,3,4}. Dropping the guard p∤n on the last branch double counts 36 of 90 cases. With a binary exponent in t and exponent 0 through 8 in g, excluding simultaneous zeros, 225 branch choices satisfy the local cost limit. A separate squareful-row test used exponents 0 through 39, a binary f exponent and six unit phases plus the nonunit case. All 560 comparisons agree, including 266 with a shared prime in s and the square root v.

## 5. Sum the signs before taking the magnitude

**Before calculating**, try a prime dividing f′ but missing from k′. It must disappear from the grouped expression.

Choose four prime positions. At each assign the prime to neither index, r, or f′. Independently choose its k′ valuation from 0,1,2. For neither index the weight list is [1]. For r it is [1,1]. For f′ use [1,−1] when absent from k′ and [1,1,−1] when present. Multiply entries across positions and sum each output’s list. There are 83,521 assignments and 6,561 outputs. Exactly 2,465 sums vanish. Using magnitudes instead of signed weights changes 5,265 sums. The correct result is zero unless f′ divides k′, in which case it is two raised to the number of prime factors of r.

Use the following integer ranges for a separate scale test. H runs from 1 to 21, L from 1 to 49, F from 1 to 5. For each triple take both Σ=max(H,LF) and Σ=H+LF. Let r run from 1 to 7 and f from 1 to 9 as trial norms. Let R and F′ be the greatest powers of two at most r and f respectively. Put K=HL/(ΣFr²) and skip K<1.

- The 22,652 cases with f≤K satisfy the three return inequalities, the support ratio and X′/r≥FΣ/H with X′=L/(RF′). Each satisfies (ΣR/L²)R(L/R)²=Σ.
- Among the other 48,790 cases, 9,674 have X′/r<1. These would cross the admissible boundary if the divisibility bound were discarded.

Finally, for each m from 0 to 31 two applications of the order map m↦2m+4 give 4m+12. For vectors with four total integer coordinates from −3 to 3 and weights a,b from 0 to 3, the weighted Cauchy difference equals ab times the squared distance in 38,416 trials, including 17,248 equalities.

The finite grids expose particular failures. They leave the stated analytic hypotheses and all unbounded ranges to the argument and its sources.
