# Paper XXII · What the finite examples establish

Proverbs 11:1 calls for honest weights. Matthew 7:2 asks us to consider the measure we use. For a prime p below x, would changing the denominator from log(p−1) to log x leave the measured shares unchanged? Test first whether their sum is one. A change that seems harmless in a limit can change the count on a finite sample.

## §§1–2 · Count a fixed population

For each prime p from 3 to 10,000, factor p−1 by successive trial division. Record every occurrence and check the product. Let Q be the largest factor. Count the same inputs with the two tests below.

| x | Primes in range | Q² ≤ p−1 | Q² ≤ x |
| ---: | ---: | ---: | ---: |
| 10 | 3 | 1 | 3 |
| 100 | 24 | 11 | 16 |
| 1,000 | 167 | 79 | 107 |
| 10,000 | 1,228 | 518 | 664 |

The largest difference between the normalized sum and one was below 10⁻¹⁴. Repetitions mattered for 762 inputs. Independently, choose each retained stick fraction from {1/4,3/4} with equal weight. All 510 paths of lengths one to eight conserved mass, with average remainder 2⁻ᵏ at length k.

For distinct integers m,n from 1 through 64, five integration lengths gave 20,160 off-diagonal bounds. Inclusion and exclusion over 2,3,5,7,11,13 matched direct counts on 1,304 progression tests. We checked 48 small residue classes and 28 truncation bounds separately.

## §§3–4 · Challenge a reconstruction

Try to reverse bx−ay=b−a to x=1+ak and y=1+bk with integral k. Take a,b from 2 through 16 and x,y from 2 through 100. All 1,238 coprime hits reconstructed. Of 3,619 hits with a common factor, 2,673 failed. For example, a=6, b=10, x=4, y=6 gives k=1/2.

We also tested 6,561 complex endpoint products and 5,987 primitive completions. For moduli 2 through 32 the fourth moment count and the Fourier sum agreed within relative error 10⁻¹¹. The residue tests included 11,439 orbits and 5,149 fixed rows, of which 1,698 had a common prime with the modulus.

Use five visits, three possible lines at each visit and a binary mark at each one. For p=5, endpoint weights 1/2, interior weights 1/4, V=3/5 and ρ=4/5, the direct average over six lines matched the signed expansion on all 3⁵·2⁵=7,776 histories. The 5,190 conflicting assignments vanish. Among all histories 702 with multiple runs gave positive answers. Erasing every return would discard real contributions.

Further checks covered 1,225 determinants, 57 norm tests, 2,003 phase centers and 812 line boxes. For the 203 set partitions on six addresses, weight each block of size b by (b−1)! and multiply across blocks. The total weights for six blocks down to one were 1,15,85,225,274,120. Their signed weights sum to 1−15+85−225+274−120=0. This tests the exclusion of a sixfold collision.

## §§5–7 · Keep the exceptional cases visible

Six truncations for each integer from 10,000 through 19,999 supplied 60,000 sieve brackets. We checked products of 11,13,17,19 of lengths one to seven and three separated time classes. A character inversion test used 4,096 points. A separate graph calculation used 1,200 ordered weights and 3,000 core cases.

For the primes 2,3,5,7,11 and q=1/2, test a signed marked expansion on each integer from 1 through 2,310 at zero, one and two marks. With one extra divisor allowed, the discrepancy counts were 862, 210 and 24. Allowing all five removed every discrepancy. Both depths together gave 13,860 comparisons.

For the group 5,7,11 let h count distinct group primes dividing n and V be the sum of their reciprocals over the whole group. Compare h·q^(h−1)/V to the sum of q^(h(n/p))/V over group primes dividing n, with h(n/p) evaluated after division. Among 1 through 20,000, the two expressions agreed in 18,652 cases and differed exactly in the 1,348 cases with a square of a group prime. With n=25 the terms are 1/V and q/V. A repeated prime still divides the quotient.

In the extraction examples 222 of 720 progression tests were incompatible. Further checks included 19,806 residue vectors, 81 coin grids, 180 weight tests and six square allocations. These test bookkeeping under the displayed hypotheses.

## §8 · Bound the unseen pieces

Enumerate all lists of lengths one to six from {1,2,3}. Keep each possible subset of positions. Sort the entire list and the retained list separately in descending order, then pad the shorter one with zeros. In 55,986 comparisons every coordinate loss was bounded by the total discarded mass. The largest loss attained that bound with positive discarded mass in 2,347 cases. Across 1,092 paths using the three equally weighted fractions 1/4,1/2,3/4, the mean remaining mass again equalled 2⁻ᵏ.

## Appendix A · Test the analytic bookkeeping

Power sum tests included 4,436 iterations. We tested the rounded phase inequalities at 29,201 equally spaced values from 0.800 through 30.000 in steps of 0.001 using fractions.

For 0<|a|<5 with integral real and imaginary parts, try the twenty equally spaced points z on the circle of radius 5 starting at 5. The modulus of 5(z−a)/(25−conj(a)z) was within 10⁻¹² of one on all 1,360 trials. Substituting a for its conjugate gave 1,080 deviations greater than 10⁻⁸.

Two hundred choices of tail parameters tested the first sufficient integration order. For example 19−2j≤−5 first holds at j=12. The 127 closed intervals [N,2N] for N from 2 through 128 contained 406 higher prime power occurrences, counted once per interval. On [40,80] only 49 and 64 qualify. Their prime bases give weights log 7 and log 2.

These finite calculations can expose missing hypotheses. They cannot establish the manuscript’s uniform estimates or limiting law.
