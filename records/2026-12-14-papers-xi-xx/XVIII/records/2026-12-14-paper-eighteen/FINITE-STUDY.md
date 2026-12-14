# Paper XVIII · Eleven finite checks

Each check isolates a claim or tests the need for a hypothesis. Each set reproduced its recorded data on replay. A computation with matrices does not by itself give a Galois representation, a field extension or an automorphic form.

## 1 · Traces and the completed algebra

Pair diag(−1,1) with a matrix whose diagonal entries run independently through the odd integers from −7 to 7 and off-diagonal entries through the nonzero even integers from −8 to 8. All 4,096 matrices have odd determinant and reduce to the identity. Over characteristic zero both coordinate lines are moved.

Enumerate all matrices M over the four rings below. Group them by the ordered pair tr(M), tr(M²) and record the possible residues of det(M).

| Modulus | Matrices | Trace pairs | Determinants per pair |
|---|---:|---:|---:|
| 2 | 16 | 2 | 2 |
| 4 | 256 | 8 | 2 |
| 8 | 4,096 | 32 | 2 |
| 16 | 65,536 | 128 | 2 |

Within each pair the two determinant values agree modulo half the modulus. With both traces known to one additional bit, the identity tr(M)²−tr(M²)=2 det(M) recovers the determinant modulo the original modulus. These two traces alone do not encode an integral determinant law.

For each n from 1 through 25 evaluate the product of T−2ⁱ, i=1 through n, at all the roots and at zero. The roots all give zero, while the valuation at zero runs from 1 to 325 by n(n+1)/2. The reader explains the corresponding inverse-limit map.

## 2 · Determinant and excluded groups

For exponents e=3 through 11, enumerate units modulo 2ᵉ by sign times a power of 5. For each power character z↦zᵃ with 0≤a≤7, test every w from 0 to 15 of the same parity. On the generator use β(5)=5^((w−a)/2) and β(−1)=1. At each precision use both signs and the powers with exponent 0 up to 2^(e−2) exclusive in steps of max(1,2^(e−5)). The total was 7,936 comparisons of αβ² with zʷ. Odd squares modulo 8 all give 1.

The Gram matrix of the trace pairing in the trace-zero basis has diagonal entry 2 and a two-by-two exchange block. Its determinant is −2. Enumerating permutations and taking the least common multiple of their orders gives exponents 6, 12 and 30 for A₄, S₄ and A₅. All divide 60.

## 3 · Cutting the curves

For U from 0 to 32 and κ from 0 to 12, test marked and unmarked ledgers. Use effective κ=0 when unmarked. Choose d_A by doubling from 4 until strictly above U+κ+3. Choose a relative degree by doubling from 2 until strictly above U+4. Set d to their product and m to that relative degree when marked, otherwise zero. All 858 choices passed the strict cuts with both bad-prime counts at U. For unmarked rows the repeated κ input is a control, so these are not 858 distinct field configurations.

At (d_A,u_A,κ)=(8,3,2) the first lower bound equals 8. At (d,m,u₀)=(16,4,4) the last equals 16. These are separate boundary tests. At (16,8,2) both degree thresholds pass but the connecting bound is only 10. For the transvection over 𝔽₂ with upper-right entry one, two of the three nonzero vectors have spanning orbit. Neither retains it on the kernel.

## 4 · Trace of powers

Use every matrix in the table of Check 1. For each exponent j from 1 to 12, compare the trace of the product computed by multiplication with the polynomial given by P₀=2, P₁=X and Pⱼ=XPⱼ₋₁−aPⱼ₋₂, at X=trace and a=determinant. All 838,848 comparisons agreed. I and −I over characteristic zero show why the square does not uniquely identify the trace.

## 5 · The corner

Let B be the two-by-two matrix order over k[[t]] in which the lower-left entry belongs to (t). For e=e₁₁ the products through e give the entry ideals of BeB with minimum valuations (0,0) in the top row and (1,1) in the bottom. Thus the quotient is supported at t=0. This models generic fullness. It does not identify the actual block.

For powers of 2 with exponents 3 through 12, the odd squares were exactly the residues congruent to 1 modulo 8. Each unit group had four square classes. In k[t]/(t²) the ideal (t) survives its own reduction but maps to zero in the reduced ring. In the two-variable truncations with both exponents below n, killing the first variable leaves n basis monomials for every n from 1 to 64.

## 6 · The uniform survival requirement

For every unit a of 𝔽₂[t]/(tⁿ) for n=1 through 11, construct its inverse by a finite geometric sum and check the two divisibilities between a−1 and a⁻¹−1. All 2,047 passed. In the n=2 ring the distinct units 1 and 1+t have the same square.

For the split product H×H enumerate the multiplicities of its two simples from zero to four. Among the 24 nonzero pairs, 16 contain both labels and eight contain only one. A nonzero module need not survive tensoring against both labels. The proof needs the additional local comparison.

## 7 · Growth degree

For d=1 through 4, n=1 through 80 and c=1 through 8, put H(d,n)=binomial(n+d−1,d) for positive n and zero otherwise. Count by the exponent of the first variable. In 2,560 cases the count below total degree n with first exponent below c agreed with H(d,n)−H(d,n−c). For k[[x,y]]/(xy) the length is 2n−1, but quotient by x still gives degree one. With endpoint growth at least two and s≥3, the inequality s−1+endpoint≤4 leaves only (3,2).

## 8 · The sign type

Act by all six matrices of GL₂(𝔽₂) on the three nonzero column vectors. Three permutations are odd. The upper transvection is among them. On each symmetric power n from 0 to 24 form the signed action minus identity. Its upper triangular entries are −binomial(j,i)−δᵢⱼ. The determinant equals (−2)^(n+1), nonzero over ℚ₂ and zero modulo 2. A parity check for d=−15 through 15 uses n=d mod 2 and a=(d−n)/2.

## 9 · Uniform approximation

At every e from 3 to 13 raise all odd residues modulo 2ᵉ to 2^(e−2) and to one less than that exponent. The results are 1 and the multiplicative inverse, respectively, across 8,188 residues. For the failure test on null sequences, evaluate 2⁻ⁿvₙ on vₙ=2ⁿ for n=1 through 80. Each value is 1 although every earlier coordinate vector is killed. The example in Chapter 5 supplies the general argument.

## 10 · Sign, twist and dual

For e from 3 through 10 test both signs, integer exponents 0 through 16 and all even X modulo 2ᵉ. The binomial expansion truncated before degree e agrees with direct evaluation of the signed power in 34,680 cases. At these precisions, for traces 0 through 7, odd determinant inputs 1 through 15 and all odd twisting units, verify the inverse twist on trace and determinant in 65,280 cases. For all 1,536 invertible two-by-two matrices modulo 8, the inverse transpose has trace t/d and determinant 1/d. These are finite identities. The infinite interpolation needs the argument in §5.2.

## 11 · The last three dimensions

Use the 1,056 ordered pairs of distinct integers from −16 to 16. Their four pairwise differences contain one negative degree, giving the formal local count 5−(1+1)=3. The 33 equal pairs have no negative degree. This checks the subtraction only.

At the crossing uv=0 the number of monomials of degree below n on four variables, excluding multiples of uv, is binomial(n+2,3)+binomial(n+1,3). Verify this for n=2 through 25. The quotient u=0 retains just the first summand. Both have growth degree three despite the proper quotient. In the separate polynomial model u(v−2)=0 on the integer grid from −10 to 10 there are 41 solutions and 20 with u nonzero. These are polynomial samples. The argument for the completed local ring in Chapter 6 instead uses the component v=2 itself.
