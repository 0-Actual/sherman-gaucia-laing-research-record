# Paper XXVII · Finite study

The questions follow the seven chapters. These small calculations isolate steps that a reader can repeat by hand or with exact arithmetic. Counts from different tests describe different input sets.

## 1 · Vary the second function

Deuteronomy 19:15 and John 8:17. Can the first witness alone distinguish zero from a nonzero vector?

Use the bilinear dot product without conjugation. Take two Gaussian integers whose four real and imaginary coordinates range from −4 to 4. Of the 6,560 nonzero vectors, 160 pair to zero with themselves. Indeed z₁²+z₂²=0 requires z₂=±i z₁ with 80 nonzero choices for z₁. Point tests recover both coordinates in every case. For measures, δ₂−δ₅ has total mass zero and first moment −3. Agreement of a single moment can hide the support.

## 2 · Check the arrows

Leviticus 19:36 and Matthew 7:2. Does inverting either input preserve the scalar?

Take A with rows (2,1),(0,1) and B with rows (1,0),(1,3). On the four matrix units, h↦BhA has trace tr(B)tr(A)=12. Inverting A gives 6. Inverting B instead gives 4. Here the underlying functor is the identity. In a second check the matrix with diagonal q, upper entry 1 and lower entry 0 has a nonzero square-zero difference from qI for q=2,3,4,5,7,9. Both eigenvalues have the prescribed modulus. That fact alone cannot rule out a Jordan block.

## 3 · Fix a weight and check the direction

Proverbs 11:1 and Luke 14:28. Which order is sufficient to see every monomial in a fixed weight?

In the quotient by (xy)ᴺ take weight w=a−b for xᵃyᵇ. The monomials have (a,b)=(j+max(w,0),j+max(−w,0)) with 0≤j<N. Modulo (x,y)ˢ the last one survives first at s=|w|+2(N−1)+1. For N=1,…,12 and w=−30,…,30 all 732 sets reached that threshold. Testing through two further orders gave 21,408 stages.

For the standard area form and a matrix with rows (a,b),(c,−a), the half-pairing of its image of (x,y) with (x,y) is axy+(by²−cx²)/2. Differentiation in (s,t) gives s(ay−cx)+t(ax+by). For 78 triangular blocks with diagonal r^(1−n), r=2,3,4,5,7,9 and n=2,…,14, subtraction from the identity is invertible even with a unit upper entry.

A signed swap S with rows (0,1),(−1,0) followed in the product SU by the upper unipotent U with off-diagonal 4 gives trace −4 and determinant 1. Both factors have unit-modulus eigenvalues. Their product has a root of modulus greater than one. In contrast a unipotent on a separate tensor factor commutes and preserves the characteristic polynomial. The inverse homotopy uses a minus sign. In a two-term complex with differential E₁₂ and H=(1−q)E₂₁ the homotopy gives (1−q)I. Replacing H by −H/q gives (1−1/q)I for all q from 2 through 11.

## 4 · Separate the two gradings

Exodus 25:40 and Hebrews 8:5. Does the differential square to the intended potential before passing to Hom?

With D given by rows (0,z),(x²,0), D²=zx²I. The odd maps E₂₁/z and E₁₂/x² contract the identity on the respective invertible charts. The signed Hom differential squares to zero on all four matrix units. In the simple SL₂ strings of highest weight 0 through 48, 24 strings contain weight −1. Of two indices at least −1, a sum of −2 forces both to be −1. The loop over ordered indices within each string visited 40,425 pairs including those outside the lower bound.

A separate four-dimensional example uses X with off-diagonal entries 1, Y with upper entry −i and lower entry i, and g=diag(1,−1). The first two matrices have zero diagonals. Put G=g⊗g and take generators X⊗I,Y⊗I,g⊗X,g⊗Y in that order. On matrices a use L(a)=ca and R(a)=GaGc for each generator c. The common kernels of L−R after one through four generators have dimensions 8,4,2,1. For an odd kernel element multiplication on the right by G gives an ordinary intertwiner. Invariance under G is a further condition.

## 5 · Test transport before and after identification

Leviticus 19:36 and Matthew 7:2. Does a formula for an ordinary arrow act correctly on a graph coefficient?

Let ϕ conjugate by the upper unipotent with off-diagonal 2, A be lower unipotent with entry u, and m have diagonal 1 and off-diagonals v,w. With u,v,w in −3,…,3, the identity Aϕ(A)ϕ(m)A⁻¹=Aϕ(Am)A⁻¹ holds for all 343 triples. Acting directly by Aϕ(m)A⁻¹ instead of ϕ(A)ϕ(m)A⁻¹ changes 294 answers. For a Jordan block F of size n and diagonal t, the alternating sum of its principal minors gives (1−t)ⁿ. For 1≤n≤5 and t=1/2,1/3,2,3 the inverse action gives (1−1/t)ⁿ and neither vanishes.

## 6 · Distinguish a zero mass from a missing orbit

Proverbs 11:1 and Luke 14:28. What can an incorrect cyclic order or a missing test conceal?

For binary-entry two-by-two matrices A,B,C there are 16³ ordered triples. Contracting the indices as A_{ji}B_{kj}C_{ik} gives tr(CBA). Replacing it by tr(ABC) changes 1,560 answers. The product of separate traces changes 2,318. The degree-two normal example at q=4 sums to −1/3 before twisting. Its alternating sign comes from local cohomology. The twist −1 gives 1/5.

For k=±1 with equal weights, p=(1+k/2)/(1−k/4) and H=−2+3k give zero mean for pH. Multipliers 3/2−k and k(3/2−k) recover −2 and 3. The relative error in removing p after truncating at n=19 is 1/1,048,576. For the upper-block inclusion of 𝔰𝔩₂ in 𝔰𝔩₃, the adjoint ranks at E₁₂ are 2 on the subalgebra and 2 on its complement, dropping to zero at the boundary.

## 7 · Keep the orbit and the field separate

Genesis 1:4 and John 1:5. Which data still separate the labels after compact twisting?

For each partition of 1 through 16 form the combined strings of weights b−1,b−3,…,1−b for the parts b. Subtraction of successive multiplicities two weights apart recovered all 914 inputs, including 231 of size 16. For SL₂ at √r=2, the positive parts for sizes 2 and 1+1 are (2,1/2) and (1,1). At √r=1 they coincide. For the five distinct trace values in chapter 7, the Vandermonde determinant is the product of all positive differences, 10125/4. Inversion recovered all 3⁵ signed mass vectors.

In a field containing √2 consider the line with row (1,a+b√2) for integers a,b in −11,…,11. The determinant with its conjugate row is −2b√2. Exactly 23 lines are unchanged. The other 506 ordered inputs each give the full rationally defined plane when combined with the conjugate. This checks a quadratic example. The fixed-field proof in §7.2 requires every automorphism over ℚ.
