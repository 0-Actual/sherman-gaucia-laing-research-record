# Paper Seven · What breaks at equal weight?

Deuteronomy 25:15 and Luke 16:10 prompt a question of precision. If an operation reveals divisibility in a new number, what proves that the number has stayed the same? Try an equality case before making the prime cut less restrictive.

## 1. A reproducible determinant

Use the October 1 manuscript’s equations (4.1)–(5.5) in the [reading](Paper-Seven-QEL-Reading-Edition.html). Set d=−1, a²=−1, b²=2, q=4 and N=3. The three nontrivial sign changes in the field are obtained by changing either or both square roots. The primitive real character of conductor four takes value −1 at p=3. Both −1 and 2 are nonsquares modulo three, so the Frobenius map is στ.

1. List the 81 tuples in {0,1,2}⁴ in increasing lexicographic order, last coordinate fastest. Write θ=n₁+n₂a+n₃b+n₄ab, s=σθ and t=στθ for each tuple.
2. Visit nonnegative triples (i,j,k) by increasing i+H(j+k). Within a fixed weight start with larger i, then larger j, then larger k. The row has entries θⁱsʲtᵏ, with 0⁰=1. Retain it if it raises the rank over the field. Stop at 81 retained rows.
3. Compute the determinant of these original rows. For a second matrix use exactly the same ordered triples. In each row replace θⁱ by θʳ(θ³−t)ˡ, with i=3l+r, 0≤r<3. Leave sʲtᵏ unchanged. Do not select a new basis after replacing entries.
4. Compute E₃ as the sum of l. Multiply each determinant by its three conjugates to form the norm. Count factors of three in its absolute value. The replacement norm must contain at least 4E₃ of them. Compare both the actual determinants and their valuations.

Use exact integer coordinates in (1,a,b,ab). For a rank test, subtract multiples of earlier pivot rows after cross multiplication, dividing out common integer content as needed. Those working rows are for rank only. For the determinant use the original rows, a nonzero pivot with row swaps recorded, and the fraction-free update

    new entry = (pivot × entry − entry in pivot column × entry in pivot row) / previous pivot

The previous pivot begins at one. For division by a nonzero field element multiply by its other three conjugates and divide by its integer norm. Each division in this determinant calculation has zero remainder in every component. This procedure retains the determinant sign.

| H | Priority on ties | S₁ | S₂ | E₃ | 4E₃ | Original norm valuation | Replacement norm valuation | Determinants equal |
| ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 2 | Larger first exponent | 223 | 171 | 51 | 204 | 300 | 300 | Yes |
| 3 | Larger first exponent | 357 | 125 | 95 | 380 | 356 | 444 | No |
| 3 | Smaller first exponent | 234 | 166 | 54 | 216 | 332 | 332 | Yes |

The last line reverses all lexicographic tie priorities. A further check put smaller i first but kept larger j first at fixed weight and i. Then S₁=234, S₂=166 and E₃=54 again. Both valuations became 316. The two orders retain different bases. Equality is tested within an order, never across two different bases.

For the second line, the last selected row has weight 15. The signed products below reproduce the two determinants. All three nonconstant coordinates vanish in each case.

    Original     −2^380 · 3^89  · 5^8 · 7^26 · 11^8 · 17^5
    Replacement  −2^376 · 3^111 · 5^5 · 7^11 · 11 · 251 · 397 · 853 · 937 · 305290591

The field norm of a rational integer is its fourth power here. Thus the original provides 4×89=356 factors, below the proposed 4×95=380. The replacement supplies 4×111=444. The equal-weight extension with unrestricted ties is false. The strict lemma allows only p>H and survives this test.

### A limited equality rule

At p=H, the correction α−pme₁+meⱼ has the same weight and first exponent smaller by pm for every m≥1. Putting smaller first exponents first at equal weights makes every such correction earlier. The prefix span and unit-diagonal argument then give determinant equality. This is a separate sufficient convention. It does not guarantee equality for arbitrary orders, nor does it repair p<H.

### A smaller independent check

Set d=−3, q=3, p=5 and N=2. Use the same column order and larger first exponents first. For H=2 both determinants equal −845,378,412,871,680 with E₅=1. A deliberately out-of-range H=5 gives E₅=4, original 2,135,901,396,271,104,000 and replacement 1,271,369,878,732,800,000. Here H>N as well as H=p. That is why the 81-column example above is needed.

A second computation took those four matrices modulo each of 73, 97, 193, 241, 313, 337, 409, 433, 457 and 577. For every modulus use each of the two roots of −3 and each of the two roots of 2, evaluate directly and eliminate modulo the prime. All 160 residues agree with the integer results. The direct exact calculation supplies the values. Matching finitely many residues is a separate check.

## 2. A smaller sufficient degree multiplier

Before counting, reserve 3(N−1) in each coordinate for the selector on the supporting face. The product of the original caps alone cannot certify the interpolation lemma.

Let U=N^(4/3) and V=H^(−1/3)U, with 1≤H≤N. For a common multiplier c take separate caps cHV,cV,cV. With floors, reserve and the extra constant coefficient, the count is

    (floor(cHV) − 3N + 4) × (floor(cV) − 3N + 4)².

The source takes c=32. For c=9 and N≥8 the first cap is at least 18N, the others at least 9N. The count exceeds (5/6)(2/3)²·9³N⁴=270N⁴. For N≤7 keep two thirds of each to get a strict lower bound of 216N⁴. In this range (4−3/N)⁴≤390625/2401<216. Both bounds exceed (4N−3)⁴. For c=8 and N=H=32 the count is 8100·164²=217,857,600, below 125⁴=244,140,625. The failure is in this sufficient dimension count. It does not disprove interpolation in the smaller box.

A weight ceiling of 27HV gives j+k≤27V. With B=floor(27V), the number of pairs for fixed i is at most Q=(B+1)(B+2)/2≤406V². When M=N⁴≥2Q, the row filling argument gives S₁≥M²/(4Q)≥MHV/1624. Meanwhile S₂≤27MV. Their ratio is at most 43,848/H. The sufficient fixed H=526,176 makes this at most 1/12 once N is large enough. The printed argument and its original constants remain in Section 4 of the reading.

### Exact checks on the counting argument

- Enumerate 1≤H≤N≤256. Obtain each floor by integer cube root of c³N⁴H² or of the integer part of c³N⁴/H, respectively. The 32,896 cases all pass at c=9 and c=32. At c=8, 15,764 fail the strict count.
- In the same grid 31,990 cases have M≥2Q with the triangular Q above. If M=lQ+r then twice Q times the minimum sum of first exponents exceeds or equals M²−QM by exactly r(Q−r). The identity and lower bound hold in all those cases.
- For N from 1 to 5, use all ordered pairs of recovered triples from {0,…,N−1}³. Multiplying the three ordinary Lagrange factors gives the equality indicator in all 20,515 cases. For h in {−1,0,1}⁴ and v in {−2,…,2}⁴ with h·v>0, take η=min(1,h·v/‖v‖²). All 20,800 trials give ‖h−ηv‖²<‖h‖².
- With A an integer from 1 through 100 and δ from 1/100 to 1 by hundredths, the 10,000 pole comparisons give 1−1/(1+Aδ)=Aδ/(1+Aδ)≤Aδ.

These finite trials check specific identities and failures. The uniform bound for the degree multiplier uses the inequalities above. Neither the examples nor that refinement gives a numerical zero-free constant.
