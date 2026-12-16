# What Two Paths Can Hide
**Sherman G. Laing | Quantum.Earth.Laing**  
Theoretical physics note · December 16, 2026

## Start with the Word

Deuteronomy 19:15 and John 8:17 ask us to consider what witnesses establish together. In this study the witnesses are measured probabilities. Even if every reading agrees, what if the way we asked the question made two explanations look the same?

Picture a square with two routes from one corner to the opposite corner. Usually the routes can reinforce each other. Flip the sign on one link and the two routes cancel to leading order. In the model below, that cancellation lets one particular noise rate show up in the fifth-order coefficient. Start from the other diagonal and a different rate shows up.

## The result and its assumptions

Label the square 0–1–2–3–0, with parts A={0,2} and B={1,3}. Use a single excitation, equal real unit hopping, zero onsite energies, and a static Markovian pure-dephasing model. In the site basis, off-diagonal entries decay at rates γᵢⱼ and the dephasing term leaves diagonal populations unchanged. All four edge coherence rates are 1 in these units. Write z=γ₀₂ and h=γ₁₃. Prepare one labeled site and measure the probability of finding the excitation at another labeled site after time t.

**The hidden swap.** With all four hopping signs positive, switching z and h leaves the entire labeled 4×4 population-transfer matrix unchanged for every time t≥0. This result is about site preparations and population readouts. It does not apply to arbitrary coherent preparations or measurements.

**The revealing control.** Set the static loop phase to π by changing the sign of one hopping, while leaving the other model parameters fixed. For transfer across A the probability is h·t⁵/15 + O(t⁶); across B it is z·t⁵/15 + O(t⁶). For real signed hopping with equal, opposite two-hop products ±P, multiply these leading coefficients by |P|². For example, when (z,h)=(½, 3/2) and the hops have unit magnitude, the coefficients are 1/10 across A and 1/30 across B. The swapped model reverses the coefficients. These numbers are predictions, not measurements.

## Why the two statements hold

Use the generator Lρ=−i[H,ρ]−Γ⊙ρ, with Γ diagonal entries zero and ⊙ entrywise multiplication. The rates in this example can be realized by diagonal Hermitian noise operators: choose real vectors ℓᵢ with γᵢⱼ=‖ℓᵢ−ℓⱼ‖²/2. The opposite pairs lie at ±√(z/2)e₁ and ±√(h/2)e₂ about their respective centers. Let the two centers differ by √(2−(z+h)/2)e₃. All four cross-part squared distances are 2. This construction covers nonnegative z,h with z+h≤4, including the worked example.

At zero flux, each within-part swap commutes with the generator. For real bipartite hopping with zero site energies, evolution from a site-diagonal state also preserves ρ=Jρ*J, where J is +1 on A and −1 on B and * here means entrywise conjugation. Same-part coherences are therefore real. A population difference within one part is odd under its swap and even under the other. Its sector cannot contain a real same-part coherence, so it evolves without either opposite-pair decay rate. The two remaining population modes are the uniform populations on each part. In the normalized part basis their transfer block is a 2×2 doubly stochastic matrix: trace preservation fixes the column sums and unitality fixes the row sums. Any such matrix is invariant under simultaneous exchange of its rows and columns. Exchanging the parts exchanges z and h; the population differences are unchanged and the uniform block is invariant. This proves equality at all times.

At π, let the two arm amplitudes to the opposite site be A₁=P and A₂=−P. The fourth derivative is 6|A₁+A₂|², hence zero. At order five the coherent contribution vanishes because the signed Hamiltonian is real. Each bra and ket needs two hops, leaving at most one dephasing insertion. Summing the positions of that insertion, the terms at the initial or final end of either arm contain the canceled sum A₁+A₂ or its conjugate. The four interleavings that visit a coherence between the two middle sites contribute −4∑ⱼₖ AⱼĀₖγⱼₖ. With opposite amplitudes this is 8|P|² times the rate between the two middle sites. Dividing by 5! gives |P|²/15 times that rate. Thus measuring across one diagonal reads the other one’s rate.

## What a laboratory would need to check

Unequal hopping or site energies can break the zero-flux symmetry. An imperfect cancellation with residual arm sum B leaves a leading |B|²t⁴/4 contribution, which can overwhelm the fifth-order signal. A measurement must control preparation and readout error, check that changing loop phase does not also change the noise, and bound the error in extracting a derivative from finite-time counts. No such laboratory validation is claimed.

## Sources, contribution and credit

Four-site zero/π-flux caging has already been demonstrated: [Martinez, Chiu, Smitham and Houck (2023), *Flat-band localization and interaction-induced delocalization of photons*](https://doi.org/10.1126/sciadv.adj7195). Related work includes [Perrin, Fuchs and Mosseri on loss of caging under dynamical disorder](https://doi.org/10.1103/PhysRevB.105.235404) and [Zhang and Sarovar on open-system identification from time traces](https://doi.org/10.1103/PhysRevA.91.052121). The contribution stated here is the exact zero-flux rate-swap ambiguity for this population-only observation and its pair-selective fifth-order resolution under the stated model. This note makes no worldwide priority claim.

Research direction and teaching design: Sherman G. Laing / Quantum.Earth.Laing. AI assistants Alpha and Bravo assisted with derivation, computation, and independent checks. Proof-only repository edition under its [research license](../../LICENSE.md); see [attribution](../../ATTRIBUTION.md).
