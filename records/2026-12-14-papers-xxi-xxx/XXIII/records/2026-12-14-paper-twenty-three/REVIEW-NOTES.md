# Paper XXIII · Scope of the review

OpenAI, [Prime Predecessors with an Even Number of Prime Factors](https://github.com/openai/math/blob/14ea6cac63e09eabec378c78c21b8c106640cc33/preprints/Prime-Predecessors-with-an-Even-Number-of-Prime-Factors-September-17-2026/paper.pdf), September 17, 2026. The source has 45 pages and 599,500 bytes. Its SGL Prime C059 file fingerprint is

    sglp3:b2b512:v1:file:9a8c81aa37b14b26181de16f1cce094f1bf569f8f6381c3720fc220409398c9e620089b77c63a5233537f67f7de76ff742796d1a590691a86da7cfb98c6cbaab

The printed bibliography names the September 24 version of the companion [4]. These dates identify versions. They do not establish first publication or priority.

## What the manuscript claims

Theorem 1.1 asserts that infinitely many primes p have a squarefree predecessor p−1 with an even number of prime factors. Equivalently, μ(p−1)=1. Counting occurrences and counting distinct factors agree under the squarefree condition. The proof seeks positive weight for prime outputs at arbitrarily large scales. It gives no numerical threshold here and this edition makes no claim about a limiting proportion.

## What we checked

The eight chapters follow pages 1–45. The reader lists the five references on page 45. Study headings locate all 139 numbered equations. Across 126 Scripture panels, 353 occurrences of Hebrew or Greek verses are paired with English at 32 distinct verse locations. The passages guide the questions. Mathematical conclusions depend on the stated hypotheses and deductions.

Seventeen teach-backs and eighteen sets of finite tests cover the argument through §8.5. The finite checks reproduced the recorded results on a second run in the same computing environment. The [finite study](FINITE-STUDY.md) gives the ranges and counterexamples.

## Points that can change a reading

- In §4.2 the residual estimate is used at a fixed precision. Choose that target first, then the corresponding comparison parameters and the number of labels. No single choice at every precision is needed.
- Our draft lost a conjugation in §4 during transcription. The printed equations (4.7), (4.17) and (4.19) on pages 13, 15 and 16 conjugate the first core. We restored that reading and compared it with (6.19), (6.24) and (6.26) on pages 30 and 32. The discrepancy coefficient remains unbarred inside the first core. The bar acts on the whole core in the pairing.
- The negative correction in (7.2) is necessary because the principal character counts only units whereas the subtracted term uses all the weight.
- The large-x tests in §8.5 serve different purposes. Three-factor exclusion can already hold at a scale where the proposed window misses one or both prime factors of a two-factor composite. We exhibit this finite limitation. It leaves the stated sufficiently-large-x argument intact.
- We compared the imported statements with retained Paper XXI, including its Lemma 2.9, graph and comparison statements in §§3–4, discrepancy condition (5.4) and Lemmas 7.3–7.4. This checks the stated hypotheses and where they enter the reading.

## What remains open

This conditional teaching edition does not independently establish every uniform high-frequency bound, graph estimate, error term, block sieve or proxy estimate. External results require separate verification. Equation coverage records the reader’s navigation through the source. The finite checks and teaching review do not certify the entire proof or constitute independent human peer review.
