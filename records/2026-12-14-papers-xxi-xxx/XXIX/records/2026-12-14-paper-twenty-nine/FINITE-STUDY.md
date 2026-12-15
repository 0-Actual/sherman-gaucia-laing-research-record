# Paper XXIX · Finite study

Exodus 25:40 and Hebrews 8:5 ask what the pattern preserves. Leviticus 19:36 and Matthew 7:2 ask where the measurement was taken. In the examples below, try removing the monodromy operator or enlarging the measured summand. The change in the conclusion is the point of the test.

## 1 · A pure chain with an unbounded Weil part

Take Q=t² for t equal to 2, 3, 4, 5, 7, 8, 9 or 11. Take d from 0 through 12 and a chain of length d+1. Assign the j-th vector the Frobenius value t^{d−2j} for 0≤j≤d. Sending each vector to the next and the last to zero gives a nilpotent operator N. The ratio of consecutive values is 1/Q and the paired values multiply to one. Of 104 chains, 96 have d>0. On these the whole determinant has modulus one, the top value exceeds one, and deleting N destroys weight-zero purity. This tests the distinction in (2.3) and Lemma 3.2.

## 2 · Why the local field matters

For p=2, 3, 5, 7 and degree limit d=2 or 3, enumerate the p^d coefficient lists for c₁u+⋯+c_d uᵈ over 𝔽_p. The eight families have 590 lists in total. Count the nonzero polynomials which vanish at all residue values.

| p | Degree at most 2 | Degree at most 3 |
|---|---:|---:|
| 2 | 1 | 3 |
| 3 | 0 | 2 |
| 5 | 0 | 0 |
| 7 | 0 | 0 |

For example u²−u vanishes everywhere on 𝔽₂. Substitute the indeterminate T and retain terms through degree d. The coefficients are still visible in 𝔽_p[T]/(T^{d+1}), so a nonzero polynomial in this list does not vanish as a formal expression. Lemma 2.1 uses the infinite local field, where the coefficients may themselves be local-field elements. These finite lists illustrate the risk of substituting only residue values.

## 3 · Local factors and the open orbit

With x=Q^{−s}, begin a chain with eigenvalue c, then c/Q, …, c/Qᵈ. For a nonterminal eigenvalue a the corresponding dual quotient value is Q/a. The factor (1−xa)/(1−1/(xa)) reduces to −xa. The identity in (3.1) was tested as a rational function for Q=2, 3, 4, 5, 7, 9, c=1, −1, 2, 1/3, and 1≤d≤5, giving 120 products. At xa=1 direct evaluation of the unreduced quotient would give 0/0.

For a separate two-dimensional test take F=diag(1,Q), N=mE₁₂, and the conjugation action on trace-zero matrices. The opposite root vector E₂₁ has eigenvalue Q and bracket m·diag(1,−1) with N. The obstruction reappears at m=0. For Q=2, 3, 4, 5, 7 and integers m from −10 to 10, exactly five of 105 cases have this zero bracket.

In three dimensions take F=diag(9,1,1/9). The operators E₂₁+E₃₂ and E₂₁ have kernels of dimensions 1 and 2. The corresponding brackets from the 9-eigenspace into the diagonal plane have ranks 2 and 1. Thus the first operator passes the adjoint regularity test, and E₂₃ obstructs the second. The reader shows the separate local factors.

## 4 · Count inversions, then check the specialization

Use the permutation root system on n coordinates. For each permutation w choose every subset L of simple positions i satisfying w(i+1)=w(i)+1. This enumerates cases carrying the chosen simple roots into simple roots. Choose the leftmost descent of the current permutation. Adjoin it to L and multiply the longest elements of the enlarged and original subgroups in that order. Each longest element reverses the contiguous blocks joined by its simple positions. Remove this right factor, transport L, and continue to the identity. Pull every inversion back by the inverse of the product already removed. Require strictly decreasing length, additive lengths, disjointness and exact recovery of the original inversions.

| Coordinates | Admissible pairs | Elementary steps |
|---|---:|---:|
| 2 | 3 | 1 |
| 3 | 11 | 11 |
| 4 | 49 | 102 |
| 5 | 261 | 946 |
| 6 | 1,631 | 9,215 |

The total is 1,955 pairs, including identities. These type A examples test the transport convention of (4.4). The proof in Lemma 4.3 is needed for arbitrary root systems.

For the three simple reflections in the word s₁s₂s₁, read from the right. The pulled-back roots are α₁, α₁+α₂, α₂. Their coordinates X, XY, Y restrict to u, u³, u² when X=u and Y=u². But 1/(1−Y/X²) has no meromorphic restriction along that entire line. Similarly, if the pullback of the target generator is (u−2)/(u+1) times the source generator, the coefficient at 3 is 4. Multiplying the target generator by u−3 would create a spurious pole.

For 1≤i<j≤13 compare (1−iu)(1−ju) with the expanded polynomial. All 78 choices have the same product after replacing the two named factors by their product and 1. The product records both zeros but cannot allocate either to a named factor. The extra zero-free hypotheses in Proposition 5.1 are essential.

## 5 · A denominator pole could mask an error

Set Q=16. Use weights 1/2 and 5/4 on positive blocks of dimensions 2 and 3. The dual numerator arguments are 1/2 and −1/4. An eigenvalue 1/2 in the second dual kernel gives 1−16^{1/4}/2=0. Its size alone is within the tempered bound. What excludes the pole here is that all denominators are regular and nonzero, no numerator L-factor has zeros, and the total coefficient is regular and nonzero.

The weighted sum is 2·(1/2)+3·(5/4)=19/4. Thus the determinant has modulus 16^{−19/4}=1/524288. Purity on that very summand forces one. Adding the opposite summand gives a reciprocal contribution and conceals the difference. Replacing 5/4 by −1/3 instead makes the sum zero and violates strict positivity.

A separate check takes Q=2, 3, 4, 5, 7, 9, two ordered integer weights in 1 through 3 and two ordered dimensions in 1 through 5. All 1,350 positive determinants lie strictly between zero and one, and multiplication by the opposite determinant gives one.

## 6 · What remains a theorem input

These tests do not construct the global parameter, establish the Whittaker comparison for representations, globalize a supercuspidal input or prove purity at a removed point. Theorem 5.2 is a local implication. Chapter 6 supplies its hypotheses at all places by using the companion’s unramified conclusion, an occurring global parameter and the local monodromy theorem for curves.
