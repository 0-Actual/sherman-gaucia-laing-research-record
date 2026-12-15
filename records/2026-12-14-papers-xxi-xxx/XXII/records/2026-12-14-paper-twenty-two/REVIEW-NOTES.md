# Paper XXII · Scope of the review

OpenAI, [The Poisson–Dirichlet law for prime predecessors](https://github.com/openai/math/blob/14ea6cac63e09eabec378c78c21b8c106640cc33/preprints/The-Poisson-Dirichlet-Law-for-Prime-Predecessors-September-24-2026/paper.pdf), September 24, 2026. The date identifies the version used. It does not establish priority. The original has 74 pages and 795,971 bytes. Its SGL Prime C059 file fingerprint is

    sglp3:b2b512:v1:file:62663b98a4346b5447d070e72a60c640b48c6365665ad549f47ea81c348b8b18db738d8cb9ad12c926516d4a80047ab9bd5e7c3652074d5e933a4441b9b47894

## What the manuscript claims

Choose p uniformly among primes from 3 through x. Rank the prime factors of p−1 in decreasing order including repetitions, and use ones after the list ends. Divide each logarithm by log(p−1). For each fixed number of leading shares the authors assert joint convergence in distribution as x tends to infinity to the corresponding ranked shares of the Poisson–Dirichlet law with parameter one. The limit describes a random draw. It does not predict a particular prime.

## What we checked

The eight chapters and Appendix A follow pages 1–72. The reader indexes 28 references on pages 73–74. Study headings locate all 248 numbered equations. In 168 Scripture panels, 480 occurrences of Hebrew or Greek verses are paired with English across 40 distinct locations. The passages guide the questions. The mathematical claims rest on their stated assumptions and deductions.

Twenty teach-backs and twenty sets of finite checks cover the argument through the Mellin inversion in Appendix A.4. The finite checks reproduced their recorded results in the same computing environment. The [finite study](FINITE-STUDY.md) gives their scope.

## Points that can change a reading

- For p=601 the six factors of 600 are 5,5,3,2,2,2. Padding starts at the seventh position. This corrects a teaching example.
- The printed overbars on page 33, on the character value on page 42 and in Appendix A.3 on page 70 matter. Text extraction can lose them. The last omission changes even a simple unit circle test.
- In §5 the extra power saved on the exceptional part is specific to that part. In §7 the absolute values in (7.13), (7.30) and (7.34) belong to the printed statements. We checked them against pages 54, 59 and 60.
- In §§6.1–6.2 we compared the imported graph assumptions with the retained Paper XXI, pages 10–12 and 26–30. Keep the number of labels fixed and choose the comparison parameters together. The roughness cutoff used elsewhere in that paper does not by itself specify the graph input.

## What remains open

This conditional reading does not independently establish every uniform determinant bound, truncation error, graph estimate, limit interchange or analytic input. The cited works still require separate verification. Equation and reference coverage describe navigation through the paper. This edition makes no claim of general proof certification, human peer review or priority.
