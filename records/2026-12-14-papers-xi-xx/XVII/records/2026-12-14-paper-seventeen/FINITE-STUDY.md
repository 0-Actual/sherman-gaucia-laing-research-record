# Paper XVII · Ten finite checks

Use the controls below alongside the reader. The examples isolate individual steps in the argument. Small groups are algebraic models. No realization as a particular Galois group is assumed. All ten sets reproduced their recorded data on a second run.

## 1 · The bracket and a coordinate swap

For q=2,3,5,7 use the group law in Chapter 1 with h(u,v)=u₁v₂+u₃v₄ on four coordinates. Compare the actual group commutator with h(u,v)−h(v,u) for all centrally shifted ordered basis pairs. All 1,392 agreed. Then enumerate all ordered linearly independent pairs and evaluate that alternating form. Swap components 2 and 3 in both vectors. Count previously commuting pairs whose new commutator is nonzero.

| q | Independent | Commuting before swap | Lost commutation |
|---|---:|---:|---:|
| 2 | 210 | 90 | 48 |
| 3 | 6,240 | 1,920 | 1,152 |
| 5 | 386,880 | 74,880 | 57,600 |
| 7 | 5,745,600 | 806,400 | 677,376 |

The independent count is (q⁴−1)(q⁴−q). For each nonzero first vector, its orthogonal complement has dimension three. Removing multiples of that vector gives (q⁴−1)(q³−q) commuting pairs. The swap lost commutation in 736,176 cases. On the separate two-coordinate determinant bracket over ℤ₅, diag(2,3) and diag(2,8) act on the center by 6 and 16. These coincide modulo five and differ modulo 25.

## 2 · Completion, extensions and curve orders

At ℓ=2,3,5,7 and e from 1 through 4 use coordinates j=0,…,15 with coefficients ℓʲ modulo ℓᵉ. Exactly j<e survive. Multiplication by ℓ has ℓ kernel elements at each level. All kernel elements one level higher reduce to zero at the chosen level.

Over ℤ/q with q=2,3,4,5,8 take two-coordinate vectors and set h(x,y)=x₁y₂, b(x)=x₁x₂. Replace h by h′=h+b(x+y)−b(x)−b(y). Check equality of skew forms and the identity h+b(x+y)=b(x)+b(y)+h′ on all 5,074 vector pairs. These two concrete laws are intertwined by adding b to the central coordinate. Separately, no lift of 1 from ℤ/q to ℤ/q² has order q. A split extension over a torsion base cannot be taken for granted.

For y²=x³−x verify that the three roots 0,1,−1 are simple at characteristics 5,7,11,13. This checks the branch input to the cubic example. The divisor and nonprincipality arguments are in Chapter 2.

## 3 · A diagonal cup at even precision

For ℓ=2,3,5,7 and e=1,2,3 set q=ℓᵉ. Take B(t)=binom(t,2) over the integers before reducing modulo q. For odd q use arguments modulo q. For even q use arguments modulo 2q. Verify the period and the identity B(x+y)−B(x)−B(y)=xy on all argument pairs. The 137,529 checks pass. On the smaller cyclic group at even q the sum around the generator leaves residue q/2. For f=ord₀, g=q ord₁ on the rational curve, the determinant at t,1−t first becomes visible modulo ℓ^(e+1).

## 4 · Intersecting proposed inertia planes

On a rational field in u,t over algebraically closed constants of characteristic zero, use the u-order followed by the four orders at t=0,1,2,3 of the leading coefficient. For each a<b among these four points, (t−a)/(b−a) and its complement give the two coordinate columns for that pair. Test all six two-row determinants on the four residual coordinates.

Enumerate each plane once by its reduced row echelon basis over 𝔽_q. Passing every test forces the residual projection to have rank at most one. The kernel of projection is the u-order line, so a passing plane must contain it. This also excludes a passing subspace of dimension three in this model.

| q | Planes | Passing | Pairs of passing planes | Extra planes if last test omitted |
|---|---:|---:|---:|---:|
| 2 | 155 | 15 | 105 | 4 |
| 3 | 1,210 | 40 | 780 | 9 |
| 5 | 20,306 | 156 | 12,090 | 25 |

Each of the 12,975 distinct pairs met in the u-order line. The last column removes the test for the pair 2,3. It shows the cost of examining only five determinants.

## 5 · A union and its span

Use q=ℓᵉ as in check 3. In (ℤ/q)³ take the three axes and the negative sum of their generators. Multiply the four generators by the first four positive units below q in cyclic order, repeating as necessary. The union has 4q−3 elements and its span q³. After quotienting by the third axis the counts are 3q−2 and q². Solving for the first three coefficients in terms of the fourth gives q kernel vectors. Undo the unit scales to recover the diagonal kernel. Dropping the fourth direction leaves only zero in the kernel. Repeating its generator as a fifth entry gives q² kernel vectors, because the final coefficient can be split freely. This duplicates an indexed generator, without creating a new subgroup. Multiplication by ℓ alone leaves only q/ℓ values. These are finite controls on the operations in (5).

