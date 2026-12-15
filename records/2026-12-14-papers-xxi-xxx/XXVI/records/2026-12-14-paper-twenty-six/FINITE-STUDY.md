# Paper XXVI · Finite study

The eight exercises below follow the reader. Each states a question before giving a calculation. The counts describe finite tests, including deliberately changed conventions. They measure neither the probability of a theorem nor the reliability of a cited result.

## 1 · One global choice

Deuteronomy 19:15 and John 8:17. Which witness would reveal that individually conjugate choices disagree on multiplication?

For a in {2,3,5}, write d(n)=diag(aⁿ,a⁻ⁿ) and use σ(n,i)=(−1)ⁱd(n) for i modulo two. For both n and m from −7 through 7 the product identity holds in 3·15²·4=2,700 ordered tests. Conjugation of E₁₂ by σ(n,i) multiplies it by a²ⁿ in 90 tests. A signed swap conjugates d(n) to d(−n). Swapping only the value for 2n breaks d(n)²=d(2n) at each of the 42 nonzero choices of (a,n). This is a model of the compatibility requirement.

## 2 · Separate factors, shared frames

Exodus 25:40 and Hebrews 8:5. How can we tell whether two operations still use separate legs?

Take the 17 distinct upper and lower elementary two by two unipotents with entry −4 through 4, counting identity once. For all 289 ordered pairs, the tensor actions X⊗I and I⊗Y commute. On a single leg, 128 of the same pairs fail to commute. For 240 choices of r and exponents the scalar r⁻¹ cancels the extra factor in r^(t+1)r^s.

Restrict the entries to −2 through 2. Let g,h range over these nine matrices, n=1,…,4 and v equal diag(3ⁿ,3⁻ⁿ) or E₁₂. On these 648 cases, conjugation by gh⁻¹ after h reproduces conjugation by g. Using h⁻¹g instead fails in 256. In all 324 frame and exponent cases reversing the cycle loses the factor 9ⁿ on the raising vector. For 9⁴=6,561 choices a,b,x,y the trace of (axb)(ab)⁻¹(ayb)(ab)⁻¹ is the trace of xy. The added unit frame removes the common right factor.

## 3 · Detect an open orbit

Leviticus 19:36 and Matthew 7:2. Which direction contributes to the measured length?

For the homogeneous degree n representation in two variables, the weight of x^(n−j)yʲ is n−2j. Raising x∂/∂y maps a weight-zero monomial onto a nonzero multiple of the weight-two one whenever present. For n=0,…,32 this gives 16 targets. In three dimensions the direction (½,−½,0) is perpendicular to (t,t,−2t). Adding the latter increases squared length by 6t². For t=j/d with −20≤j≤20 and d in {1,2,3,5}, 160 of 164 indexed tests give strict increase. Repeated rationals count separately. On 81 upper triangular determinant-one matrices with diagonal 2ⁿ,2⁻ⁿ and upper entry j, both indices from −4 through 4, diagonal projection respects multiplication on all 6,561 pairs.

## 4 · Keep the normalization

Proverbs 11:1 and Luke 14:28. At what term will the wrong scaling become visible?

For r in {2,3,5,7}, truncate a polynomial with constant term one after degree n=1,…,5. Choose each higher coefficient from {−1,0,1}. At step m with residual coefficient c multiply by b(T)=1+cTᵐ/(r^(−m)−1), then divide by b(T/r). The m-th coefficient becomes zero and the lower ones do not change. All 4·(3+9+27+81+243)=1,452 inputs finish at one. Substituting b(rT) instead at individual steps leaves 5,580 nonzero m-th coefficients across those trials. This concerns truncated commutative rings.

For the four-element group of bit pairs, a sign (−1)^(a₁b₂) times t(a)t(b)/t(a+b), with t values 1,2,3,5 in binary order, obeyed the cocycle identity on 64 triples. Multiplying across the group yielded 1,16,81,625. Their coboundary gave the fourth power of the cocycle in all 16 ordered pairs. The rank-one resolution check used 40 indices at each of four scalars, with degree step two.

