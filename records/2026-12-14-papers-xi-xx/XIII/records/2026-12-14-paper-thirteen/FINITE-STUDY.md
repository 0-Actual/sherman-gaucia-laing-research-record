# Paper XIII · Calculations to repeat

Proverbs 11:1 and Matthew 7:2 put the measure under scrutiny. At each step ask which object is being counted and what would expose a change in its weight. The chapter numbers match the reading edition. The examples below use small inputs to test the stated operations. A failure outside the original hypotheses identifies a boundary.

## 1 · Compare the means

Multiply −1 once per prime factor, with repetition. For (2n+1, 3n+2), n=1 through 12, signs disagree at 7, 8, 10 and 11. Thus the sum is 4. Divide by 12 to get 1/3 or by 12.5 to get 8/25 if the real cutoff is 12.5. The weighted sum is H₁₂−2(1/7+1/8+1/10+1/11)=60587/27720. Its logarithmic normalization uses log 12.

## 2 · Give each divisor its share

Take Q={3,5,7,13}. For every residue x modulo 1365 sum 4^ω(q) over divisors q of both x and 1365. Every prime hitting x contributes 1+4, so the answer is 5 raised to the number of hits. Summing over all residues gives 1365 times ∏(1+4/p)=1365·561/65. Including a fixed p in the weighted reciprocal divisor sum has probability 4/(p+4).

## 3 · Repair a signed density

Label three bits by integers x from 0 to 7. Give each even-parity corner density 2 and each odd one 0 relative to uniform. Transfer 1/128 of density from 3 to 0. The degree-one Walsh projection H, omitting the constant, is (1,0,0,−1,1,0,0,−1)/256. Subtracting it leaves negative density at 4. Add 1/256 everywhere and divide by 1+1/256. The sum returns to 8 and all three bit biases vanish. In the 577 small corrections tested, plain subtraction went negative 422 times.

## 4 · Test two draws at the same site

At prime 2 let availability have probability 5/6 and, when available, select independently twice with chance 4/5 each. Each marginal is 2/3. The probability of selecting only the first is (5/6)(4/5)(1/5)=2/15. Redrawing availability independently makes it 2/9. For a separate endpoint test, 231 and 264 have a common step of 33 and share factors 3 and 11. Among {3,7}, only 231 has both factors. Their weights 25 and 5 differ.

## 5 · Retain visits and direction

A closed walk through weights 4,9,16,9 and back to 4 gives denominator 6·12·12·6=5184 from the edge square roots. The same result is 4·9·16·9. Losing the second visit to weight 9 breaks equality. For directed steps 11,31,123 the last two sum to 154, divisible by 11. Reverse the walk. The new last two sum to −42, which is not divisible by 41, a factor of 123.

## 6 · Compare a bound with an exact count

Choose c,d,x,y independently from {3,5,7}. Require c to divide 3x+3y+d and d to divide 2x+4y+c. Loop over all 81 tuples. Only five pass. An upper bound of 5/3, even after clipping to 1, gives no saving. A successful divisibility test by itself says little about its frequency.

## 7 · Keep the environment fixed

At two children put incoming weights 2 and 1, with outgoing totals 1 and 3. The sum is 5. Swap the outgoing totals and it becomes 7. Their unweighted mean stays 2. Multiplying that mean by 3 misses both results. A uniform outgoing bound of 3 gives the valid upper bound 9 in both orders.

## 8 · Count windows at both ends

For block length 10, step 3 and origins from 0 to 24 inclusive, count the integers common to [n−7,n−1] and [0,24]. At n=2,10,25,27,32 the counts are 2,7,7,5,0. At n=10 a contribution of 4 gives 28/250=14/125 against the real-cutoff value 4/25.5=8/51. The difference is 286/6375. The denominator correction reduces the signed gap.

## 9 · Scale both forms

For 2n+1 and 3n+2, multiply the first by 3 and the second by 2. The arguments become 6n+3 and 6n+4. Both multipliers have Liouville value −1 so the product is preserved. At n=1,2,3 the first arguments are 9,15,21. Summing over all positive m≤21 congruent to 3 modulo 6 adds m=3. Subtract that initial term. In the general case the product of the two multiplier signs must also be retained.

## 10 · Use both endpoints

