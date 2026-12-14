# Where an incorrect operation changes the answer

Start with Proverbs 11:1 and Matthew 7:2. What happens if two quantities called depth use different measures? Try the coefficient of x⁴y in Chapter 8. Reducing that single coefficient loses the very direction we need. The whole polynomial must be examined.

## 1 · Count in the free model

Use a letter of weight j for each odd j ≥ 3. Write G=t³/(1−t²) and T=1/(1−G). Each nonempty word begins with one letter, so T=1+GT. For the free Lie dimensions dₙ, the coefficient of tⁿ in tT′/T is the sum of j dⱼ over the divisors j of n. Subtract the terms for proper divisors and divide by n.

Independently enumerate words of each weight. Keep a nonempty word if it is lexicographically smaller than every nonempty proper suffix. The counts agreed through 32 across 5,842 words including the empty word. At 11 the survivors are (3,3,5) and (11). At 12 they are (3,9) and (5,7). At 32 there are 250. This counts the proposed model.

## 2 · Solve the small equations separately

Expand the Lyndon brackets on x and y as word columns. Intersect their span with the kernels of the two linear symmetries. Evaluate the pentagon in the free fiber representation on 1 and eliminate again over the rationals. The test used 240 relation checks. The base condition applies in degree one.

| Weight | Free | After symmetries | Solution dimension |
| --- | ---: | ---: | ---: |
| 1 | 2 | 1 | 0 |
| 2 | 1 | 0 | 0 |
| 3 | 2 | 1 | 1 |
| 4 | 3 | 1 | 0 |
| 5 | 6 | 2 | 1 |
| 6 | 9 | 3 | 0 |
| 7 | 18 | 6 | 1 |
| 8 | 30 | 10 | 1 |
| 9 | 56 | 19 | 1 |

Repeat directly over the binary field in weights 3–9. The resulting dimensions agree with the last column, both before and after imposing the special and linear identities. Here every rational line has an integer representative with coefficient gcd one. This shortcut would need further justification for higher ranks.

## 3 · Decode before replacing terms

In the binary word expansion read xx as A, y as B and the leading xy of C as C. The first word xxyxyy decodes to ABCB. Every one of 5,460 words of weights 1–12 returned its input. Across 81,380 term choices in the corrected substitution the weight equals twice the length less the B-count, before cancellation. Also compare 15 successive adjoint expansions. The two-step replacement by a bracket with x² uses characteristic two. Over the integers the omitted middle term is −2xyx.

Compare three action types, six permutations and seven fiber symbols. In 126 rows the equal-count terms agreed, with 312 higher and 24 lower word occurrences outside that part. To check termination, order by the number of base letters and then by base-before-fiber inversions. In all 12,051 branches through length 11 the first inversion replacement decreased this ordered pair.

## 4 · Look for a lost coefficient

There are 364 words of length at most five on three symbols including the empty word. The 13 flats give 36 memberships, so 364 × 36 = 13,104 commutations to test. Drop +12 from the relevant flat and the word 0e detects the error. All 6,756 short tests with too few u slots vanished.

For words containing e and p through length six, pair each word with its distinct permutations. The fourth row detected equality in 38,030 pairs. The second row vanished in the 34,308 blocked cases. Reversal puts the remaining 3,722 into the blocked pattern. On the residual associative equations with positive counts m and r and total length at most ten, elimination gave nullity one for m=1 and zero otherwise across 45 matrices. With two A and one B, CAC compares AAB with BAA. ACC compares AAB with ABA. CCC sums all three, leaving a single copy of their common coefficient modulo two.

## 5 · Test the allowed generators

For the derivation sending B to C and C to zero, each pair of distinct replacements occurs twice. Its square vanished on all 511 words through length eight. For 16 binary polynomials in C of degree at most three, the tests checked 128 indexed bounds and 7,840 products of one to four operators, indices 0–4 of sum at most eight. Index zero acts by the derivation.

