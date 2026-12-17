# Project-Gemini

Research drafts on the [four conjectures](original/wall-conjectures.pdf) in the original problem sheet and a finite weighted sum for twin primes. The latest work studies how much error comes from omitting integers with more than 100 distinct prime factors.

**Twin primes remain open.** The papers give proposed mathematical arguments and reproducible numerical bounds. They have not undergone independent peer review or formal verification. Some articles state additional hypotheses explicitly.

## Start here

- [Three-page guide](reports/MovingCutoffGuide.pdf) covers the latest estimate, proof sketches and limitations.
- [Main proof](reports/ninthmain.pdf) gives the argument and error budget in ten pages.
- [Complete report](reports/MovingCutoffReport.pdf) includes the guide, main proof and seven companion articles.
- [Review and reproduction notes](REVIEW.md) connect the proof steps to the source files and computational checks.

## What the bound says

For primes $p$ in $(x/2,x]$, let $T$ count those for which $p+2$ is prime. Write $P=\pi(x)-\pi(x/2)$ and $N=2C_2P/\log x$, with $C_2$ the twin prime constant. The sum $S_{100}$ uses squarefree $n=p+2$ with an even number of distinct prime factors from 2 through 100. It adds their weights and divides by $N$, where

$$
W(n)=\sum_{d\mid n}\mu(d)\left(\frac{\log(n/d^2)}{\log x}\right)_+.
$$

The [latest draft](research/09-moving-cutoff/ninthmain.tex) argues that

$$
\limsup_{x\to\infty}\left|T/N + S_{100} - 2\right| < 0.00190886.
$$

This lowers the proposed truncation bound by **26.5%** from the previous 0.00259588. The signed estimate stops after identifying the 89 smallest factors except at very small scales. The correction tracks the size of a marked factor in 32 bands.

The inequality would give $S_{100}<2.00190886$ for all sufficiently large $x$. A bound of $S_{100}\le 1.99809114$ along an unbounded sequence would then imply infinitely many twin primes. Establishing such a sequence, including the stronger target of 1.989, remains open. A smaller truncation error alone cannot exclude $T/N\to 0$.

## A direct test along a sequence

The [variable-cutoff note](reports/ninthadaptive.pdf) studies the primes $p$ for which the smallest prime factor of $p+2$ is at least $x^a$. Write $R_a$ for their count and $Q_a$ for the same count weighted by $(-1)^{\Omega(p+2)}$, where $\Omega$ counts prime factors with multiplicity. The proposed inequality is uniform for $0.265\le a\le0.268$.

$$
2T+Q_a-0.16 R_a\ge(0.02664-o(1))N.
$$

If the lower limit of the minimum of $Q_a/R_a$ over that interval is at most 0.16, then $\limsup T/N\ge0.01332$ and $\liminf S_{100}<1.98858886$. The cutoff may vary with $x$. **The parity condition is open.** See the [lower sieve argument](research/09-moving-cutoff/ninthparity.tex) for the input to this test.

## Reproduce the calculation

From the repository root, with Python 3.10 or later and assertions enabled, run

```sh
python3 reproduce.py quick
```

This uses only the standard library and the committed count tables. The combined total should read `0.001908857120427003`. The last line gives the alternative estimate using Maynard alone. The program checks the inequalities with rational arithmetic. The printed decimal is rounded.

To regenerate the count tables, run the following from the repository root with a C++17 compiler named `g++` that supports 128-bit integers and signed-overflow checks.

```sh
(cd research/09-moving-cutoff && python3 ninthmain_check.py)
```

For a full rebuild of the latest volume, install TeX Live with `pdflatex`, Latin Modern and the packages used by the papers, then run

```sh
python3 -m pip install -r requirements.txt
python3 reproduce.py full
```

The PDFs and regenerated source archive go to `build/09-moving-cutoff/`. See [REVIEW.md](REVIEW.md) for earlier volumes and a faster PDF-only build.

## Research archive

Each volume preserves its original notation and numerical bounds. Later estimates supersede earlier ones for the same quantity. The guide links open shorter summaries.

| Volume | Report | Guide | Sources and checks |
| --- | --- | --- | --- |
| 9 | [The 100-factor error with a moving cutoff](reports/MovingCutoffReport.pdf) | [3 pages](reports/MovingCutoffGuide.pdf) | [Moving cutoff](research/09-moving-cutoff/) |
| 8 | [Cancellation across the 100-factor cutoff](reports/CancellationReport.pdf) | [3 pages](reports/CancellationGuide.pdf) | [Cancellation](research/08-cancellation/) |
| 7 | [Twin primes, ranks and short averages](reports/RankReport.pdf) | [3 pages](reports/RankGuide.pdf) | [Ranks](research/07-ranks/) |
| 6 | [The 100-factor test and the parity barrier](reports/ParityReport.pdf) | [3 pages](reports/ParityGuide.pdf) | [Parity](research/06-parity/) |
| 5 | [A tighter bound on the twin prime sum](reports/SequenceReport.pdf) | [3 pages](reports/SequenceGuide.pdf) | [Sequences](research/05-sequences/) |
| 4 | [Twin primes and the finite composite sum](reports/ThresholdReport.pdf) | [3 pages](reports/ThresholdGuide.pdf) | [Threshold](research/04-threshold/) |
| 3 | [A finite test and progress on four conjectures](reports/Advances.pdf) | [3 pages](reports/Guide.pdf) | [Finite test](research/03-finite-test/) |
| 2 | [Composite neighbours of primes](reports/wall-followup.pdf) | [4 pages](reports/wall-sketches.pdf) | [Composite neighbours](research/02-composite-neighbours/) |
| 1 | [Four conjectures and the gap to twin primes](reports/wall-research.pdf) | Opening pages | [Foundations](research/01-foundations/) |

[Earlier articles used as inputs](reports/inputs/) are also available individually. The papers cite their mathematical sources, including the [OpenAI mathematics collection](https://github.com/openai/math/blob/main/CONTENTS.md) and [Maynard's large-modulus theorem](https://arxiv.org/abs/2006.06572v2). The original problem sheet is preserved as supplied. Its descriptions of the literature reflect the context in which it was written.

