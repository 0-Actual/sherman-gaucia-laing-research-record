# Paper XII · Testing the steps

These calculations accompany [The weight of rare twists](Paper-Twelve-QEL-Reading-Edition.html). All counts refer to the indicated grids, including repeated parameter values where specified. An exercise can expose an invalid inference even when it uses formal numbers with no associated elliptic curve. An exact finite identity, a truncated numerical comparison and a general proof have different scopes.

## 1. Weigh the outliers

For each n from 4 to 1004 form 2n³ entries. Use n³−n² zeros, n³ ones and n² entries of height h. Set h first to n and then to ⌊√n⌋. The mean is 1/2+h/(2n), the second moment 1/2+h²/(2n). For integer H in {1,2,3,10,31,100,999}, sum the values strictly above H and divide by 2n³. This tail is at most the second moment divided by H+1. The excess mean above 1/2 is at most H/(2n) plus the tail. Both inequalities passed in 14,014 cases. The two sequences have the same limiting frequencies and different limiting means.

## 2. Preserve the signed class

For each q in {2,6,30,210} enumerate signed nonzero squarefree b with |b|≤3000. Put u=gcd(b,q), t=b/u, and choose ε so εt≡1 modulo 4. Check (εu)(εt)=b and gcd(εt,q)=1. All 14,592 reductions passed. Dropping ε on u changes the product in 7,296. The maximum numbers of preimages were 4, 8, 16 and 32.

For c=±1 take all residues m modulo 105. Use the four coordinates c and the Legendre symbols at 3, 5 and 7. Compare each monomial of individual degrees 0 to 4 with the product of local expectations. All 1,250 means agreed. The probability of zero modulo p is 1/p here. Excluding multiples of p² instead gives (p−1)/(p²−1)=1/(p+1).

## 3. Track phases and recover the original parameter

**Gauss factors.** Take odd moduli below 220, adjoining powers of 3, 5, 7 and 11 through exponent 7 and value 4000, without duplicates. For each l take the union of integers from −22 to 22 and {l,−l,3l,1−l}. Sum (a/l)exp(2πiah/l) over a modulo l and divide by ε_l√l. Compare against the product of the prime-power values in Lemma 3.3. Across 118 zero and 5,626 nonzero frequencies the largest observed absolute discrepancy was below 7×10⁻¹⁵. The floating check used tolerance 10⁻⁹.

**Poisson sign.** Take W(x)=exp(−π(x−t)²) for t=0, 1/4, 5/8. For each odd l below 80 and U in {1/2,1,3/2,3,7,14}, compare the scaled sum over |m|≤⌈10U⌉ with the Fourier series over |h|≤⌈10l/U⌉ in (3.9). Use the phase exp(−2πithU/l). All 720 errors were below 10⁻¹⁰. Reversal changed 235 results by more than 10⁻⁸. All 240 unshifted cases missed the reversal. These are numerical Gaussian examples, separate from compact Fourier support.

**Recovery.** Use squarefree |d|≤800 with d≡1 modulo 4 and gcd(d,30)=1. For p in {7,11,13,17,19}, the 1,025 products dp² were distinct. Of these, 81 had p dividing d. Test formal coefficients (a+1)χ_d(p)ᵃ at exponents 0 to 5, with a second coordinate at 23 of degree 0 to 3. Recover by convolution at p since χ_{dp²}(p)=0. Keeping only degrees zero and one in the restoring factor misses 14,684 of 24,600 cases.

**Complete intervals.** Let x,y,z denote the symbols at 3,5,7. Average (SH−A)² where S=1+kx+cy+zx+2x² and H=1−lcy+xyz. Use c=±1, k from −3 to 3 and l,A from −2 to 2. All 350 complete averages modulo 105 equal the corresponding independent model averages with local weights 1/p and (p−1)/(2p) for each sign. The initial 70 residues disagree in 348 cases. Exact periodicity alone does not give the incomplete interval estimate.

## 4. Test parity and the last piece

