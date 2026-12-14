# Paper Eleven · Experiments a reader can repeat

Proverbs 11:1 asks for an honest weight. Matthew 7:2 turns the measure back on the person doing the measuring. Before running any experiment, name the quantity on each side. Keep the failed comparison. A wrong hypothesis can leave a plausible number.

These QEL examples accompany the [reading edition](Paper-Eleven-QEL-Reading-Edition.html). Counts below describe finite loops with inclusive endpoints. A formal example tests an implication without asserting that an elliptic curve realizes the inputs.

## 1 · Test the direction of a comparison · §§1–3

Take 57, 59 and 4 objects in coranks 0, 1 and 2. A statement identifying the rank for the first two groups guarantees 57 and 59 as lower bounds. Assign rank zero to the remaining four and the first implication still holds. Add the reverse implication at low rank and this assignment is forbidden. The low counts are now exact. The claim of finiteness for 116 objects still has room for additional cases.

For finite descent, subtract the dimension of rational two-torsion before comparing dimensions. If the adjusted dimension is 2, both 2 + 0 and 0 + 2 are compatible with a nonnegative corank plus a paired quotient. At dimension 1 only 1 + 0 works. This exercise does not prove that the quotient carries the required pairing.

## 2 · Coefficients and precision · §§4–5

Start with A = 12i, η = i, ψ = −i, t = 2 and s = −1. Compute B = (tη − sψ)A = −12 and C = tηB − pη²A = (12p − 24)i. At 5 the arithmetic gives 36i, but the proposed quotient η/ψ = −1 is impossible because both 1 and −1 are squares modulo 5. At 7 the value 60i is compatible with the quotient for the indicated sign. That checks one local condition.

For a second experiment let s range from 0 through 49. Test

    4 ≥ min(M, (5 + s)/2 − 3).

At M = 4 every s passes. At M = 5 only 0 through 9 pass. An observation at the cutoff hides the upper bound. The strict inequality in the precision hypothesis matters.

Two linear forms x + y and x − y have equal squares on each coordinate vector. At (1,1) their squares are 4 and 0. For all ordered coefficient tuples (a,b,c,d) in [−4,4]⁴ with a² = c² and b² = d², test (a+b)² = (c+d)². There are 161 successes and 128 failures. A basis-only test can admit inconsistent signs.

## 3 · Rooted minors and a bound · §§6–7

Label n interior vertices and t boundary vertices. Use n = 1,2,3 and t = 2,3. Allow every unordered edge touching the interior, with no loops. Enumerate all subsets of the allowed edges. For each graph form the Laplacian over the field of two elements by adding a block of four ones at each edge’s two endpoints.

- The interior minor counts modulo two the spanning forests with one boundary vertex per component. Discard every cyclic choice and every component with no boundary vertex.
- For each unordered boundary pair append one endpoint to the row indices and the other to the column indices. Count forests in which just that pair shares a component and all other boundary vertices are separate. Compare parity with the new minor.
- Over 4,780 graphs there are 2,678 singular interior minors. Of 13,244 pair comparisons, 1,502 have a nonzero pair minor despite a singular interior minor. With one interior vertex connected to both boundary vertices, the interior entry is zero and the enlarged determinant is one.

A formal check on uniformity follows. Subtract W + K + t + c₃ and then c₂ from 2W + s + t − c₁. The result is W + s − K − c₁ − c₂ − c₃. A common bound K ≤ 10 gives a common lower estimate. Test W = 0,…,14, K = 0,…,10, s = 0,2,…,10, t in {0,2,28,1000} and each cost in {0,1,2}. All 106,920 tuples satisfy the bound, with 9,720 equalities. If K grows with W, for instance K = W, the same cancellation of t no longer supplies growth in W.

## 4 · Symmetry and the active set · §§8–9

Enumerate symmetric binary matrices of sizes 2 through 5 by their upper triangles, including the diagonal. For every i < j flip both off-diagonal entries ij and ji. The sum modulo two of the old and new determinants equals the principal minor deleting i and j. Use determinant one for the empty matrix. There are 334,024 tests, including 192,368 from singular matrices. Drop symmetry and start with rows (0,1), (0,0). Both determinants vanish while the empty minor is one.