## 6 · A line meeting a conic

Use the plane example in Chapter 4. The order rows for x, y−x² and x²(y−x²)³, written across those three functions, are (1,0,2), (0,1,3), (−1,−2,−8). Their divisors have degrees 1,2,1 respectively. For each q=2,3,4,8,9 enumerate all exponent triples modulo q. Test whether the dot product with each order row vanishes. These divisor tests suffice on the plane and its lines by factorization and algebraically closed constants. The original kernel has q elements.

For the 49 lines y=at+b with a,b in 𝔽₇ use the points over its algebraic closure. Count a double root when a²+4b=0 and combine orders at zero when b=0. Compare the kernel and each support count at both ℓ and q. All 36 transverse disjoint choices agreed at each q. Of the 13 exceptional lines, the numbers retaining both tests were 6,6,0,0,0 in that order of q. On the additional vertical line x=1 the kernel grows to q².

The dimension difference (2a+N−2)−(a+N−1) equals a−1 for all 60 pairs with 1≤a≤8 and a≤N≤11. For hypersurfaces of dimension d=2,…,7 and degree h=1,…,10 use the polynomial binom(n+d+1,d+1)−binom(n+d+1−h,d+1). At n=20,…,24 the (d−1)st backward difference gave hn+1−(h−1)(h−2)/2 in all 300 cases.

## 7 · Five anchors

Take ordered distinct ℓ,p among 2,3,5,7,11. For zⁿ on a rational curve in characteristic p use 1≤n≤64 with p not dividing n. Write J=1 when ℓ does not divide n and 0 otherwise. For 0 and four distinct nonzero finite anchors the counts are 2J and four copies of n+J. This includes the pole. With genus zero compute B by (7). All 964 choices satisfy n≤B. For each multiply the orders by pʳ for r=0,…,3, use levels e=1,…,5, and check both zero and nonzero finite target values. All 38,560 support counts satisfy the same bound 2B and preserve visibility.

For zᵖ−z the derivative calculation in Chapter 5 gives different exponent 2p−2 at infinity. All 20 ordered prime comparisons satisfy the inequality with each anchor count p+1. Separately, (t−aⱼ)^(ℓʲ) at distinct aⱼ first appears at level j+1 for j=1,…,14 and ℓ=2,3,5,7. These 56 checks illustrate delayed visibility in a separate family. They do not assert that these functions form a single pencil.

## 8 · Different exceptions for different tests

On a product of two projective lines with variables t,z, test the vertical divisors t=a. Use p=5,7,11,13, q=2,3,4,8,9, all ordered distinct b,d,h and all a in 𝔽_p. Set

    g=(t−b)(z+1)^q ((t−d)/(t−h))^q.

The ordinary order is 1 at b, q at d, −q at h, and zero elsewhere among these divisors. On the remaining divisors the coefficient of (z+1)ᑫ is a nonzero constant, hence a qth power over the algebraic closure. Of 174,840 tests, 44,640 were exceptional and 130,200 retained. The factors with d,h change only the representative of the class. Varying b can exclude any proposed fixed parameter.

For a separate incidence family y=ax+a², count solutions a over each finite field for all x,y. The numbers of fibers with 0,1,2 roots are p(p−1)/2, p, p(p−1)/2 by the discriminant. This illustrates the possible degree-two incidence map.

## 9 · Descent and restriction

For distinct ordered ℓ,p among 2,3,5,7, take q=ℓ or ℓ². In characteristic p write a=sᑫ and let ζ be a primitive qth root of unity. Under s↦ζʰs the multiplier of sⁱ(t+sᑫ)ʲ is ζ^(hi). Compare exponents modulo q for 0≤i,j,h<q. All 403,710 checks gave the same multiplier as sⁱ. Dividing by sⁱ puts the remaining factor in the original field. The calculation tracks exponents, while the general argument uses Hilbert’s Theorem 90.

Multiplication by pq on ℤ/ℓᵐ has image size ℓ^max(0,m−e) for q=ℓᵉ and m=1,…,4. That finite-level loss does not contradict injectivity on ℤℓ.

## 10 · The actual quotient square

Over ℤ/ℓᵉ with ℓ=2,3,5,7 and e=2,3, project (x,y) onto x. Compare every pair of units acting on the source and target. Test the full square on the first basis vector and the local square on (ℓ,1). Of 98,980 pairs, 486 agree on the entire map and 3,036 on the specified local line, including those 486. Agreement on one subgroup is insufficient.

See [review notes](REVIEW-NOTES.md) for the geometric inputs and the limits of these tests.
