# Paper XVI · Six checks readers can repeat

Work with formal variables x,y over algebraically closed k of characteristic p and put C=k(x,y)ᵖ, except where a finite coordinate field is specified. The finite calculations use prime-field coefficients. Each set reproduced its recorded output in a second run.

## 1 · Monomial classes

For p=2,3,5,7,11 form every ordered pair (a,b),(c,d) with entries from 0 through p−1. These are the logarithmic derivative columns of xᵃyᵇ and xᶜyᵈ. Compare ad−bc modulo p with linear dependence. For each p there are p² zero-first-column cases and p(p²−1) additional zero determinants. Of 17,764 pairs, 2,014 gave zero and 15,750 gave nonzero values. A nonzero value rules out a zero symbol. No converse is inferred from one vanishing determinant.

## 2 · Product and relation checks

At the same primes apply x∂/∂x and y∂/∂y separately to each monomial product in check 1. Compare the expanded derivative with the sum obtained by differentiating one factor at a time. All 35,528 comparisons agreed. Next form f=xᵖy+i+jx²y+k′xy³ with each of i,j,k′ in the prime field. Skip f equal to 0 or 1, which removes two triples when p=2. Compare the two orders of differentiation. Form the determinant of the derivatives of f and 1−f before division. All 1,832 eligible triples gave commuting derivatives and determinant zero.

## 3 · Matched and unmatched powers

For p=3,5,7,11,13 take n,m from 1 through p−1. Let r,s be their respective inverses in that range modulo p. Set U=(1+xⁿ)ʳ, V=(1+yᵐ)ˢ. To test Uᵃ with 1≤a<p, remove the pth-power factor from exponent ar. The remaining exponent e is between 1 and p−1. Its terms have distinct residues 0,n,…,en modulo p with nonzero binomial coefficients. Precisely a=n gives support {0,a}. All 34 single-variable cases agreed.

Use the p² basis monomials over C. Make two lists of columns for j=0,…,p−1,

    x^(p+1−j) y^j      and      U^(p+1−j) V^j.

Each list has the same span as its translated field in Proposition 3.1, including zero. Indeed the extra factors xᵖ and Uᵖ are nonzero scalars, and y/x and V/U have degree p over C by independence and the nonconstant separate coordinates. Reduce exponents modulo p, treating xᵖ and yᵖ as coefficient variables. Evaluate the polynomial coefficient matrix at xᵖ=yᵖ=1. Row reduce modulo p. A surviving minor proves a lower bound on the original rank. A vanished minor alone cannot prove an upper bound.

| p | All ordered choices | Rank 2p−1 at evaluation | Rank 2p at evaluation |
|---|---:|---:|---:|
| 3 | 4 | 2 | 2 |
| 5 | 16 | 4 | 12 |
| 7 | 36 | 6 | 30 |
| 11 | 100 | 10 | 90 |
| 13 | 144 | 12 | 132 |

The 266 unmatched pairs have full rank and hence no nonzero intersection. In all 34 matched cases write nr=1+hp. Use Z=(xⁿ−yⁿ)ʳ. Then Z/x=x^(hp)(1−(y/x)ⁿ)ʳ, and Z/U=(1−t)ʳ for t=(1+yⁿ)/(1+xⁿ). Since (V/U)ⁿ=t^(1+hp), division by the C-scalar t^(hp) recovers t. This explicit nonzero Z gives the missing upper bound of 2p−1, hence intersection dimension one. This argument takes place in the rational field before evaluation. At p=2 there is only one exponent, and 1+x would become a nonunit in this specialization. We excluded that prime here.

## 4 · Graph and shifts

For p=2,3,5,7,11,13 partition nonzero exponent pairs modulo p by proportionality. The corresponding monomials generate the same degree-p subfield exactly in one part, by the monomial basis. Join different parts. Each graph has p+1 parts of size p−1. Check each pair for adjacency or a common neighbor. Across these induced graphs there were 20,979 unordered edges and 1,624 pairs at distance two. A single isolated part with p>2 would have no edges to propagate a scalar.

For Θ=r id use all nonzero r,n,a in the prime field. Expand (x+a)ᵈ with d the representative from 1 through p−1 of nr. Compare its support with {0,d}. Of 3,017 tests, 2,716 failed and 301 passed, exactly when n was the inverse of r.

## 5 · Two axes

After separating the coordinates, enumerate all ordered pairs of permutations fixing 0 and 1 over fields of sizes 3,4,5,7. Use ω²=ω+1 for the field of four elements. The diagonal requires equality of the two permutations. Of 14,441 pairs, 129 passed that test. For every a,t check the image of (t,t+a) and (t,at). Only identity remained in each prime field. Identity and squaring both remained over the field of four elements. For each surviving map test all q² lines y=ax+b and the q verticals by comparing their image point sets with the predicted lines. The slopes and vertical direction give the points at infinity. This tests the coordinate stage after frame normalization.

## 6 · Name the target

At the six primes of check 4 test each monomial xᵃyᵇ for 0≤a,b<p. Multiply exponents by p. Reduction modulo p kills every pair. Reduction modulo p² preserves the distinct images of the original pairs, including 371 nonzero cases across the primes. Next multiply the result by x^(pi)y^(pj) with −p≤i,j≤p. Of 201,801 tests, 3,393 left the projective point unchanged in the target Fᵖ. These have both i and j divisible by p. Removing the multiplier always recovers the original function value.

For f=x^(p^e) with 0≤e≤6 compare the order at x=0 against pᵐ for m=1,…,9. Exactly m≤e work, with explicit root x^(p^(e−m)). The larger values fail by the order. This checks one family in Lemma 5.2. See the [review notes](REVIEW-NOTES.md) for the limits of this evidence.
