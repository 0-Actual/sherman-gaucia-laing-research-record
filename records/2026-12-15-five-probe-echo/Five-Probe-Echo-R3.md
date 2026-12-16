# What a Common Echo Can Hide

**Sherman Gaucia Laing**  
Word.Quantum.Earth / Quantum.Earth.Laing  
Independent research · Physics 01 · December 15, 2026

## What can five probes tell us that four cannot?

Imagine a device that records two successive changes of phase at each of five probes. You can inspect the complete two-interval histories of any four probes, with unlimited precision, and find exactly what independent Gaussian noise would produce. Even adding the fifth probe can leave the dependence hidden if all five measure along the same timing direction.

This study presents an explicit example. Apply a midpoint echo to probe 2 alone, and the model predicts a nonzero average product of the five readings. Move the echo to probe 1, and the prediction reverses sign. At reduced strength, a second model can reproduce both readings. A third setting separates those explanations.

**What was tested.** This is a theoretical result for a constructed classical phase distribution acting on ideal qubits. Numerical integration and simulated measurements check its predictions. No physical device was tested.

**The question behind the experiment.** Deuteronomy 19:15 and John 8:17 prompted a question about witnesses. What does agreement establish when every witness leaves out the same information? Here the test uses the same five probes and the same definition of success while changing which time intervals the probes add or subtract.

## The experiment in one table

Each probe starts in the positive X state. Record two phase increments per probe. Ordinary evolution adds the increments. A midpoint echo subtracts the second increment from the first in a corrected measurement frame. Each Y measurement returns +1 or −1. Multiply the five signs within a trial, then average those products across trials. Call the mean M.

| Probes receiving an echo | Independent | Model A at full strength | Model A at 70% | Model B |
|---|---:|---:|---:|---:|
| None | 0 | 0 | 0 | 0 |
| 1 | 0 | +0.00552427 | +0.00386699 | +0.00386699 |
| 2 | 0 | −0.00552427 | −0.00386699 | −0.00386699 |
| 2 and 3 | 0 | 0 | 0 | −0.00165728 |
| 1 and 3 | 0 | 0 | 0 | +0.00165728 |

**Try it before reading on.** Cover the last two rows. Can you distinguish Model A at 70% from Model B? Now uncover the fourth row. Changing probe 3 while keeping the echo on probe 2 separates these two models. Other explanations may still fit. This is why a reversal alone cannot identify the source of the noise.

## The model and the full prediction

The reference law consists of five independent pairs of standard Gaussian coordinates. Write xᵢ for the pair at site i and uᵢ for the vector √e · xᵢ exp(−‖xᵢ‖²/2). Define the ordinary axis s = (1, 1)/√2 and the echo axis g = (1, −1)/√2. Relative to the reference density, the model has the following density ratio.

> 1 + det(u₁, u₂) [(a s + b g) · u₃] (s · u₄) (s · u₅), with a² + b² ≤ 1.

The determinant uses the first pair of vectors in the indicated order. The reference has (a, b) = (0, 0). Model A uses (1, 0) or (0.7, 0). Model B uses (0.7, 0.3). For a filter fᵢ the conditional Y mean is sin(fᵢ · xᵢ). The five ideal readouts are independent conditional on the phase histories.

**What remains invisible.** Every subset of four or fewer full histories has exactly its reference joint distribution. In addition, the entire joint distribution of the five projected phases matches the independent reference whenever all filters are multiples of one common direction. Each such test uses fresh draws. Multiple noncollinear projections on the very same hidden history fall outside this claim.

**What becomes visible.** Put d = 1/(128√2). Ordinary probes use (1, 1). Echo probes use (1, −1). With just the first probe receiving an echo, M = +ad. With just the second, M = −ad. With the second and third receiving echoes, M = −bd. These dimensionless predictions are for the specified measurement frame before losses.

## A prediction that can be checked without refitting

Keep the echo on probe 2. Give probe 3 the filter √2 (s cos θ + g sin θ). All other probes use the ordinary setting. This is a change in the weights on two intervals. A physical implementation must be able to realize those weights.

> M(θ) = −d (a cos θ + b sin θ)  
> M(0°)² + M(90°)² ≤ d²  
> M(45°) = [M(0°) + M(90°)] / √2

The possible pairs of true model means fill the entire disk of radius d. After measuring the endpoints, predict the 45° setting without adjusting either coefficient. At 45° the filter on probe 3 is (√2, 0). It samples only the first interval. For Model A at 70% the prediction is −0.002734375. For Model B it is −0.00390625. A finite sample can land outside the disk by chance. Compare a measured discrepancy against sampling and calibration uncertainty.

**A useful trap.** Full-strength Model A and Model B happen to agree at 45°. That angle checks a relation across settings. The 90° setting distinguishes them. The angular result extends the initial study and was checked separately.

## What the calculations returned

The primary simulation accepted 1,048,576 phase histories from 2,098,188 proposals for full-strength Model A. Conditional means use the expected five-sign product at each simulated history. Binary means use five simulated signs per setting. The half difference is the echo-1 result minus the echo-2 result, divided by two.

| Statistic | Predicted | Simulation | Standard error |
|---|---:|---:|---:|
| Echo 1, conditional | +0.005524 | +0.005691 | 0.000165 |
| Echo 2, conditional | −0.005524 | −0.005329 | 0.000165 |
| Echo 1, binary | +0.005524 | +0.005205 | 0.000977 |
| Echo 2, binary | −0.005524 | −0.004045 | 0.000977 |
| Half difference, conditional | +0.005524 | +0.005510 | 0.000117 |
| Half difference, binary | +0.005524 | +0.004625 | 0.000691 |
| No echoes, conditional | 0 | −0.000037 | 0.000165 |
| Echoes 2 and 3, conditional | 0 | −0.000275 | 0.000165 |

