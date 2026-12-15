# Paper XXIV · Finite study

Leviticus 19:36 and Matthew 7:2 lead to a question about the measure. If a neighboring pair is counted twice under different conventions, can we tell which threshold changed? Deuteronomy 19:15 and John 8:17 prompt a second question. What additional evidence turns two separate counts into a joint law?

## The square-root test

Write the largest prime factor in each position from 2 through 1,000,001. One way to reproduce this is to begin with a column of ones. Visit integers in increasing order. Whenever the entry is still one, mark every multiple with that prime. Each later mark is larger, so the last mark gives the largest prime divisor.

For each n from 2 through 1,000,000 compare the squares of the marks at n and n+1 to n, counting equality. Squaring removes floating-point ambiguity. The second column below follows the manuscript. The third changes the second bound to n+1. The final column compares the two marks directly.

| Last n | Both squares ≤ n | Second bound changed | First mark smaller |
| ---: | ---: | ---: | ---: |
| 16 | 0 | 1 | 8 |
| 49 | 1 | 4 | 25 |
| 100,000 | 5,782 | 5,846 | 50,079 |
| 1,000,000 | 63,145 | 63,312 | 500,148 |

At 48 and 49 the marks are 3 and 7. The second square misses 48 and equals 49. More generally the change requires the second mark squared to equal n+1. This is possible only at a prime square, so at most √(X+1) positions through X can change. This last observation is an additional deduction about this example.

There were 499,851 reverse orderings at the last endpoint. The two counts sum to 999,999. Distinct consecutive integers greater than one cannot share a prime factor. That rules out exact ties here. It does not imply either limiting proportion. The paper’s proposed joint limit at a=b=1/2 is (1−log 2)², approximately 0.094159. The finite moving count divided by one million is 0.063145.

## Other checks and ways to challenge them

The following describe checks within 22 sets. Counts refer to the specified calculations. Some sets share inputs. Synthetic weights and small prime lists test algebra away from the manuscript’s large-scale regime.

- **§§1–2.** Hold a half-sized set fixed in universes of 4, 6, 8, 10 and 12 elements. Enumerate the second half-sized set. The intersection can run from zero to the full first set at unchanged marginal sizes. At scale 625, compare ordered prime-bin selections with factorial counts in 252 cases. For a complex phase use i and compare multiplying by i with multiplying by its conjugate. For the profile keep the absolute value outside the integral.
- **§3.** Test the convolution in 15,000 cases, including 11,012 zeros. At a reducing prime compare a common root with two separate roots before multiplying local means. Of 264 mask tests 54 had coincident lines. Check the prefix exponents at g=0.01,0.02,…,1 with τ=0.001 and s=0.0005 for both signs. At τ=0.002 the third strict inequality of (3.10) fails. In the tail exponent replacing 0.4 by 0.5 removes the saving.
- **§4.** For primes 3,5,7 enumerate all residues modulo 11,025 and the squarefree subset products at each site. There are 3,458 residues with a square on at least one site. For the others use the test (a+2c) restricted to 1≤a+c≤50 and outside scale 36. Compare the sum of the scaled weights with the average of uniform subset choices. All 7,567 agree. Separately test the reindexed energy on 16 windows with multiplier T between two and five and with unit phase i raised to the exponent of 101.
- **§5.** For c from 1 through 13 and T from 2 through 8, take coprime a,b strictly between Tc and 2Tc with a−b a nonzero multiple of c. Require both units modulo c. For m from 1 through 3c satisfying the divisibility conditions, 23,058 tests recovered the same m, including 11,529 negative shifts. Without the cancellation hypothesis take a=6,b=4,c=1 and first endpoint 16. Both endpoint divisibilities hold but m=1/2. At a=23,b=17,c=3 the auxiliary test modulo 17 requires digit 6. Removing digit zero first would change its chance from 1/17 to 1/16.
- **§6.** Four primes 5,7,11,13 and scale √R=3 give 4,096 change-of-measure comparisons, including restricted tests of the two remainders. Check the binomial entropy upper bound at every integer count through size 100. Test 1,134 local progression factors for signed lags from −9 to 9 excluding zero. Compare the entropy identity on 5,001 equally spaced arguments from zero to one half. The net large-addition exponent with the full 0.04 loss is approximately −0.047132 before smaller terms.
- **§7.** Enumerate the subsets of 7,11,13,17,19. In the finite example take log scale 4 and four fine intervals per coarse interval. Check the adjoint and coarse formulas for five moduli, four choices of coarse partition and five complex input pairs per choice. These 100 tests use finite matrices. They do not test a uniform convergence rate in B.
- **§8.** Compare the orthogonality integral with direct summation for 90 finite trigonometric polynomials, using 601 equally spaced points and degrees low enough to avoid aliasing. Enumerate 15,290 lifts for 1≤j≤10 and 1≤q≤30. Compare (8.12) on 260 pairs through j,q≤20 with squarefree q. There are 71 zeros. For (8.18) use factors [(u−1)(2−u)]³ on (1,2) and zero outside. At shifts 0.01 through 0.99 in steps of 0.01, quadrature in the two variables agreed within 10⁻¹⁴.
- **§9.** In eight symmetric six-position matrices, test every column sign choice and every two-position subset. Use zero diagonal and off-diagonal entry ((ik+i+k+z) mod 5)−2 with indices starting at zero and z=0,…,7. Check 3,072 row estimates and 7,680 deletion bounds. In a separate binary five-coordinate example compare 1,024 ordered pairs for the extended function. These tests illustrate the inequalities used before the probabilistic limit.
- **§§10–11.** Check the finite lag products in 1,205 cases, 256 split-product averages and 48 complex block expansions. For the bin inversion test J=2,3,4 with all count-vector pairs. For the shell recurrence compare the two integrals for I₂ on [2,3] at 21 equally spaced points. The last step uses the limiting law’s continuity, in addition to its symmetry.

All 22 sets reproduced their recorded results on a second run in the same environment. Floating-point comparisons are numerical checks. None establishes the asymptotic error estimates by finite sampling.