Now choose dimension b = 1,…,6. For each nonzero binary form f, every binary form u, each bit d and every vector x, add the correction u + df to u. The new value is d f(x). It equals d on the active set and zero elsewhere. All 588,264 comparisons agree with that rule. Replacing it by the constant d produces 147,066 failures. In particular a linear form cannot equal one at zero.

## 5 · A local sum and a unit pivot · §§10–11

For p in {3,5,7,11,13}, r = 1,…,5 and q = pʳ ≤ 25,000, choose v = 0,…,5 and a = 1,…,p−1. Sum over the units y modulo q the r-th power of the Legendre symbol (y/p) times exp(2πi a pᵛ y/q). For even r the expected value is q − q/p when r ≤ v, −q/p when r = v+1, and zero otherwise. For odd r it vanishes except at r = v+1, where it is (a/p)εₚ q/√p with εₚ equal to 1 or i according as p is 1 or 3 modulo four. All 816 direct complex sums agreed within absolute tolerance 10⁻⁷. This is a numerical check.

Work next modulo 2ʲ for j = 1,…,4. Let a,b,c and r run independently over the even residues. Set u = 1 + r and w = u⁻¹. Take D with rows (a,b) and (c,u). Multiplication by the column (1,−wc) gives the column (a−bwc,0). Left multiplication by (1,−bw) gives the row (a−bwc,0). Write h = diag(0,w). Adding hD to the outer product of (1,−wc)ᵀ and (1,0) yields the identity. Adding Dh to the outer product of (1,0)ᵀ and (1,−bw) does too. All 1 + 16 + 256 + 4,096 = 4,369 choices pass. An even pivot need not admit w.

## 6 · Check two signs separately · §12.4

Let L = 0,…,16, s = 0,2,…,18, A = 0,…,9, U = 0,…,11 and i = 0,…,s. Put X = L + U and H = s − i + A + U. Direct subtraction gives

    (X − i) − H = L − s − A.

All 204,000 substitutions agree. For the 183,600 positive indices, replacing −i by +i increases the result by 2i. Also replacing H by H + 2i hides the mistake. For X = 9, i = 2, H = 6 the correct answer is 7 − 6 = 1. The two errors give 11 − 10 = 1. Check the two terms separately.

## 7 · One more bit · §13.6

For odd ℓ the valuation of ℓ(ℓ+1)/2 at two is v₂(ℓ+1) − 1. Divisibility by 2ᵃ therefore requires a+1 bits on ℓ+1. For a = 3, both 7² and 31² are one modulo 16. Yet 28 is four modulo eight and 496 is zero. The test on the square does not suffice.

For every odd ℓ from 3 through 999 and a = 1,…,11, test that equivalence and also test divisibility of the binomial coefficient C(ℓ²,2) by 2ᵃ against divisibility of ℓ² − 1 by 2ᵃ⁺¹. Both equivalences hold in all 5,489 pairs. These are arithmetic tests over odd integers.

## 8 · Signed density · §14

Strip square factors from each signed integer n to obtain d with n = m²d, m positive, d squarefree. Accept d when it is positive and one modulo three, or negative and divisible by three. Count accepted n of both signs through absolute value X as A(X), with zero excluded. Count only accepted squarefree n as S(X).

For every X from 1 through 20,000 both identities hold. Sum over positive m ≤ √X, rounding each argument down.

    A(X) = ∑ S(X/m²)
    S(X) = ∑ μ(m) A(X/m²)

At the last cutoff A = 12,500 and S = 7,596. To check the inverse, give m weight zero if a prime square divides it and otherwise weight (−1) raised to its number of distinct prime factors. Now use divisibility by four as the property on n itself. A(X) = 2⌊X/4⌋ and S(X) = 0. The inverse fails at all 19,997 cutoffs starting at four. The missing hypothesis is invariance under multiplication by squares.

The limiting passage in §14 uses the summable tail 2∑_{m>M} m⁻² beyond a fixed cutoff M after division by X. Finite counts alone cannot establish the limiting frequency. See [evidence and limits](REVIEW-NOTES.md) for the inputs that remain necessary.