The paired simulation reuses each underlying phase history across settings. A laboratory experiment with separate shots needs its own error analysis. The simulated binary half difference fell 1.30 standard errors below prediction. The two-echo control fell 1.66 standard errors below zero.

The initial 96 numerical comparisons included 80 integrations of 40 model and filter combinations at two resolutions, plus 16 checks with correlated time intervals. The largest recorded absolute discrepancy from the formula was about 1.52 × 10⁻¹⁶. A later set of 70 comparisons covered seven coefficient pairs at ten angles. The largest recorded absolute discrepancy was about 1.93 × 10⁻¹⁶. These are observed differences for the settings tested. Numerical agreement concerns the specified model. It cannot establish that a physical source follows this distribution.

## When the two intervals are correlated

Apply the same symmetric square root of the unit-diagonal covariance matrix with off-diagonal entry ρ to each latent pair. Keep the coupling defined on the original latent vectors. If both filter amplitudes are multiplied by a common positive gain t, the original single-echo signal is multiplied by the following factor.

> t⁵ (1+ρ)² √(1−ρ) exp([5−(5+3ρ)t²]/2)

For −1 < ρ < 1 the largest magnitude occurs at t = √[5/(5+3ρ)]. The contrast vanishes at either singular endpoint. A covariance alone does not specify the latent coupling.

| Correlation ρ | Echo 2 at unit gain | Optimal gain | Echo 2 at optimal gain |
|---|---:|---:|---:|
| −0.5 | −0.003581 | 1.195229 | −0.004126 |
| 0 | −0.005524 | 1.000000 | −0.005524 |
| 0.5 | −0.004152 | 0.877058 | −0.004561 |
| 0.9 | −0.001635 | 0.805823 | −0.002143 |

## How a laboratory could challenge the result

1. Calibrate the Y sign with known phases. A single midpoint X pulse also flips the lab-frame Y sign. Use a compensating final X or decode that site as −Y.
2. Randomize the settings and exchange physical control channels separately from the logical probe labels. Check ordinary evolution and both echo placements.
3. Test both two-echo controls. Check filter length, readout losses and crosstalk. Define acceptable calibration errors and sample sizes before examining the contrast.
4. Use the 0° and 90° results to predict 45°. A repeatable discrepancy exceeding prespecified uncertainty would challenge this model under the calibrated assumptions. Agreement alone cannot exclude every alternative.

The immediate applications are proposed tests for quantum noise characterization, control design and teaching how measurement choices affect what can be inferred. They have not been validated as commercial or device capabilities.

## Related work and contribution

Earlier studies establish that Gaussian projections or lower-dimensional marginals need not determine a joint distribution [1–3]. Pulse-sequence choices have also been used to expose different noise correlations and higher-order statistics [4–5]. Those ideas have a published history.

The contribution presented here is the specific two-interval, five-probe model, its two simultaneous invisibility conditions, the opposing echo signals, a rival control and a quantitative prediction for an additional setting. This construction was developed within Quantum.Earth.Laing. A targeted literature review did not identify an exact match. Worldwide priority remains unestablished.

1. Cuesta-Albertos, Fraiman and Ransford (2007). [A Sharp Form of the Cramér–Wold Theorem](https://doi.org/10.1007/s10959-007-0060-7).
2. Manjunath and Parthasarathy (2011). [A note on Gaussian distributions in Rⁿ](https://arxiv.org/abs/1108.1647).
3. Dutta and Genton (2014). [A non-Gaussian multivariate distribution with all lower-dimensional Gaussians and related families](https://doi.org/10.1016/j.jmva.2014.07.007).
4. Szańkowski, Trippenbach and Cywiński (2016). [Spectroscopy of cross correlations of environmental noises with two qubits](https://doi.org/10.1103/PhysRevA.94.012109).
5. D’Arrigo, Piccitto, Falci and Paladino (2024). [Open-loop quantum control of small-size networks for high-order cumulants and cross-correlations sensing](https://doi.org/10.1038/s41598-024-67503-x).

## Research record and credit

**Suggested citation**  
Sherman Gaucia Laing (2026). *What a Common Echo Can Hide*. Quantum.Earth.Laing, Physics 01. Research note, December 15.

**Contributions**  
Sherman Gaucia Laing set the research objective and directed the Quantum.Earth.Laing study. Alpha and Bravo are AI assistants. Alpha proposed the specific model and performed the calculations. Bravo independently checked the reasoning and proposed the rival control. The results are shared for teaching and examination. The derivation and implementation remain private.

**Data**  
[Aggregate results for all checks and simulation summaries](Five-Probe-Results.json) · [Interactive teaching edition](Five-Probe-Echo-R3.html)

**Edition terms**  
For the research note, teaching edition and accompanying results, see the [Quantum.Earth.Laing Noncommercial Research and Evaluation License v1.0](https://github.com/0-Actual/sherman-gaucia-laing-research-record/blob/main/LICENSE.md) and the [project attribution record](https://github.com/0-Actual/sherman-gaucia-laing-research-record/blob/main/ATTRIBUTION.md). This notice grants no additional permissions.

## Attribution

Anonymity has no place in the attribution of this work. If we mean to collaborate for the benefit of humanity, we should keep an accurate record of where the work began, who designed its architecture, and what each contributor did. Let the Word of God guide how we do the work and how we credit it.