For 1≤k≤9 and 0≤m≤k+6 integrate z^(m−k−1)exp(z²) on the two upward lines Re z=±2, with factor 1/(2πi), imaginary step 1/64 and endpoints ±16. Compare the right line minus the left with 1/((k−m)/2)! when k−m is nonnegative and even, otherwise zero. All 108 numerical checks agreed within 10⁻¹⁰. At m=k+1 the residue vanishes yet the right integral is 1/(2√π).

For J=1,…,10 use the ramp f(x)=min(1,max(0,4x−1)) at 2ʲw with w=i/(4·2ᴶ) for i from −3 to 4·2ᴶ+2. Sum f(w), successive differences up to j=J and 1−f(2ᴶw). All 8,244 sums equal one. Omitting the last term changes 50. This tests the partition, with no smoothness claim about a linear ramp.

For each population size m from 2 to 150 take both factors equal to √m at the first point and zero elsewhere. Each factor has root mean square one while the product has root mean square √m. Multiplication of the norms fails in all 149 examples. A uniform bound on one factor suffices instead.

## 5. Truncate, compare and invert

**Degrees.** Expand ∏(1−2χ_p z+χ_p²z²) over 3,5,7,11 for each residue 0 to 104. Compare retaining degrees through m in {0,…,7} with selecting indices by total exponent. All 840 agree. Using the entire product changes 678. This tests the counting of repeated primes.

**Independence.** Use the blocks {2,3}, {5,7} and an uncancelled prime 11 with c=±1 at two. Set D_p(b)=1−v+v² for v=Z(p)p^(−1/2−b). Divide the product at s on each of the first two blocks by its product at b. For the truncation replace the numerator by one minus the sum of its v values at s. On the last block use 1/D₁₁(b) unchanged. Use s and Re b in {1/8,1/2,1} and Im b in {−2,1/8,0,1}. Enumerating the independent local atoms gives 72 products and 5,832 joint observations. The exact product norm and the product of block norms differed by less than 10⁻¹⁰. The relative truncation error never exceeded ∏(1+εᵢ)−1 plus 10⁻¹⁰, with εᵢ the block error norm divided by its exact norm.

**Derivatives.** For r=0,…,8 and k=2r+4,…,300, test −10k, −k, −√k, −0.1, 0, 0.1, √k, r, k−1/2, k, k+1, 10k. Use the derivative ratio in Lemma 5.7 or zero above the cutoff. Multiply its absolute difference from one by k/(1+|z|)². All 31,212 samples were below 27. This maximum does not determine a global constant.

**Inversion.** Use ℓ=12,32,125, k=1,…,9, n=1,…,200 and θ=−2,0.51,1,4. With s=k/ℓ and y=s log n, compare exp(−y/2−iθy) and n^(−s/2−iθs). All 21,600 comparisons agreed within 10⁻¹². Reversing the frequency sign changed 21,492 by more than 10⁻⁸.

## 6. Count the layers

For k=8,16,…,256 and j=1,…,16 divide 2^(−3jk/2) by the squared amplitude threshold 2^(−jk). The quotient is 2^(−jk/2). Multiplication of that amplitude by 2^(jk/8) yields 2^(−3jk/8). All 512 checks used exact rational values.

For R=1,…,25, K=R+1,…,50 and r=0,…,100 verify R·1_{r>R}+∑_{k=R}^{K−1}1_{r>k}=min(r,K)·1_{r>R}. All 93,425 identities hold. In 63,550 cases omission of the additional charge for r>K would undercount. As a separate denominator test, twice the direct squarefree count agreed with twice ∑ μ(b)⌊Y/b²⌋ over b≤√Y for all 10,000 integer heights through 10,000. At the last height there are 12,166 signed parameters.

## 7. Separate fixed exponential and power moments

Take each nondecreasing list of length 1 to 5 with entries from 0 to 6. Mark the entries r≥2. For bases b=2,3,4 bound the square of the marked sum of bʳ by the marked count times the full sum of b^(2r). For b=1/2,1 bound the marked sum directly by the marked count. Repeat the squared-sum test with rᵐ at m=1,…,5. All 3,955 exponential and 3,955 power tests hold. The source’s uniform integrability claims require the indicated theorems in addition to these finite inequalities.
