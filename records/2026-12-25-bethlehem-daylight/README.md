# The birth of Jesus Christ and the light on the road to Bethlehem

**Sherman Gaucia Laing · Laing Labs · Quantum.Earth.Laing**  
25 December 2026 · Research data, version 1

> “for we have seen his star in the east, and are come to worship him.”  
> Matthew 2:2, KJV

[Watch the 37-second simulation](./Bethlehem-Daylight.mp4) · [Minute-by-minute daylight results](./daylight.csv) · [All visibility scenarios](./scenarios.csv) · [Checks for other dates](./dates.csv)

## Could the wise men have seen a light with the Sun up?

Shine a flashlight on a wall. When the spot spreads out, each part looks fainter. We asked what would happen if the same amount of comet light covered different amounts of sky.

In one clear-sky calculation at 10 a.m., a glow the width of one full Moon could have stood out. A glow twice that wide would have blended into the daylight. The circles in the movie compare sizes. The moving dot marks a calculated position even when the light would be too faint to see.

Matthew describes the Magi coming to worship Jesus Christ. He gives no clock time for the journey. **June 8, 5 BC is a proposed encounter date in a modern astronomical model. It does not date the birth of Jesus.** The Chinese record of a broom star gives no measured brightness over Bethlehem. These data test a possibility and cannot identify the star.

## An observation a reader can check

In [daylight.csv](./daylight.csv), find the 10:00 row. Compare the modeled total magnitude after extinction, −8.09, to the minimum brightness required for each apparent diameter. More negative magnitudes indicate brighter light.

| Diameter of uniform glow | Threshold at 10:00 | Margin in magnitudes | Last passing minute, clear sky |
|---|---:|---:|---|
| 0.5° | −7.56 | +0.53 | 10:33 |
| 1° | −8.99 | −0.90 | 09:05 |
| 2° | −10.47 | −2.38 | None from 08:00 to 11:30 |

Find 10:33 in [route.csv](./route.csv). Its motion_from_10 is 0.87503°, just under two Moon widths since arrival. The 0.5° case fell below threshold at the next minute. Adding glare moved the last passing minute to 10:18, at 0.53° displacement. The haze case last passed at 09:34, before arrival. A 10-arcminute glow with the same total light remained detectable throughout the clear-sky interval.

The light continued moving. By 11:30 the calculated direction had changed by 4.05° from arrival. A slow apparent passage high over the road is compatible with one reading of Matthew 2:9. Its horizontal compass direction lay within 5° of the initial town bearing for only 22 of 121 travel samples. This geometry could not single out a house.

## Model and scope

