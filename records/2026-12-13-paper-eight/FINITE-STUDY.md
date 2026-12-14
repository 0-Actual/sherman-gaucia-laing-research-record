# Paper Eight · Calculations for a second reading

Proverbs 18:17 asks for examination of a first account. Acts 17:11 commends testing the message received. These exercises let a reader check the smaller claims in the [reading edition](Paper-Eight-QEL-Reading-Edition.html) independently. All ranges include their endpoints. Use exact integers, fractions and arithmetic modulo the indicated primes.

## 1. Why the index calculation needs both tests

Represent a+b√2 by (a,b). Send it to (a+b,a−b), multiplying target coordinates separately. For a second input c+d√2 the source product has coordinates (ac+2bd,ad+bc). Applying the map to this product differs from multiplying the two images by (bd,bd).

For a,b,c,d from −5 to 5, all 14,641 pairs preserve addition. There are 11²·10²=12,100 failures of multiplication. Both the unit and injectivity survive. This is a test of the logical implication in isolation.

For a separate modular test take q in {3,5,7,11,13}, K from 1 to 3 and retain q>K+1. Put m=q^K. Take x from −20 to 20 and b,c from −5 to 5. Use numerator 4x+mb and denominator 4+mc. All 64,493 ratios equal x modulo m. Now change the denominator to 4+(m/q)c. Of 59,983 invertible examples, 44,308 fail. A denominator can be a unit while its known residue is too weak.

## 2. Two valuation tests

For a projective example use b,a,a−b,a−2b,a−3b as five forms. Take a from −25 to 25, b from 1 to 25 and skip tuples with a zero form. For each q in {5,7,11,13}, add the same shift from −3 to 3 to all valuations, representing a rescaling by that power of q. Subtract the smaller of the two shifted coordinate valuations from every shifted valuation.

All 33,740 resulting depth vectors have the same parities as before rescaling. In 16,205 trials a normalized depth is odd and some raw valuation is odd. Using raw valuations alone would also flag 9,997 trials with no odd depth. The illustrative forms do not identify the branch set in the manuscript.

For the odd-pole calculation let q range over the same primes and k over −1,−3,−5,−7. Set b=u q^k for u=1,…,q−1 and t=q^j for j from −5 to 5. Use b′=d=b and compute U=b(1−dt²)/(1+dt²), H′=b′(b′−U²). In all 1,408 cases v_q(U)=k and v_q(H′)=3k. This checks valuations alone.

## 3. Exact point, two supports and the order of the bits

Use b=17, m=1, m_d=17, t=1/17, e=323. Hence U=0 and H′=289. On the first curve take

- x=9226753553/5973136
- y=1005467646233175/14598344384

Squaring y gives x(x−323)(x+969). The ratio x/17 is the square of 442643/46436. On the other curve multiply x by 17² and y by 17³. The twist parameter is multiplied by 17² and both sides by 17⁶. The second point retains the required class.

Changing t to 89/(113·17) gives U=41208/10345 and H′=19753(323/10345)². The enlarged matrix now matters. For a list of primes set the off-diagonal entry at row i, column j to 1 if q_j is a nonsquare modulo q_i, and 0 otherwise. The diagonal is the sum of the other entries in its row modulo two. The test uses B={17}. The two smaller matrices for (17,19) and (17,43) are both zero. Their kernel dimension is two and the vector of nonsquare bits of 3 is outside the image.

| Ordered support | Binary rows of K | Positive candidates from (3.15)–(3.16) | Kernel criterion |
| --- | --- | ---: | --- |
| 17, 19, 19753 | 000 / 011 / 011 | 4 | Pass |
| 17, 43, 19753 | 000 / 000 / 000 | 16 | Fail |
| 17, 19, 409 | 000 / 011 / 011 | 4 | Pass |
| 17, 103, 409 | 000 / 000 / 000 | 16 | Fail |

For each row enumerate binary vectors u,v and one bit δ. Write s and λ for nonsquare bits of −1 and 3 respectively. Retain Ku+diag(λ)v=δλ, (K+diag(s))v=0 and (λ+s)ᵀv=0. These counts are upper tests. They do not count rational points. The 409 pair tests symbols separately. Failure of the sufficient criterion leaves solvability open.

For the new bordering calculation, choose initial size b from 1 to 3 and j from 0 to 3 with b+j≤4. For every binary square matrix of size b+j retain a nonsingular leading b-by-b block. Treat each retained matrix and split as one family. Toggle each of the last j diagonal bits independently. Among 79,479 families there are 405,055 assignments and 145,143 invertible outcomes. Exactly 53,303 families have a unique successful assignment.

In the same fixed matrix, append the remaining principal rows and columns in order. Toggle the new diagonal only if the enlarged principal block is singular. The previous determinant is the cofactor, equal to one. The rule succeeded in all families with 84,836 individual changes. In the manuscript this argument applies after every fixed contribution from J has been included. Recomputing old diagonal sums as the support grows would change the problem.

## 4. Geometry and a sufficient precision

