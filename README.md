# Project BEDROCK 🍌⛏️🐾

English · [日本語](README.ja.md) · Phase IX.5 · 14 December 2026

A calculation from particle physics and a calculation from number theory both give $8.66669639763812\ldots$. Do they agree exactly? Project BEDROCK investigates this question using a Feynman integral, a modular form, and a set of reproducible numerical checks.

$$
\boxed{7m(P)-5m(Q)\ \overset{?}{=}\ 12L'(f_{14},0)}
$$

**Open conjecture.** The [Phase V calculations](md/STATUS.md#measures) suggest the factor 12. The [Phase IX bounds](md/STATUS.md#phase9) still allow a small nonzero discrepancy.

[Run the checks](#reproduce-the-checks) · [Symbols](#symbols) · [Research notes](#research-notes) · [Recorded workflow](#research-and-verification) · [Citation and license](#citation-and-license)

## Reproduce the checks

From a fresh checkout, run these commands in the repository root with Python 3.13. They use only the standard library. Leave `PYTHONOPTIMIZE` unset so that assertions run.

~~~sh
python -m zipfile -e zip/BEDROCK-PhaseIX.5-Handoff.zip handoff
python -B handoff/bedrock/phase9/modular/enclosure.py
python -B handoff/bedrock/phase9/checks/ratios.py
~~~

- **`enclosure.py`** should print `R(1) outward enclosure [-4550, 4551] * 10^(-1045)`. This interval contains zero, so the calculation cannot decide the equality.
- **`ratios.py`** checks indices 0 through 96. The expected failures are `[0, 1, 2, 3, 4]`. The [inequality under study](#what-remains-open) starts at index 5.

The [Phase IX.5 ZIP](zip/BEDROCK-PhaseIX.5-Handoff.zip) holds the manuscripts, scripts, tables, and saved outputs. If you downloaded just that file, extract it into `handoff/` and run the last two commands from the folder containing `handoff/`. For the full test suites, see the [reproduction guide](md/README.md#reproduce).

## Symbols

| Symbol | Meaning |
|---|---|
| $P$ | The five-variable Laurent polynomial from the four-loop calculation. |
| $Q$ | The three-variable Laurent polynomial whose boundary determines the integration path. |
| $m(A)$ | The logarithmic Mahler measure, the average of $\log\lvert A\rvert$ over independent, uniformly distributed points on the unit circle. |
| $\mathcal M$ | The combination $7m(P)-5m(Q)$ on the physics side. |
| $\mathcal J$ | The modular period $(192/5)L'(f_{14},0)$ on the same path. |
| $E$ | A connection coefficient that vanishes exactly when $\mathcal M=(5/16)\mathcal J$. |

## Where the two sides come from

The physics calculation starts with the equal-mass, four-loop *banana* integral in two spacetime dimensions at $t=p^2/m_{\mathrm{mass}}^2=-7$. The two polynomials are

$$
\begin{aligned}
P &= 7+\left(\sum_{j=1}^{5}x_j\right)\left(\sum_{j=1}^{5}x_j^{-1}\right),\\
Q &= 9-(1+x+y)(1+x^{-1}+y^{-1})+z.
\end{aligned}
$$

**The Feynman integral.** The maximal cut gives periods of the homogeneous differential equation. The full integral also depends on the inhomogeneous term and the physical boundary conditions. [Phase V](md/STATUS.md#measures) uses these data to compute one real coordinate of the solution in a period basis,

$$
y_{\mathrm{banana}}(-7)=\frac{16}{\pi}\mathcal M.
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

On the branch obtained by following the real axis from $q=0$, the residue of $G(q)=\mathscr R(q)/(1-q)$ at $q=1$ is $-E$. The conjecture asks whether this singularity is removable. Poles on other branches leave the question open.

The two checks above test a [coefficient criterion](md/NEXT.md). Write $\mathscr R(q)=\sum_{n\ge0}r_n q^n$ and $s_n=\sum_{k=0}^{n}r_k$. Then

$$
E=0\quad\Longleftrightarrow\quad 0\lt s_n\lt -5r_n\quad\text{for every }n\ge5.
$$

[Phase IX](md/STATUS.md#phase9) gives $E\in[-4550,4551]\times10^{-1045}$. Combining that interval with the analytic bounds in `handoff/bedrock/phase9/cone.md` establishes the inequality for $5\le n\le10000$. The infinite range remains open.

## Research notes

The Japanese notes in `md/` are readable on GitHub. Paths to individual manuscripts and scripts in those notes are relative to `handoff/bedrock/` after extraction. The original README inside the ZIP lists conversation logs among the contents. Those logs are absent from the public archive.

| Question | Where to start |
|---|---|
| How did the project get from the two-loop sunrise integral to the four-loop banana integral? | [Research history](md/README.md#history) |
| Which claims have derivations, numerical checks, or internal reviews? | [Claim status](md/STATUS.md) |
| Which branches, signs, and normalizations are used? | [Notation](md/NOTATION.md) |
| Which approaches have been ruled out, and under what assumptions? | [Obstructions](md/OBSTRUCTIONS.md) |
| What is the starting point for Phase X? | [Open problem and proposed approaches](md/NEXT.md) |

## Research and verification

The following table summarizes the project's [recorded workflow](md/README.md#history) for research and verification with **Codex, Claude, ChatGPT, and Perplexity**. The project lead set the questions and directed the investigation.

| AI system | Role recorded by the project |
|---|---|
| **Codex** | Recomputed periods, proposed candidate identities, and developed analytic arguments and verification scripts from Phase V onward. |
| **Claude** | Investigated the theory, performed independent calculations, reviewed selected derivations, and explored arithmetic and motivic approaches. |
| **ChatGPT** | Organized research questions, suggested how to divide the work, and proposed tests for counterexamples. |
| **Perplexity** | Surveyed prior work and checked the publication and verification status of earlier results. |

Readers can rerun the published code and compare the saved outputs. The public files alone cannot independently establish every tool's role. The [review record](md/STATUS.md) documents internal checks. The project makes no claim of external peer review or formal verification.

## Citation and license

> Riku Tono (2026). *Project BEDROCK*, Phase IX.5. Research notes and verification code. [GitHub archive at revision `b0a87bb`](https://github.com/Riku-Tono/project-bedrock/blob/b0a87bbd7f000c53e79418aaba4d7c2c63d681cf/zip/BEDROCK-PhaseIX.5-Handoff.zip).

[MIT License](LICENSE.txt) · Copyright © 2026 Riku Tono
