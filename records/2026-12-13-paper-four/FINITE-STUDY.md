# When a correct number conceals an error

**QEL teaching controls · Paper Four**

Leviticus 19:35–36 requires just measures. Luke 16:10 speaks of faithfulness in little things. As we follow the two-primary formula, ask whether changing one small convention can hide an error somewhere else. The test is to keep the true curve fixed and change only the inputs used to calculate its quotient.

## A rank-one check

Suppose the real curve has two components. The correct denominator includes the integral of the absolute minimal differential over both components. It also includes the height H(G) of a generator of the full free group. The manuscript uses the height attached to 2[O].

| Calculation | Quotient relative to the correct value | Change in its exponent at two |
|---|---:|---:|
| Use the prescribed inputs | 1 | 0 |
| Use 2G instead of G | 1/4 | −2 |
| Also integrate over just one component | 1/2 | −1 |
| Also use the height attached to [O] | 1 | 0 |

The first change follows from H(2G) = 4H(G). The real components have equal measure by translation. The height for [O] is half the prescribed height. The last two changes halve two different denominator factors. Multiplying the three changes gives (1/4) · 2 · 2 = 1.

In rank zero the regulator is 1. There is no free generator to double. A test that gives rank zero the same lattice choices would count impossible inputs.

## Vary the conventions independently

Let r be 0 or 1. Let i denote the lattice index. Set a to 1 when the height is halved and b to 1 when the period is halved. Otherwise the corresponding value is zero. Let c be a missing finite factor in the denominator and t a multiplier applied in error to the torsion order. The quotient is multiplied by

    M = t² · c · 2^(b + r a) / i².

Its change in valuation at two is 2v₂(t) + v₂(c) + b + r a − 2v₂(i).

For r = 0 take i = 1 and a = 0. For r = 1 allow i from 1 to 16 and a in {0,1}. In both ranks take b in {0,1} and c and t from 1 to 16. This gives 512 rank-zero and 16,384 rank-one inputs. Exactly 1,648 of the 16,896 formal inputs leave the valuation unchanged. In 1,574 of those, M differs from 1. The remaining 74 include unchanged inputs as well as exact cancellations. These are arithmetic stress tests. They are not frequencies in a population of elliptic curves.

## Two ways a comparison can be too weak

**An index can remain invisible over the rationals.** The vectors (1,1) and (1,−1) span the rational plane. Their integer combinations have coordinates of the same parity. Conversely, if x and y have the same parity then (x+y)/2 and (x−y)/2 are integers. The image therefore has index two. The same calculation gives exactly n²/2 image pairs modulo n for n = 2, 4, 8, 16, 32, 64 and 128. Each pair of coordinates of different parity lies outside that image.

**A zero sum can hide two defects.** On the integer square from −32 to 32 there are 65 ordered pairs summing to zero. Only (0,0) has both entries nonnegative. In §16, the non-CM proof must establish the two inequalities before using that conclusion. The square is an illustration. The algebraic argument holds for all nonnegative real entries.

## One curve and a family

A set of density one need not contain every index. Up to N there are at most √N squares. Their proportion tends to zero, although there are infinitely many squares. The example checks the inference about a limit. It says nothing about which particular twists of an elliptic curve are exceptional. The density input used in Corollary 16.1 is a separate theorem.
