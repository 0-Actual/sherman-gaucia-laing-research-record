# What can three squares tell us?

**QEL finite study · Paper Two · Further study 17**

Proverbs 12:22 concerns truthfulness in conduct. In 1 Corinthians 4:1–2, Paul speaks of the faithfulness required of a steward. To report the calculation faithfully, first say what a row counts. Could three correct square tests on one curve all miss the same bad choice of point?

## 1. Choose the population

Use the family Eₚ given by y² = x³ − p²x. Sieve the integers from 2 to 10,000, crossing out multiples of each prime through 100 starting at its square. From the 1,229 surviving primes keep precisely those in classes 3 and 5 modulo 8. The first group contains 311 primes and the second 314. The rank descriptions below use the arithmetic hypotheses explained in the reading. The residue-class count by itself proves no rank statement.

For rank zero the study records Q = 2L(Eₚ,1)/Ωₚ. For rank one it records Q = W/H(G), where W = 2L′(Eₚ,1)/Ωₚ and G generates the free lattice. These simplified quotients use the local factors and full period for this family. To identify Q with the order of Ш one must also justify the source theorem’s comparisons.

| Study group | Q | Number of curves |
|---|---|---:|
| Rank zero | 1, 9, 25, 49 | 108, 83, 45, 42 |
| Rank zero | 81, 121, 169, 225 | 17, 7, 6, 3 |
| Rank one | 1, 9 | 308, 6 |

The six rank-one rows with Q = 9 occur at p = 1493, 2293, 2341, 6869, 6949 and 8669. Thus 6/314 answers a question about rank one. The fraction 6/625 answers a different question about the combined sample.

## 2. Test the point at p = 1493

Put a = 434 and b = 25. Then pb² − a² = 744,769 = 863² and pb² + a² = 1,121,481 = 1,059². Substituting x = −a²/b² and y = a · 863 · 1059/b³ gives

    y² = a² (p²b⁴ − a⁴) / b⁶ = x³ − p²x.

This verifies that the point lies on the curve. Membership alone does not establish that the point generates the free lattice. Study 8 supplies the separate index argument.

For this row Q = 9. Each positive companion multiplier T gives a proposed square TQ. The height pairing is quadratic, so replacing G by 3G divides the proposed square by nine.

| Companion f | T | TQ with G | TQ with 3G |
|---:|---:|---:|---:|
| 7 | 256 | 2,304 = 48² | 256 = 16² |
| 15 | 576 | 5,184 = 72² | 576 = 24² |
| 39 | 64 | 576 = 24² | 64 = 8² |

All three answers are squares in both columns. A zero companion at f = 31 supplies no positive comparison. The wrong point also leaves a plausible integer quotient, 1. This is why agreement alone does not verify the lattice.

## 3. Reproduce a multiplier by a second route

For a positive odd index n, count ordered integer solutions, retaining signs. Let r(k) count solutions of x² + 2y² = k, with r(k) = 0 for negative k. Count z = 0 once and each positive absolute z twice. Form

    C(n) = r(n) + 2 Σ (−1)ᶻ r(n − 8z²),   1 ≤ z ≤ floor(√(n/8)).
    T(n) = C(n)² / 4.

For n = 155, the nonnegative z values from zero through four require r at 155, 147, 123, 83 and 27. These counts are respectively 0, 4, 8, 4 and 8. Thus C(155) = 16 and T(155) = 64. For n = 7 · 1493 the same count yields −32, giving 256. The sign is lost on squaring.

The alternating sum is twice the count with coefficient 32 on z² minus the count with coefficient 8. Indeed the even z terms give the coefficient-32 count after replacing z by 2u. Subtracting the odd terms yields the expression above. This calculation tests the table against another arithmetic representation. It cannot, on its own, prove the analytic identity used to interpret the table.

The check covers 311 central values and 1,109 companion entries. It agrees in all 1,420 cases with the recorded modular calculation. Replacing the alternating sign by a plus throughout changes 1,416 results. These are counts of inputs, separate from the number of curves.

## 4. Bound what the test certifies

Of 314 rank-one rows, 31 use points and 283 use the exclusion argument in studies 9–10. Across the 1,109 companion entries, 168 vanish and 941 are positive. Exactly 93 positive entries belong to the 31 point rows.

For each of these 93, write W in [w₋, w₊] and a positive height H in [h₋, h₊]. Calculate the ceiling of Tw₋/h₊ and the floor of Tw₊/h₋ by integer division after canceling the common decimal scale. If the bounds agree, the interval contains exactly one integer. Its being a square can then be checked by squaring its integer square root. An interval alone cannot show that the true quotient is an integer.

All 93 windows isolate the recorded square, both with the study heights and with coarser bounds obtained by six exact doublings. The two checks share W. A deliberate substitution of 3G leaves an integer square in 31 of 93 tests. Grouping by curve gives a different count.

| Surviving tests out of three | Curves |
|---:|---:|
| 0 | 14 |
| 1 | 9 |
| 2 | 2 |
| 3 | 6 |

Check the totals by adding the right column and then weighting it by the left column. Both sums happen to be 31, with different units. Only six curves fool all three tests.

## Evidence boundary

The QEL study supplies these observations. The October manuscript supplies the theorem under review. The public tables give aggregate results and worked examples. Reproducing the entire computation from the public text would require reconstructing the arithmetic described in the worked studies. The individual interval records and implementation are excluded from this edition. Agreement in this finite family establishes neither the general conjecture nor an independent proof of the cited theorem.
