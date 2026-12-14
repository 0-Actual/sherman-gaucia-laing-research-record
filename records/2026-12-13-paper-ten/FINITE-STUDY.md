# Paper Ten · How much can the comparison lose?

Proverbs 11:1 and John 6:12–13 motivate a specific question. Which terms might a calculation leave behind? Try changing one term at a time. The readings frame the inquiry. The numerical conclusions follow from the arithmetic.

## The first column outside the range · pp. 4–7

Take N=1, n=48 and b=7. The last filtered column uses 54 through 58. In row zero, tR/f begins with 2⁴t⁵⁹. Thus the raw coefficient of ζ(2) vanishes through 58 and is 24 at 59 after multiplication by 3/2. Removing the last term of a filter and adding a new term beyond its permitted range are different errors.

For N from 1 to 6 there are 48N·52N positions per scale. Summing gives 227,136 positions. Exactly 72,374 were equal and nonzero on the two sides of the coefficient comparison. The remaining 154,762 had both coefficients zero. Reversing the correction sign would leave all these zeros looking correct.

## The finite-prime side · pp. 7–25

At N=1 the dyadic quadratic has vertex m=53/2. Each nearest integer has excess 2(1/2)²=1/2. This changes the equality test for odd N. The real minimum is still a lower bound on the integer grid.

For the odd primes, integrate the piecewise linear loss by taking interval length times the average endpoint value.

| Interval | Heights | Area |
|---|---|---:|
| 0 to 25 | 96, 96 | 2400 |
| 25 to 29 | 96, 88 | 368 |
| 29 to 32.5 | 88, 88 | 308 |
| 32.5 to 34.5 | 88, 84 | 172 |
| 34.5 to 40 | 84, 62 | 401.5 |
| 40 to 58 | 62, 8 | 630 |
| 58 to 59 | 8, 6 | 7 |
| 59 to 65 | 6, 0 | 18 |

The sum is 8609/2. Divide by 48². Include 505 log(2)/4608 from the dyadic estimate and the normalization log(2)/2. Using .693149 as an upper bound for log 2 gives the strict lower cutoff −10556055541/4608000000, above −2.29084. The area enters through the prime number theorem and a weighted limit. Computing the area alone does not justify that limit.

To check nonvanishing, form the two overlapping 48-row windows B₀ and B₁ from the 49 base rows in §4. Reduce B₀, B₀+B₁ and B₀−B₁ in that order. Their determinants modulo 101 are 27, 50 and 74. At 263 they are 219, 22 and 197. In the paired block, 22×197=4334≡126 modulo 263. The fixed rational determinants exclude only finitely many additional primes. A nonzero residue of the full scaled determinant implies vₚ(Δₚ)=−2·48p. Checking a small modulus does not by itself give the block factorization.

## Boundary and damping · pp. 26–34

At N=1 use i=0,…,47 and fix j at −1, 0 or 1. Put

    fᵢ = 13/16 + (2i−47)/1000 + j/4800
    xᵢ² = (1−fᵢ)/(1+fᵢ),   xᵢ > 0.

The 48 values are distinct. The linear terms in i sum to zero, giving ∑ fᵢ = 39+j/100. Thus the first two lists use interpolation and the last one uses the Hadamard estimate. On the last list the mean of D is −33/1600, above −1/48 and below zero. Omitting the finite correction would leave a gap.

To test the real product directly use xᵢ=(−1)ⁱ(a+i)/d, sᵢ=(i+1)/49. For (a,d)=(1,120), (500,1000), (950,1000), (1,100000) the branches are 1, 2, 2, 1. Compare Iκ²/2^(n²) from (74) with the product obtained by doubling the exponents in (80). The net power of two is 2nC+(κ−2)n²−(κ+1)n. It equals 3648 or 5904. Squaring avoids irrational intermediate powers. Dropping the finite 1+x² correction breaks the equality.

For x=1−δ and s=1−δ² the undamped denominator is the squared modulus |1−x exp(i arccos s)|²=δ²(3−2δ). The matched contraction replaces x by x(1−εδ)². Dividing the new denominator by the old one gives limit ((1+2ε)²+2)/3. A fixed contraction by 1−ε instead makes the ratio diverge. The exact comparison was also tested at ε=1/10 and δ=10⁻ʲ for j from 2 to 35.

## Root and value checks · pp. 34–41

Use the coefficients in §7 of the reading. Differentiate as in (92), clear denominators as in (93) and retain rational coefficients. Compare the following counts independently of the bracket list by the signed remainder procedure in the reading.

| Function | Degree | Counts in consecutive pieces | Additional finite points |
|---|---:|---|---:|
| X₂ | 36 | 9, 9 | 1 |
| Y₂ | 24 | 5, 2, 2, 6 | 3 |
| X₁ | 13 | 1, 1, 2, 1 | 3 |
| Y₁ | 9 | 5 | 0 |

For direct reproduction the 43 bracket integers are on p. 38 of the [source manuscript](https://github.com/openai/math/blob/14ea6cac63e09eabec378c78c21b8c106640cc33/preprints/Catalans-constant-is-irrational-September-24-2026/paper.pdf), and all 50 evaluation rows are on pp. 39–40. For each bracket use m/10¹⁰ and (m+2)/10¹⁰. The signs of the cleared numerator at the first X₂ pair are negative and positive. Removing a bracket makes its interval count disagree. Reversing the first imaginary coefficient of p₂ breaks the input comparison.

The replay used rational series with 18 and 24 terms and then 31 and 45 terms for the real logarithm and arctangent respectively. Each series term was floored on a 10⁻⁴² grid. For lengths H,J put

    h = 2(1/3)^(2H+1) / ((2H+1)(1−1/9))
    j = (1/2)^(2J+1) / (2J+1)
    E = 202(h+2H·10⁻⁴²) + 9(j+J·10⁻⁴²).

The grid error is included in E. Add 35E, 14E or 285E as appropriate to upper-bound X, Y or the weighted norm sum. The longer calculation stayed below each printed upper bound. Both lengths use the same trial data. Agreement checks precision while leaving transcription to a separate comparison.

## Final comparison · pp. 41–42

A derivative bound of 120000 times 2/10¹⁰ gives .000024 for each movement. The two movements cost .000048 together. With the cutoffs of (98) the limiting upper bounds are −2.290939875 and −2.296789875. Use the larger. The conservative separation is .000099875. A loss of .00004 below and .00005 above leaves .000009875 of separation. Raising the latter loss to .00007 leaves no contradiction from these cutoffs.

The manuscript’s volume formulas give 4G and G/3 in the two specified cases. Their ratio 12 checks the arithmetic only. A covering relation would require further evidence.