Encode a word by its C-run lengths between B letters and at both ends. Compare 490 products with the corresponding polynomials in consecutive gap sums. In 1,790 adjacent identifications the product survived precisely when the corresponding exponent was zero. In 225 formal bracket tests the projected leading result equaled the ordinary bracket of the leading generators. Admitting the excluded g₀=B spoiled that comparison against all five tested positive indices. These are filtration tests. They do not establish closure.

## 6 · Multiply on the correct side

The labeled parenthesizations number 1, 2, 12 and 120 in arities one to four. With four fixed labels in order, the two directed paths from fully left to fully right take two and three moves. Test the endpoint terms in (6.7) on pairs from 1, x, y, [x,y] and the weight-three and weight-five solutions. The intermediate endpoint canceled in all 36 cases.

With the arrow derivative ψh+Dψ(h), the weight-three and weight-five bracket gave 194 nonzero word coefficients and passed the symmetries and pentagon. Putting ψ on the right changes the bracket by twice the ordinary commutator up to sign. The changed expression failed both the symmetry test and the pentagon.

## 7 · Separate the estimates from the integral

Use the 134 labeled trees of arities two through four, ε equal to 1/10, 1/20 or 1/100, and scale exponents 1, 2 or 3. All 6,822 pair separations had the predicted order and relative error at most twice the first scale. The sign check compared opposite half-turn conventions on integers −20 through 20. For D=εᴷ, K=1,…,5, try both signs in D±εᴹ and the three integers immediately above 2K for M. In 90 cases the reciprocal changed by at most 2ε^(M−2K). At M=2K the positive perturbation instead gives 1/(1+D), which tends to one.

Let S replace X by X+Y and fix Y. With N=S−id, log S on XX gives N(XX)−N²(XX)/2=YX+XY. On all 255 words through length seven the operator logarithm agreed with replacing just one X at a time and summing.

For n=2,…,9 integrate u^(n−1)/((exp(u)−1)(n−1)!) on the positive half-line, splitting at 1. Compare against the first 1,000 terms of the reciprocal power sum, adding a tail between 1001^(1−n)/(n−1) and 1000^(1−n)/(n−1). Numerical quadrature at 46 decimal digits of working precision fell between those comparison values. This is a numerical consistency check without certified rounding bounds. For λ=1/(2πi), the signed depth-one difference vanishes at even n. The n=3 and n=5 values were approximately 0.0096920449i and −0.0002117772i.

## 8 · Choose the lift

For the chosen primitive integer representatives in weights 3, 5, 7 and 9, the coefficients of x^(n−1)y were −1, −2, −16 and −144. Overall sign depends on the basis. The weight-three coefficient is odd. Although the coefficients in weights 5, 7 and 9 are even, all four leading binary projections had B-count one. In weight five it was BCC+CCB. The weight-eight example had ordinary depth two and leading count two. The nested weight-eleven example had 1,824 nonzero words and depth three. We checked symmetry and the leading projection there. The weight-eleven pentagon and full kernel dimension were outside that test.

In a separate follow-up, evaluate the five pentagon terms on that same nested bracket {ψ₃,{ψ₃,ψ₅}} using the fiber action in Chapter 2. Their signed sum on 1 vanishes. Replace only the outer +[ψ₃,{ψ₃,ψ₅}] by its negative, keeping the two derivative terms. The result now has 144,247 nonzero residual coefficients. The coefficient of 11111112132 is −8, with the digits 1, 2 and 3 denoting the three fiber generators. This checks one explicit element. The full weight-eleven kernel dimension remains open in this calculation.

In weight thirteen compare the leading words 337 and 355. They distinguish the two old directions even modulo two. The new rational witness is independent by ordinary depth. Only after equality of the dimension bounds can we select an integral lift from the count-one part. For a failure of the lattice step take (1,1) and (1,−1). Their half-sum is integral while its two coordinates in this basis both require division by two.

All 13 original calculation sets returned their recorded data on a second run in the same environment. Repetition checks reproducibility. The general proof still depends on the arguments set out in the [reading edition](Paper-Fourteen-QEL-Reading-Edition.html).
