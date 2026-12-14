# Paper XIX · Five finite studies

The following examples check individual steps and failure cases. All five sets reproduced their recorded data on a second run. The matrix and power-series examples do not realize a specified Hecke algebra.

## 1 · One component with two tangent dimensions

For the cusp v²=u³ use u=t² and v=t³. The remaining two coordinates w,z are free. For n from 1 to 20 list all monomials uⁱvʲwᵏzˡ of degree below n with j either zero or one. Their exponent triples (2i+3j,k,l) are distinct. Their counts equal binomial(n+2,3)+binomial(n+1,3), from 1 at n=1 to 2,870 at n=20.

For the polynomial equation, test integer parameters a from −8 through 8 with u=a², v=a³. The linear relation over ℚ₂ is −3a⁴ du+2a³ dv=0. All 16 nonzero choices give tangent dimension three and zero gives four. For continuous substitutions in the formal ℤ₂ power-series ring take even a. The reader uses a=0 and a=2.

## 2 · A determinant in characteristic two

Use the four elements 0, 1, t, 1+t of 𝔽₂[t]/(t²). There are 256 two-by-two matrices, of which 96 are invertible. For all 65,536 ordered pairs M,N, direct multiplication verified det(MN)=det(M)det(N), cyclicity of trace and

    det(M+N) − det(M) − det(N) = tr(M)tr(N) − tr(MN).

Take I and the upper and lower elementary unipotents with off-diagonal entry one. The 64 possible coefficient triples, each ordered six ways, gave 384 matching determinant expansions. For every pair of triples, the law on the nine product terms agreed with the product of the two law values in 4,096 tests. Even these checks on a ring with nilpotents are narrower than the polynomial identity after arbitrary scalar extension.

For a different check modulo four, the identity and the matrix with rows (0,−3),(1,2) give the trace pair (2,2) for a matrix and its square. Their determinants are 1 and 3. Halving the trace relation cannot distinguish them at this precision.

## 3 · Eisenstein interpolation

For moduli 2ᵉ with e from 3 through 11 enumerate each odd unit as a sign times 5ᵇ with 0≤b<2^(e−2). For each weight i from 3 through 24 compare the direct (i−1)st power with the signed binomial evaluation at X=5^(i−1)−1. Terms of degree at least the ceiling of e/2 vanish since X is divisible by 4. All 44,968 comparisons agreed.

For b=1,3,…,31 expand the inverse binomial series at (1+X)ᵇ−1 to degree 18 using exact rational coefficients. In every case their denominators were odd and the composition gave 1+X through that degree. For b=2 the first inverse coefficient already has denominator two.

For each odd N from 1 through 41 the search for a prime ℓ congruent to 1 modulo N and 5 modulo 8 succeeded. These 21 cases test the congruences. For N=3, ℓ=13 has exponent 3 modulo 4. The prime 7 has negative sign and exponent 2 modulo 4. For the seven even weights 4 through 16 the polynomial with roots 5^(i−1)−1 vanished at all seven points but had a nonzero constant term. The infinite-family argument uses Strassmann’s theorem.

## 4 · Recovering matrix coordinates

For I, the upper and lower transvections U,L and their product UL, the Gram matrix with entries tr(BᵢBⱼ) has determinant −1. The dependent list I,U,U²,U³ gives zero. Applying the reconstruction in Chapter 4 to all matrices with entries from −2 to 2 recovered the 625 matrices exactly.

For each M and all 81 matrices H with entries from −1 to 1, the trace of HM−MH vanished. Let δ=det(M+H)−det(M)−det(H). All 50,625 pairs also satisfied

    2δ = 2 tr(M) tr(H) − tr(MH+HM).

This is an identity in integers. The inference from vanishing trace derivatives to vanishing determinant derivatives in the paper takes place over a characteristic-zero field.

## 5 · The local count and the dimension formula

Use weights k=1 through 65, initial shift a=−15 through 15 and Tate shift +1 or −1. Compare the weight set {a,a+k−1} to its translate. At weight two the 62 comparisons all had an overlap. At weights three through 65 none of 3,906 comparisons did. At weight one the weights repeat, so disjointness under shift alone would not yield the regular two-weight hypothesis.

For k≥3 the four adjoint differences have just one negative entry. Keeping h⁰ formal from one through four gives 7,812 arithmetic checks of (h⁰+4)−(h⁰+1)=3. The possible h⁰ values here test cancellation, without claiming all occur. In 54 coordinate-height counts with s=1 through 9 variables and h=0 through s of them set to zero, h+(s+1−h)=s+1 includes the coefficient dimension. The general argument uses catenarity, global Selmer vanishing, the local comparison theorems and Emerton’s lower bound.