## 5 · Reverse a loop

Exodus 25:40 and Hebrews 8:5. Would a trace alone see the reversal?

With c=r+1, J the all-ones matrix and H=J−I, use J²=cJ to get H²=(r−1)H+rI. The eight values 2,3,4,5,7,8,9,11 gave rank-one projector J/c. At r=5 an unnormalized round trip returns six times the map. For s=diag(d,1/d) the lower elementary matrix E₂₁ scales by d⁻² under conjugation and by d² under inverse conjugation. This was checked for d=aⁿ with a=2,…,8 and n=1,…,7. At d=2 the slides −s and −s⁻¹ have the same trace −5/2 but distinct action on the first basis vector.

## 6 · Keep the sector before adding

Leviticus 19:36 and Matthew 7:2. What is the cost of pooling parity?

For each sector use d+w minus the residue of w modulo two in {0,1}. Across two degrees from −2 through 2 and two weights from −7 through 7 there are 5²·15²=5,625 tests. Both weights are odd in 5²·8²=1,600. Pooling first overcounts by two in exactly those cases. For u with rows (1,j),(0,1), set D=u⁻ᵀ. Then −D(uᵀ−I)=D−I. The fixed space drops from dimension two at j=0 to one otherwise. Nine values of j and four nonresonant scalars yielded 36 checks. In the flag example, all permutations of 2 through 6 coordinates give 872 ordered flags in total. With the trace pairing, a positive adjacent root vector annihilates the negative subspace exactly when its opposite is absent there.

## 7 · Use the same complete degree

Proverbs 11:1 and Luke 14:28. Can a bound exclude an occurrence without proving one at equality?

At an extra rational point the allowed first-jet count is (q²−1)q²−3(q−1)q. Enumerating four coefficients gives 6, 54, 540, 2,226, 14,190 and 27,924 for fields of size 2,3,5,7,11 and 13. Degree triples from 1 through 10 reach identical coordinate degrees after multiplying by the corresponding least-common-multiple ratios. With a further descent cycle of length four, degrees 2,3,5 require a common multiple of 60. The slide powers are 30,20,12.

For two degrees in 1,…,6, even weights −6 through 6 and b from −4 through 7, compare twice the base-q exponents −D∗(w₁+w₂) and D∗b. Among 21,168 ordered cases, 8,208 exceed the cap and 1,188 give equality. At q=3, D∗=4, w₁+w₂=−6, the modulus 531,441 exceeds the cap 6,561 for b=4 and equals it for b=6. Equality leaves occurrence undecided.

## 8 · Test the same vector twice

Deuteronomy 19:15 and John 8:17. What separates a vanishing coefficient on all fields from a zero product over the ring?

For the principal diagonal m of size n with weights n−1,n−3,…,1−n, keep any proper subset of its n−1 adjacent raising entries. Each contiguous string gives its own centered diagonal h. Set δ=m−h. On matrix roots, summing (mᵢ−mⱼ)(δᵢ−δⱼ) gives the sum of (δᵢ−δⱼ)², strictly positive. Ordering by −δ and then m retains precisely the chosen adjacent directions. The 502 patterns for n=2,…,9 include the empty choice and exclude the full string in each dimension. For m=(2,0,−2) and δ=(1,1,−2), equation (8.6) weights the determinant for each j by j. Its character is 36. Omitting those outer powers would give 12.

In k[t]/(tᵉ), alternate multiplication by tᵃ and tᵇ with 1≤a,b<e. All 650 ordered choices over e=2,…,13 eventually vanish, at the first prefix whose exponent sum reaches e. In k[x,y]/(x³,y²) take x, y, x+y, x−y. The successive products are x, xy, x²y, 0. Every field already killed the first map. For a quotient test in three dimensions take incoming images spanned by e₁ and e₁+e₂. The third-coordinate functional kills both and detects e₂+e₃. The manuscript needs the stronger Hecke-compatible simple quotient and the specified central action.
