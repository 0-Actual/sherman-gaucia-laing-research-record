# When a search ends one denominator too soon

**QEL finite study · Paper Three · Reading 14**

Genesis 15:5–6 describes God’s promise to Abram. Romans 4:18–21 describes Abraham’s confidence in the one who promised. In the study, we ask what a person can conclude when a count stops. The following calculation tests an inference about the search limit.

## One new witness

Take the prime 3,023, which leaves remainder 8 on division by 9. A search with maximum denominator 1,323 found no representation. At denominator 1,369 we have

    30,743³ + (−27,720)³ = 7,756,190,934,407 = 3,023 · 1,369³.

Divide by 1,369³. Both summands are now cubes of rational numbers. To check the equality with smaller numbers, put S = 3,023 and D = 58,463. The identity S² + 3D² = 4 · 1,369³ follows by multiplication. Multiply by S and use 4(X³ + Y³) = S(S² + 3D²).

The example disproves the inference that every prime missed by the earlier search lacks a representation. It also shows why allowing negative numerators matters.

## What was counted

Fix the 333 primes ℓ below 5,000 with residue 4, 7 or 8 modulo 9. Take Z positive. Count a triple (X,Y,Z) once, with X ≥ Y and gcd(X,Y,Z) = 1. Permit Y to be negative. A prime may occur in several triples.

| Maximum Z | Reduced triples | Distinct primes | Primes still unseen |
|---:|---:|---:|---:|
| 200 | 84 | 80 | 253 |
| 1,323 | 111 | 104 | 229 |
| 1,369 | 112 | 105 | 228 |
| 5,000 | 124 | 116 | 217 |

At the final bound, 91 triples have negative Y. The twelve additional primes are 233, 421, 1033, 1303, 1511, 1619, 1759, 2473, 2879, 3023, 3697 and 4621. The thirteenth additional triple represents 547, already present in the first search. A prime left unseen may have a representation above the limit.

## How to repeat the search

1. For each ℓ and each Z from 1 to the chosen bound, put N = ℓZ³. Since X² − XY + Y² is positive for any nonzero pair, S = X + Y is positive and divides N. The displayed identity gives S³ ≤ 4N.
2. Write D = X − Y. Test each such divisor S to see whether (4N/S − S²)/3 is the square of a nonnegative integer D. Require S and D to have the same parity.
3. Set X = (S + D)/2 and Y = (S − D)/2. Test the original equation and the greatest common divisor. These steps recover every reduced triple because every solution supplies exactly this S and D.
4. To extend the search efficiently, precompute the possible divisors of Z³. For t = ∏qᵉ, the condition t divides Z³ is equivalent to ∏q^⌈e/3⌉ dividing Z. List each t at the matching multiples of that product. Every S dividing ℓZ³ is either such a t or ℓt. Remove duplicates when ℓ divides Z. Since ℓ < 5,000 and 28³ > 4 · 5,000, any feasible S satisfies S < 28Z.

The two implementations recovered the same 111 reduced triples through 1,323. A third check for 53, 67 and 3,023 scanned all positive sums up to the cubic bound without generating a divisor list. It reconstructed XY = (S² − N/S)/3 and tested the discriminant S² − 4XY. The minimum denominators were 217, 1,323 and 1,369 respectively.

## What carries the general conclusion

In the manuscript, the prime governing the Selmer group is 3. The prime being represented is ℓ. Corollary 10.1 uses the paired descent to obtain the corank bound, the converse to identify the ranks, and the negative sign of the functional equation to exclude rank zero. A non-torsion rational point is then different from the sole rational point at infinity. This part of the argument draws on the cited mathematical results, independently of where the finite searches stop.