We tested a parabolic orbit published by Mark Matney and added a contrast test and sensitivity comparisons. The [Old City of Jerusalem](https://whc.unesco.org/en/list/148/maps/) and the [Nativity property in Bethlehem](https://whc.unesco.org/en/list/1433/maps/) supply modern reference points. The observer moves at constant speed over the 8.478 km great-circle arc from 08:00 to 10:00, then remains in Bethlehem through 11:30. The road, arrival time and ancient weather are unknown.

- The Julian calendar year is astronomical −4. Local noon corresponds to JD 1719755.898 UT. TT minus UT is 10,572 s. The J2000 ecliptic elements are q = 0.0407 au, e = 1, ω = 346.25°, Ω = 93.01°, i = 1.39° and perihelion JD 1719785.565 TT.
- The calculation uses two-body parabolic motion, VSOP87D Earth positions, precession, light time and a moving observer at 780 m elevation. It omits gravitational perturbations to the comet, local terrain and atmospheric refraction. The published rounded orbit gives about 405,300 km at closest geocentric approach here, compared with about 389,000 km in the original study. The printed digits in the CSV files allow numerical comparison. They exceed the historical precision.
- For the baseline we assume any earlier outburst has faded. Given observer range Δ and heliocentric range r in au, apparent magnitude is m = 4 + 5 log₁₀(Δ) + 6.25 log₁₀(r) + 0.20 / sin(a). Here a is altitude. No dust scattering enhancement is assumed.
- For the clear sky let h be solar altitude in degrees, z the solar zenith angle and γ the angular separation from the Sun. Use radians for a, z and γ. Set Lz = 100 + 63h + h(h − 30) exp[0.0346(h − 68)] and g(x) = 0.91 + 10 exp(−3x) + 0.45 cos²(x). Then B = Lz [1 − exp(−0.32 / sin a)] g(γ) / [0.274 g(z)] in cd/m².
- For a uniformly bright disk of diameter d in radians set A = 4π sin²(d/4) in steradians. The point limit uses A = 0. Following Crumey's daylight contrast model, set I₀ = (0.0001772 B^0.25 + 0.00007167 B^0.5)² and u = 1.146 − 0.0885 log₁₀(B). The threshold illuminance is I = F [I₀^u + (0.002720 B A)^u]^(1/u) lux. The limiting magnitude is −2.5 log₁₀(I / 0.00000254). Detection requires m at or below this magnitude with the object and Sun above the horizon.
- We used F = 2.4 for ordinary detection and 1 for laboratory sensitivity. For glare, add 800,000 / θ² to B only when solar separation θ in degrees lies between 1 and 30. This illustrative Stiles–Holladay case assumes 80,000 lux at the eye. Use the clear calculation elsewhere. Haze doubles background luminance and extinction.
- **Important uncertainty.** At 10:00 the modeled sky is 6,187 cd/m². The underlying laboratory backgrounds extend to 3,426 cd/m². A total of 154 of the 211 clear-sky samples exceed that range. Those estimates extrapolate. The true brightness, size and distribution of the coma are unknown. Threshold crossings are conditional model results, not observations or probabilities.

## Data guide

Each CSV uses UTF-8 with a header row. Angles are degrees unless specified. Times share the local solar clock used above.

| File | Rows | What it contains |
|---|---:|---|
| [route.csv](./route.csv) | 481 | Local directions from 04:00 to noon, horizon and compass tests, light-time-adjusted geocentric km and angular speed in degrees/hour |
| [daylight.csv](./daylight.csv) | 211 | Observer range in km, solar distance in au, sky luminance, limiting magnitudes, source brightness and largest detectable diameter |
| [scenarios.csv](./scenarios.csv) | 176 | Four sky/observer conditions × four brightness assumptions × eleven sizes |
| [spring.csv](./spring.csv) | 101 | Daily geocentric ecliptic positions at 12:00 UT relative to the 270°–280° longitude and −5° to +10° latitude sampling box |
| [dates.csv](./dates.csv) | 11 | Proposed June 3–13 trajectories, one per day |
| [walks.csv](./walks.csv) | 100 | Arrival times from 06:00 to noon in 15-minute steps and four trip durations |
| [variants.csv](./variants.csv) | 6 | Alternative epoch, light-time, Earth rotation and observing assumptions |
| [printGrid.csv](./printGrid.csv) | 243 | Three values per printed orbital parameter, spanning half a final printed unit each way |

The four brightness cases use (H, n) pairs (4, 2.5), (8, 4), (0, 2.5) in H + 5 log₁₀ Δ + 2.5n log₁₀ r, plus a sensitivity trial with magnitude −12.7 before extinction at the closest sampled observer distance, scaled by inverse square. For a physical diameter D and range R in km, d = 2 arctan[D/(2R)]. The glare rows contain only 109 eligible minutes. Other conditions use 211. The walk and after counts both include 10:00. The first_test field is a zero-based offset. Margin equals limiting magnitude minus object magnitude.

For the orbit tables, q is perihelion distance in au, tp is perihelion Julian date, dt is seconds and n counts travel samples. The direct and 206 fields count compass matches to the initial 195.64° direction and an alternative 206° road bearing. The sky miss measures separation from the upward arc over the route. Shift and pause fields compare positions with the direction at arrival. Sweeps overlap and have no assigned statistical weights.

## Checks and sources

The QEL 512³ matrix evaluated 4,274 geometry and control decisions, 32,648 visibility decisions and 32,648 joint decisions from precomputed inputs. All matched direct logical tests. The joint test adds 5° forward-arc and displacement bounds that pass throughout this particular track. The counts check implementation. They convey no independent evidence for any historical identification.

1. [Matthew 2:1–12, KJV](https://www.biblegateway.com/passage/?search=Matthew+2&version=KJV) and [Han shu, chapter 26, §156](https://ctext.org/text.pl?if=en&node=63677&show=parallel).
2. [M. Matney, The star that stopped, JBAA 135 (2025)](https://doi.org/10.64150/193njt), tables 1–2, equation 3 and figure 10. For a critical comparison see [A. M. Adair (2026)](https://doi.org/10.1038/s40494-026-03127-w).
3. [A. Crumey, Human contrast threshold and astronomical visibility, MNRAS 442 (2014)](https://crumey.co.uk/astronomy/mnras.pdf).
4. [Lawrence Berkeley National Laboratory, clear-sky luminance, p. 103](https://escholarship.org/content/qt6gj4h932/qt6gj4h932.pdf#page=113) and [the Stiles–Holladay relation, appendix A](https://unece.org/DAM/trans/doc/2009/wp29grsg/IGCMS-04-10e.pdf#page=23).
5. [VSOP87D Earth series](https://pymeeus.readthedocs.io/en/latest/bodies/Earth.html) and [U.S. Naval Observatory, sidereal time](https://aa.usno.navy.mil/faq/GAST).

Glory be to God, who reveals all things.
