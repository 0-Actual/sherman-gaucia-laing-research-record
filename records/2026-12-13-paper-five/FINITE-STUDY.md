# Three ways to test the comparison

**QEL supplementary calculations · Paper Five**  
Read alongside the September 30 manuscript, printed pp. 176–177, 184–185 and 189–193.

## 1 · Two rectangles with the same product

Leviticus 19:35–36 calls for honest measures. Luke 16:10 asks about faithfulness in little things. Test a single missing exclusion in the mean term of Lemma 18.3. Leave the products of the scales untouched.

Take 2 × 6 and 3 × 4. With the principal character and zero twist, divide out the common nonzero mean and the profile integrals. The leading products are both 12. The extra exclusion of one prime of norm seven on the second rectangle changes the coefficient of each plain factor by 6/7. Thus the signed difference is

    12 − 12(6/7)² = 156/49.

The two scale products still agree. A proof using equality of those products alone would fail.

For a reproducible finite variation, take each subset of norms 7, 13, 19 and 31. Use the same mask on both products. For each a,b,c from 1 to 10 use a × b and c × (ab/c). The principal coefficient is the product of 1−1/p over the mask, equivalently the alternating sum of reciprocal squarefree divisors. All 16,000 leading products agree. In each of the 15,000 nonempty-mask tests, remove the smallest norm from the second mask only. All 15,000 equalities fail. These are formal main terms. They give no distribution of physical rows.

## 2 · The exact price of changing the plain capacity

Proverbs 18:17 invites a countercase. Acts 17:11 describes close comparison. Which restriction makes the smaller cost possible?

Use the selected plain side of Proposition 19.2. Put Δ>0, κ=3/4+2Δ, 0<δ≤κ≤5/6, x=q/δ in [0,1/2], D=3−17x/9, and 1≤t≤3/2. At the crossing,

    r* = [(2−8x/9)t−5x/9]/D.

Take m<1/2 with m≥t−r*−u, where u≥0 accounts for the witness shortfall. Substituting t=1 in the increasing expression for t−r* gives

    1−2m ≤ (1−x)/D + 2u.

The increase C in the count exponent in (19.6) is the cost of using (1−2m)/(6κ) in place of 2(1−2m)/9. Direct subtraction gives

    C/Δ = 24q(1−2m)/[(9/2)(9/2+12Δ)]
        = (8/9)(δ/κ)x(1−2m)
        ≤ (8/9)x(1−x)/D + 8u/9.

Multiply the comparison with 9/74 by the positive quantity 74D.

    9D − 74x(1−x) = (1−2x)(27−37x) ≥ 0.

Consequently C ≤ (4/37 + 8u/9)Δ. At x=1/2, δ=κ, t=1, u=0 the formal crossing gives r*=23/37 and m=14/37. It reaches 4Δ/37. Keeping only m≥1/3 and taking m=1/3 instead yields 4Δ/27, outside the selected branch. Thus the stronger estimate needs the branch constraint.

An exact grid used x=i/120, t=1+j/120 for 0≤i,j≤60, Δ=k/288 for k in {1,2,4,8,12} and δ in {1/40,1/3,κ}. All 55,815 formal crossings met the bounds. The algebra above handles intermediate values. The equality describes a relaxed comparison and does not assert existence of a physical row. We retain the manuscript’s Δ/4 allowance in §20.

## 3 · One calculation, two reference exponents

Deuteronomy 25:15 and Matthew 7:2 ask us to keep the measure consistent. Before testing the sign of the upper bound, identify which exponent has already been subtracted.

With h=13/16, α=5/6, P=(2−8x/9)(1−x) and D as above, use (20.8) and (20.4).

    J = (α−δ)D + δP
    t = 1 + δP/(2J)
    R* = 1−δ + (α−δ)(t−1)
    E* = −1/48 + 2δ/3 + xδ/6 − h(1−R*).

First check the compensation. At x=0 and δ=2/5, J=21/10, t=25/21 and R*=43/63. The constant before the last term is 59/240. Thus 59/240−(13/16)(20/63)=−61/5040. Omitting the compensation adds δ/12=1/30 and produces +107/5040.

Now take x=1/2, δ=79/204, Δ=1/24. The square in (20.9) vanishes. E* is −7/30672. Charge the full capacity allowance hΔ/4, obtaining +8083/981504 relative to C(7/8). The high comparison uses C(β*), which is larger by Δ. Subtract Δ once to get −32813/981504.

For a finite check use x=i/200 for 0≤i≤100 and δ=j/240 for 0≤j≤200. All 20,301 pairs satisfy the ideal certificate. For the 19,695 pairs with 1/50<δ<5/6, charge hΔ/4 at Δ=1/24. In 7,701 cases the resulting upper bound is nonnegative before subtracting Δ. This measures an allowance in an inequality. It counts neither attained exponents nor zeros of any L-function.

The [reading](Paper-Five-QEL-Reading-Edition.html) gives the continuous certificate and the [review notes](REVIEW-NOTES.md) describe the remaining dependencies.