For every divisor m>1 of 210 test whether −m splits at any prime of 210. At an odd prime away from m, use the nonzero square residues. At 2 use −m≡1 modulo 8. The values with no split place in this list are 30,42,70,105,210. With normalized area 8, the branch equation 2g−2+r/2=8/16 leaves (g,r)=(1,1) or (0,5). The label argument in the reader distinguishes them.

For q=3,5,7,11,13, each nonzero residue u and each depth 1 through 8, test u in the prime field and its quadratic extension. To check the extension choose a nonsquare d and enumerate pairs (a²+db²,2ab) modulo q. Every (u,0) occurs. Among the 136 even-depth cases out of 272, 68 have nonsquare unit residue in the original field. The calculation illustrates why an unramified extension can still be needed.

The printed estimates give level O(M²), dimension O(M⁴), positive source height O(M²⁴) and field degree O(M). In (4.15), the largest polynomial factor is g³·g²=O(M²⁰). The remaining factor is at most a constant times 1+log M. Consequently the logarithmic degree cost is absorbed by M²⁴. The lower bound for the complement costs O(M⁴). The resulting c=24 suffices under the cited assumptions.

For each pair of integers c,D from 1 through 50 set k=⌊cD/2⌋+1. All 2,500 pairs obey 2(k−1)≤cD<2k, and 2,497 have k<cD. The reason this suffices is the comparison B²≤C B^(cD/k)+C′ for B≥1. At equality of exponents the powers alone give no bound. This observation supplies neither a smallest precision for the whole proof nor an explicit height constant.

## 5. Rank and precision

Use pair multiplication (a,b)(c,d)=(ac+2bd,ad+bc) over ℤ. With d=(75,−53) and w=(−5,4), verify w=d(1+√2)³ and w³−w=−8d. The coordinates of Q are (799,−565) and (−31800,22486). The norm of its x-coordinate is negative. The square test of −4 modulo 7 fails. The full upper and lower rank arguments are in §5 of the reader.

For odd primes p<100 and 1≤K<p, enumerate K<t≤500. All 473,667 triples with p>K+1 satisfy t−1−vₚ(t)≥K. At p=K+1 there are 24 failures, all at t=p. The coefficient −2d²/5 at degree five supplies a genuine tail failure for p=5, K=4, z=5. This exhibits a failure of the intermediate estimate (5.3). A quotient could still have cancellation.

## 6. Two local orders at each prime

For each prime r≤16000 congruent to 17 modulo 56, find z²≡2 modulo r. For each d=75±53z modulo r, start at one for the identity. For every x from 0 through r−1 add one if x³−d²x vanishes, two for a nonzero square, zero otherwise. Independently write r=a²+b² with a positive odd. The unordered counts agree with r+1±2a at all 77 primes.

For each ordering and K from 1 to 4 solve h≡0 modulo d₁, h≡4 modulo d₂r^K. Of 616 tests, 560 are compatible and 56 fail. The first failing prime is 1249. For a constructive solution put g=gcd(d₁,d₂r^K). When g divides four, multiply 4/g by the inverse of d₁/g modulo d₂r^K/g and multiply the result by d₁. Take a positive representative.

For the thirteen entries in the reader’s last §6 example, apply the same direct point count to the denominator 17 and each of the three rows beginning at 22193, 69457 and 70241 with step 14280. All are prime, all group-order pairs have gcd four, and both orderings admit the displayed congruences at K=3. At 113081 the pair is 112852 and 113312. The input A=9523 and the chosen linear forms are illustrative.

## 7. Sieve and circuit checks

For Z=5,9,13,21,29,42 use all primes 5≤p≤Z. Take the forbidden condition p dividing x and, in a separate run, p dividing xy. Their densities are 1/p and (2p−1)/p². Form the weights in §6.4 of the reader on every squarefree product e≤Z of these primes, including one. All twelve systems give λ₁=1 and the exact lcm quadratic form 1/G. On −14≤x,y≤14 the squared expression majorizes all 10,092 indicators and equals one at all 5,132 survivors.

For the fiber experiment use V, U+jV with j=0,…,3 on each of the three slopes and u₃=Av−u₁−u₂. Vary A from −5 to 5 and p over 29,31,37,41,43. Fix each of the thirteen forms at each field value. Solve for a variable with nonzero coefficient. Normalize each remaining affine equation by its first nonzero linear coefficient. All 25,168 nonzero fibers retain twelve distinct lines. All 715 zero fibers lose distinctness.

Use f=(xy+2)³−y. Form the set of distinct fractions i/j with −8≤i≤8 and 1≤j≤4. Test all 2,025 ordered pairs. Store x,y,2,xy,xy+2,(xy+2)²,(xy+2)³,f as eight separate nodes. The eight gate residuals plus the final output give squared sum f² at correctly evaluated nodes. Four pairs give zero. Adding 1/3 to one node while leaving every other value fixed rejects all 16,200 corruptions. For constants c and node values z between −10 and 10, (z−c)²+z² vanishes only at c=z=0 in 441 trials.

These experiments test the stated identities, domain restrictions and examples. The infinite prime-pattern estimate, comparison theorems and decision claim require the arguments and dependencies listed in the [review notes](REVIEW-NOTES.md).