Use core primes 3,11 and center prime 5. Put d=15, h=1, A=2, θ=1/4 and require at least one core hit outside d at each endpoint. For 18 and 33 only 11 is available to count. The two counts are 0 and 1. The edge therefore vanishes. Testing only 33 would give 2(−1/20)=−1/10. The plain mean of the center factor is 1/5−1/20=3/20.

## 11 · Protect the phase

Two contributions with equal weight r and phases 1 and i align after multiplication by the conjugate phases. Their sum becomes r(1+(−i)i)=2r. Multiplication by the original phases gives zero. Also check coprimality at both ends. The numbers 35 and 3 are coprime, while 35 and 5 share a factor. For f(n)=i^ω(n) counting distinct primes, f(175)=−1 but f(35)f(5)=−i.

## 12 · Square the right correlation

Place coefficients 1,i,2 at 0,2,4. Sum a(w+k) times the conjugate of a(w) over valid w. At shifts 0,2,4 the results are 6,−i,2. At negative shifts take the conjugates. Orthogonality gives fourth moment 36+2(1+4)=46. Without the bar the corresponding numbers are 4,3i,2 and the squared moduli sum to 42. The target product and the auxiliary fourth moment have different conventions.

## 13 · Change the origin

Take 103 and 33 dividing x with 35 dividing x+33. These requirements are compatible by coprimality. Along steps 33,35,35 the total is 103. At y=x+103 the prime 103 still divides y. The reversed piece of two steps −35,−35 has suffix sums −35 and −70. Neither is divisible by 103. A prime present at a vertex need not witness the same relation on the shortened piece.

## 14 · Move the root

Use the line of vertices 0 through 8 and the two disjoint closed intervals [1,3] and [6,7]. From root 0 their nearest vertices are 1 and 6. From root 8 they are 3 and 7, encountered in the opposite order. An added interval [3,6] meets each one at a boundary. It cannot share their color. Separately, offsets 2,9,16 have the same residue modulo 7 for every common translation.

## 15 · Count private coordinates

Fix all bits to zero on the indicated sets in the family abc, def, ad, bd, cd. The intersection on all six coordinates needs only abc and def. But def, ad, bd, cd have private coordinates e, a, b and c respectively. All five together cannot have private coordinates because abc has none. Thus the maximum count with private witnesses is four even though the minimum to generate the intersection is two.

## 16 · Count each assignment once

Let the root have two leaf children and A=1, β=1/2. Each single edge and the two-edge tree weigh 1/4 because the root has two children in the full tree. Their sum is 3/4=1−β². Counting children only inside the chosen subtree would give 1/2+1/2+1/4=5/4.

For two slots of one type drawing distinct primes 5 and 7, the unordered harmonic weight is 1/35. The named choices give 2/35 before division by 2!. Allowing repetition in a subsequent upper bound gives (1/5+1/7)²/2=72/1225. The increase 37/1225 is precisely half the sum of the two squared reciprocal weights.

## 17 · Detect a lost bar

Give a two by two matrix its only nonzero entry i in row 1, column 2. Its square is zero while its conjugate transpose times itself has trace 1. Put F(1)=i, G(2)=1 and weights one. With the inner product conjugate-linear in the first argument, use −i in the first vector to get i·i=−1. Using i gives +1. For a separate boundary test the sites 32 and 47 are precisely those among 1 through 120 in the last two positions of blocks of eight and congruent to two modulo 15.

## 18 · Test a nonunit and remove a prefix

For m congruent to 20 modulo 50 strip the factor 10. The quotient must equal 2 modulo 5. For a character with χ(2)=i the coefficient is −i/4. At 5 the local sequence by exponent starts 0,1,0,0 and stays zero. At m=20,40,50,70 the indicator gives 1,0,0,1. Dropping the conjugate in the full sum selects class 3 instead of 2. At m=50 every character is zero on the quotient.

For μ(6n+1)λ(4n+5) with n=1 through 4 the determinant is 26. Set m=24n+4. Then m/4 and (m+26)/6 recover the original arguments. The complete progression through 100 contains 4,28,52,76,100 with products −1,−1,+1,+1,0. Its sum is zero. Removing the initial −1 restores the required sum 1 and average 1/4. Reversing both forms with their functions changes the sign of the determinant and leaves the ordered progression unchanged.

## How far these checks reach

The finite calculations also compared 2,187 matrix compressions, 41,415 window multiplicities, 24,978 path families, 10,800 residue-class cases and 3,648 general affine cases. These are finite test counts within their respective constructions. They provide no probability of correctness for an asymptotic theorem.
