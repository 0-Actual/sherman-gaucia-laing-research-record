# Paper XXI · Finite checks and counterexamples

These exercises accompany [the reading](Paper-Twenty-One-QEL-Reading-Edition.html). They test particular steps of the argument. The infinite claims depend on the estimates listed in the [review notes](REVIEW-NOTES.md).

## 1. Count every input before calling a list complete

Proverbs 27:23 and Luke 14:28 lead to a practical question. What justifies the end of the search? From the prime-power formula, 2φ(m)²≥m. When φ(m)=12, enumerate through 288. Counting coprimes and using the prime-power formula gave the same value at every input. The complete list is 13, 21, 26, 28, 36 and 42.

At x=1,024 and δ=1/5 the cutoff is four. Among 376 primes in (2x,5x], just 2,593, 2,917, 3,457 and 3,889 have predecessors with prime factors at most four. They can also be found by adding one to products of powers of two and three. The six products of two distinct selected primes give five different totients. Both 10,084,177 and 10,084,069 give 10,077,696.

## 2. Keep the measure and the sign

Leviticus 19:36 and Matthew 7:2 ask which measure is preserved. Partial summation was checked on 20,200 intervals with endpoints from 1 to 100 using four character moduli, including induced characters. There were 1,536 checks of the ordered-factor bound for orders one through six, 27 checks on character precision and 600 on the cutoff exponent.

For the block sieve, use the groups {29,31,37,41,43}, {7,11,13,17,19,23}, {3,5} and {2}. Enumerate all 16,384 subsets for each of h=2,4,6. With even caps h(j+1) on blocks numbered from zero the upper weights overcounted 135, one and zero patterns respectively. The one-block corrections covered the excess. An odd cap of one at two hits gives 1−2=−1, so it cannot be a positive upper weight. In a separate test with cutoff 19, 31 integers through 5,000 had a positive upper weight despite a forbidden divisor. The first was 385.

## 3. Returning to an integer is weaker than returning to a state

Deuteronomy 19:15 and John 8:17 ask what each witness establishes. An initial five-prime trial could not even supply six required distinct labels. Its empty result was discarded as evidence. After enlarging the pool, forward and reverse enumerations gave 2,924 edges. We also checked 1,134 falling-factorial identities and 972 congruence cases. The step 330 to 364 with shift 2·17 and its reverse illustrate why returning to the integer alone cannot certify restoration of a marked list.

For one prime, five offsets modulo three and all binary visit masks give 7,776 cases. There were 243 inactive, 2,343 compatible and 5,190 incompatible cases. Other finite tests included 1,000 auxiliary count cases, 486 edge cases and 1,374 tests on individual particles. The products 21 and 55 coincide modulo 17, a warning that separation over integers need not persist after reduction.

The norm and sign tests included 544 norm cases, 5,461 signed permutation sums, 270 checks of the phase on residue classes and 7,744 tests of a positive semidefinite form with unequal fiber sizes. These examples cannot certify a uniform operator estimate.

## 4. Distinguish conjugation and inversion

The reconstruction tests covered 55 product fibers for draws from {3,5,7} of lengths one through five, 21,591 rational spacing cases through denominator 41, and eight character reproductions. With an order-four character on units modulo five, averaging the character squared gives zero while averaging its modulus squared gives one. Omitting the conjugation destroys the reproduction.

We compared the two expressions for the probability of marked slots in 11,320 parameter choices, the signed coverage formula in 3,844 pairs of components and the order of the accuracy choices in 36 sets of exponents.

## 5. Inspect exclusions before removing the shift

With one or two ordered shared primes from {2,3,5,7,11} and w from 1 through 500, the uncorrected distinct-prime count had 7,392 disjoint cases and 5,108 overlaps. Subtract one for each shared prime already present. All 12,500 corrected cases passed. There were 20,000 phase-base checks. In a specified-slot test all 620 cases without a group square matched. All 380 remaining cases in this test differed.

A separate check reduced 5,120 rational phases by the residual greatest common divisor. There were 531 trivial quotients. A 32-point transform recovered thirteen displaced correlations within 2·10⁻¹³ in absolute error. The change of kernel was tested at 103,230 centers and offsets. The controlling scale is H⁻²Y(H/Y)²=1/Y.

In 21,844 ordered products of degrees one through seven from {3,5,7,11}, the number of representations was bounded by the factorial of the degree. The corresponding coefficient-square bound held. We checked the differencing exponent inequalities for orders 2 through 200. At order three, ε₀=1/10 gives a shift cap of ⌊N^(1/60)⌋. A trial shift of order N^(1/10) exceeds it even if the resulting derivative exponent looks useful.

## 6. Reconstruct both equations

In the allocation test the scales were 16, 8 and 4 with six slots per band and one reserved slot. At each band the other slots were all at the lower or all at the upper endpoint. Enumerating all integer residuals from zero to capacity produced 4,784 cases and 100,332 branch paths. The final residual never exceeded nine against the allowed ten. We also checked 6,144 phase expansions. A separate proposed geometry with [4,8] and [8,16] has enough capacity but the closed intervals meet. It cannot witness the required disjointness.

For 1≤e≤12, 1≤n≤41 and odd distinct m,m′ from 3 through 43, generate the two equations and retain gcd(m,k)=1. Independently reverse the construction from the cross products with the same limits. The two sets coincided in 11,020 cases. A complex phase check on each tuple gave maximum relative error below 10⁻¹³. The example (m,m′,h,h′)=(3,9,2,7) has determinant 3 and e=1 but n=5/3. A determinant alone does not force an integer inverse.

## 7. Ask which survivors are still composite

The marked Euler derivative and lower comparison held on all 255 nonempty subsets of the first eight odd primes. We also checked the geometric tail inequality for 95 choices of the slot count. A sieve-level inequality alone cannot establish that a cutoff is large enough for an asymptotic result.

Of 297 consecutive-block tests at three roughness thresholds, all matched the full-cell prime count and 245 had nonzero first-half discrepancy. For W=5 on 41 through 50, the rough integers 41,43,47,49 have prime-test weight 3/4 each under the replacement. The first three have total replacement weight 9/4 against an actual count of three.

All 320 products of one prime from 13 through 47 and a squarefree divisor of 2·3·5·7·11 were distinct. If both 11 and 13 could be either the chosen large prime or the small sieve divisor, then 143 could be used twice. The strict separation of prime ranges is essential.

For b=0.26,0.27,…,0.49, we compared the integral of the least-coordinate density with the direct two- and three-factor formulas in §7.4. The numerical differences were below 10⁻¹². Enumeration of 32 local residue conditions and 24 coprime modulus boxes tested the paired sieve. With five possible extra primes, all 32 permission masks on all 243 profiles of exponents zero through two produced the expected damping. The expectation is charged once per distinct extra prime.

## 8. Count the same output in different ways

Genesis 1:3–4 and John 1:5 guide the question of what can be distinguished. Of the odd primes below 100, thirteen have 5-smooth predecessors. Their 286 products of three distinct primes yield 116 different totients. Direct coprime counts confirmed each output. The eight inputs listed in §8 give 4,320 within this family. This establishes at least eight preimages. Separately, (M choose k)≥(M/k)^k held for all 4,950 pairs 1≤k≤M≤99 after clearing denominators.

These checks illustrate the manuscript’s method. The crucial supply of primes for arbitrarily large scales, and the comparison of uniform constants required to obtain it, remain general mathematical obligations.
