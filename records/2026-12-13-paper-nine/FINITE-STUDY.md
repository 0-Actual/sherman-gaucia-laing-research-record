# Paper Nine · Experiments a reader can repeat

Proverbs 11:1 addresses the use of a dishonest weight. Matthew 7:2 directs attention to the measure we use. For this reading, first name the unit of comparison. A missing exponent, a division carried out before it is earned or a count taken on the wrong side of a map can change the answer.

The page numbers below follow the [October 7 reading](Paper-Nine-QEL-Reading-Edition.html). The computations test particular formulas in the argument. The larger counts report finite runs. The small examples can be carried out on paper.

## 1. How many addresses agree? · pp. 7–8, 46

A group element is a binary vector g. Its sign at x is (−1) raised to the binary dot product of g and x. A test adds such signs with integral weights. Count zero among the matching addresses.

| Test | Printed sufficient dimension | QEL minimum number of matches |
| --- | --- | --- |
| r=2, M=3, b=6 | b>14 is unmet | 1 |
| r=2, M=3, b=10 | b>14 is unmet | 16 |
| r=2, M=3, b=11 | b>14 is unmet | 32 |
| r=2, M=3, b=15 | b>14 holds | 512 |
| r=1, M=5, b=10 | b>31 is unmet | 1 |

For the two-test rows, add the signs of the first three coordinates in one test and the next three in the other. Each difference from zero is −2 times a block weight between zero and three. A multiple of eight forces both weights to vanish. Every remaining bit is free. This exhibits the displayed minima. The degree argument in §3.1 proves the lower bound for arbitrary tests.

At M=5 take ten generators in one block. The difference −2j is divisible by 32 only when j=0 among the possible weights. This refutes the lost-superscript reading b>r(2M−1). The printed statement uses 2^M and survives this example.

For a finite exhaustive check modulo eight, subtract the trivial value. Singleton monomials then have coefficients in {0,2,4,6}, pairs in {0,4}, and terms of higher degree vanish. These choices are realizable by products of 1 minus a generator. For b from one through four enumerate the resulting 4^b · 2^binom(b,2) functions. All 16,932 meet the degree-three bound, with equality in minimum weight at each dimension. A separate scan of 60 disjoint-block constructions evaluated 809,910 addresses.

## 2. Exact conductor precision · p. 23

Reduce modulo 2^i and discard every term of degree i or greater. Begin at 1+t and square until the answer first equals one. For i=5, the fourth coefficient of (1+t)^64 is 635376, congruent to 16 modulo 32. Squaring once more gives one in the truncated ring. The order is 128.

The reading derives the least exponent n on 2^n as i+⌊log₂(i−1)⌋ for i≥2. At i=1 it is zero. Repeated squaring agreed for every i from 1 to 128. This concerns the scalar alone.

## 3. Two kinds of local precision · pp. 29–35

At ℓ=23 and retained precision 2³ we have ℓ²=529≡1 modulo 16. Yet ℓ(ℓ+1)/2=276≡4 modulo eight. Satisfying the pairing congruence cannot replace the separate requirement on ℓ+1. This example isolates arithmetic divisibility. It does not assert every derivative-prime hypothesis.

For an odd integer ℓ set D equal to the weighted sum of powers 1 through ℓ of a cyclic generator, with the exponent as weight. Multiplication by the generator minus one gives coefficients ℓ,−1,…,−1 after wraparound. This was checked for 256 odd parameters. In the formal ring F²=aF−ℓ, multiply (F−a)(aF−ℓ−1). The result is a−(ℓ+1)F for 16,640 parameter pairs in the finite scan and by direct expansion for all such parameters.

For a nonprimitive vector (8,0) the vector (0,1/8) costs a denominator but the two-column determinant is one. An integral second vector could never give that determinant. The exterior volume test covered 13,600 scaled vectors.

## 4. Two different losses · pp. 43–47

Modulo 16 the Laurent inverse of t²+2 is t^(−2)−2t^(−4)+4t^(−6)−8t^(−8). Multiplying back leaves one modulo 16. The final term survives, so the pole bound Mh=8 can be reached. All 192 cases with h from 1 to 8 and M from 1 to 24 reached the scalar bound.

Take c=2 and M=5. Set f=4+16(1−g), d=1, and u=d/f. At the two signs the f values are 4 and 36, agreeing modulo 32. The reciprocal difference is −2/9, of valuation 1=5−2·2. This realizes the two losses for one pair. With a second free bit another nonzero address can agree exactly. The individual-pair formula held for 1,617 choices with 0≤c≤32 and c<M≤65.

## 5. A joint divisor and a changing parity · pp. 50, 62–65

If d=3 and b=5, imposing d² and b as divisors requires 45. The integer 15 passes the wrong test db. With d=b=p, db happens to agree with the correct p², while d²b would demand p³. These two examples expose different mistakes.

Now use b₀=1, b₁=a−κ and b_(s+1)=ab_s−p b_(s−1). At p=5,a=0,κ=1 the terms begin 1,−1,−5,5. The half-differences −1,−2,5 alternate in parity. Their increment modulo two is (p+1−a)/2=3 modulo two. For κ=0 one cannot halve the differences. The check used 176,580 recurrence positions, including the separate odd-difference branch, over formal odd moduli and even traces. These parameters need not come from actual elliptic curves.

## 6. Forests and a simultaneous choice · pp. 69–74

Take one internal vertex connected to two terminals. Over the binary field the grounded matrix is [0]. Its determinant is zero and its adjugate is [1]. The two one-edge forests cancel in the constant coefficient. Keeping both edges gives the single pair term. Using an inverse would fail.

For three internal vertices and three terminals, choose any subset of the three possible interior edges and nine possible interior-to-terminal edges. For each of the 4,096 graphs, enumerate acyclic edge subsets with at least one terminal per component. Count modulo two those with separate terminals, then those joining each specified pair alone. Compare these four parities with the grounded determinant and three bordered minors. All matched, including the 2,304 singular cases. The separate matrix test examined 3,066 restrictions of the three programs for dimensions one through nine.

For P=z and R=1+z there is no successful common old bit. Their top parts multiply to z² in the ordinary polynomial ring. Give one difference to each factor and both outputs become one. The allocation check examined all 255² ordered pairs of nonzero multilinear polynomials in three variables, with 111,505 surviving top-product monomials.

## 7. A last digit and a last factor · pp. 81–88

At p=3 and a=0 the relation a≡p+1 modulo four holds, but (a−1)(a−p−1)/4 equals one. The stronger congruence modulo eight is necessary for the displayed quotient to be even. Because a−1 is odd, its parity test is exact. The factorization and parity equivalence held in 2,368 formal cases.

For the final product, an order of one could mean orders (0,1) or (1,0). Only the fixed nonzero companion excludes (0,1). The [review notes](REVIEW-NOTES.md) identify which results supply that input and what these calculations leave unproved.
