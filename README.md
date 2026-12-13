# Project BEDROCK 🍌⛏️🐾

English · [日本語](README.ja.md) · Phase IX.5 · 14 December 2026

How much of a Feynman integral can we recover from the periods of a modular form? BEDROCK studies the equal-mass, four-loop *banana* integral in two spacetime dimensions. At $t=p^2/m_{\mathrm{mass}}^2=-7$, the physical boundary conditions lead to a conjecture linking two Mahler measures to a modular $L$-function.

$$
\boxed{7m(P)-5m(Q)\ \overset{?}{=}\ 12L'(f_{14},0)}
$$

**The conjecture is open.** In the [Phase V calculations](md/STATUS.md#measures), both sides begin with $8.66669639763812\ldots$. Is the factor *exactly* 12? By Phase IX, the project had reduced this question to whether a single connection coefficient $E$ vanishes.

[Reproduce the checks](#reproduce-the-checks) · [Research notes](#research-notes) · [Verification by Codex, Claude, ChatGPT, and Perplexity](#research-and-verification)

## Where the two sides come from

The logarithmic Mahler measure $m(A)$ is the average of $\log\lvert A\rvert$ when we choose each variable independently and uniformly on the unit circle. Here the two Laurent polynomials are

$$
\begin{aligned}
P &= 7+\left(\sum_{j=1}^{5}x_j\right)\left(\sum_{j=1}^{5}x_j^{-1}\right),\\
Q &= 9-(1+x+y)(1+x^{-1}+y^{-1})+z.
\end{aligned}
$$

**The Feynman integral.** The maximal cut gives periods of the homogeneous differential equation. To recover the full integral, one also needs the inhomogeneous term and the physical boundary conditions. [Phase V](md/STATUS.md#measures) uses these data to express one real coordinate of the solution in a period basis as

$$
y_{\mathrm{banana}}(-7)=\frac{16}{\pi}\mathcal M,
\qquad \mathcal M=7m(P)-5m(Q).
$$

**The modular form.** Averaging over $z$ in $m(Q)$ by Jensen's formula gives $\log\max(1,9-\lvert1+x+y\rvert^2)$. The expression changes at $\lvert1+x+y\rvert^2=8$. [Phase VI](md/STATUS.md#measures) identifies this boundary with an oriented cycle on the modular curve $X_0(14)$ and evaluates the modular period along it as

$$
\mathcal J=\frac{192}{5}L'(f_{14},0).
$$

Here $f_{14}$ is the normalized weight-4, level-14 newform `14.4.a.a`. The prime denotes differentiation with respect to $s$ in $L(f_{14},s)$.

**Why 12?** The two integrals follow the same cycle but have different integrands. The missing step is to show that $\mathcal M=(5/16)\mathcal J$. That would give the factor $(5/16)(192/5)=12$.

## What remains open

[Phases VII and VIII](md/STATUS.md#connection) construct a power series $\mathscr R(q)$ with coefficients in $\mathbb Q(\sqrt{2})$. Its value at $q=1$ measures the discrepancy between the two periods.

$$
E=\mathscr R(1)=4\sqrt{2}\,\pi^2 c_m
\left(\mathcal M-\frac{5}{16}\mathcal J\right),\qquad c_m<0.
$$

[Phase IX](md/STATUS.md#phase9) gives the interval

$$
E\in[-4550,4551]\times 10^{-1045}.
$$

It contains both zero and nonzero values. An equivalent question is whether $G(q)=\mathscr R(q)/(1-q)$ has a removable singularity at $q=1$. Its residue is $-E$ on the branch obtained by following the real axis from $q=0$. The poles found on other branches leave [this question](md/NEXT.md) open.

## Reproduce the checks

The [Phase IX.5 archive](zip/BEDROCK-PhaseIX.5-Handoff.zip) contains the manuscripts, Python scripts, numerical tables, and saved outputs. From the repository root, use Python 3.13 and a fresh `handoff` directory. These two checks use only the standard library. Keep assertions enabled by leaving `PYTHONOPTIMIZE` unset and omitting `-O` and `-OO`.

~~~sh
python -m zipfile -e zip/BEDROCK-PhaseIX.5-Handoff.zip handoff
python -B handoff/bedrock/phase9/checks/ratios.py
python -B handoff/bedrock/phase9/modular/enclosure.py
~~~

Write $\mathscr R(q)=\sum_{n\ge0}r_n q^n$ and let $s_n=\sum_{k=0}^{n}r_k$. The [Phase IX criterion](md/NEXT.md) says that $E=0$ exactly when $0\lt s_n\lt -5r_n$ for every $n\ge5$.

- **`ratios.py`** checks this inequality directly for $0\le n\le96$. The expected failures are `[0, 1, 2, 3, 4]`, all outside the range of the criterion.
- **`enclosure.py`** computes the interval for $E$ without using a modular $L$-value as input. Look for `R(1) outward enclosure [-4550, 4551] * 10^(-1045)`.

Combining the interval with the analytic bounds in `handoff/bedrock/phase9/cone.md` establishes the inequality for $5\le n\le10000$. The infinite range remains open.

## Research notes

The detailed notes are in Japanese. The copies in `md/` are readable on GitHub. Follow links to individual manuscripts and scripts from `handoff/bedrock/README.md` after extraction. The public archive omits the conversation logs mentioned in the notes.

| Question | Where to start |
|---|---|
| How did the project get from the two-loop sunrise integral to the four-loop banana integral? | [Research history](md/README.md#history) |
| Which claims have derivations, numerical checks, or internal reviews? | [Claim status](md/STATUS.md) |
| Which branches, signs, and normalizations are used? | [Notation](md/NOTATION.md) |
| Which approaches have been ruled out, and under what assumptions? | [Obstructions](md/OBSTRUCTIONS.md) |
| How do I run the full suites for Phases VI–IX? | [Reproduction guide](md/README.md#reproduce) |
| What is the starting point for Phase X? | [Open problem and proposed approaches](md/NEXT.md) |

## Research and verification

The project lead posed the original question and directed the investigation. **Codex, Claude, ChatGPT, and Perplexity** contributed to the research and verification process.

| AI system | Contribution |
|---|---|
| **Codex** | Recomputed periods, proposed candidate identities, and developed analytic arguments and verification scripts from Phase V onward. |
| **Claude** | Investigated the theory, performed independent calculations, reviewed selected derivations, and explored arithmetic and motivic approaches. |
| **ChatGPT** | Organized the research questions, proposed ways to divide the work, and suggested tests for counterexamples. |
| **Perplexity** | Surveyed prior work and investigated which results had been published or verified at the outset. |

These were internal checks. The [review record](md/STATUS.md) distinguishes draft arguments from numerical evidence. The project makes no claim of external peer review or formal verification.
