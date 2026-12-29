# Project BEDROCK research guide

**Phase IX.5 · 14 December 2026** · [Project overview](../README.md) · [日本語](README.ja.md) · [Claim status](STATUS.md) · [Obstructions](OBSTRUCTIONS.md) · [Notation](NOTATION.md) · [Phase X](NEXT.md)

**The open problem is to decide whether $E=\mathscr R(1)$ vanishes on the original real branch.** The monodromy identity in Phase IX, equation (2) of `phase9/singularity.md`, isolates a constant solution. The physical boundary conditions determine its coefficient, but we do not know whether that coefficient is zero.

- **To work on Phase X**, start with [the open problem](NEXT.md), then read about the loops and return paths in `phase9/geometry/monodromy.md` and the scope of the projection in §5 of `phase9/domb/fricke.md`. Check the [obstructions](OBSTRUCTIONS.md) before pursuing a new approach.
- **To check the normalization**, follow the physical and modular calculations separately in §1, keeping [§§4–7 of the notation guide](NOTATION.md#interval) at hand. The [claim status table](STATUS.md) lists the evidence and dependencies for each step.
- **To reproduce the calculations**, start with the [two standard-library checks](#reproduce). You can compare the results with saved outputs without repeating the earlier integer-relation searches.

Extract the [English ZIP](../zip/BEDROCK-PhaseIX.5-English.zip) into `handoff/`. Manuscript and script paths in this guide are relative to `handoff/bedrock/`. For instance, `phase9/cone.md` is at `handoff/bedrock/phase9/cone.md`. The [index](ARCHIVE.md) lists the manuscripts by topic. The [Japanese original](../zip/BEDROCK-PhaseIX.5-Handoff.zip) uses the same paths.

## 1. From a Feynman integral to one unknown constant

### The physical calculation

How do the periods of an arithmetically distinguished fiber enter the full integral selected by the physical boundary conditions? The project began with elliptic periods and their normalization for the equal-mass two-loop sunrise integral. It then turned to Calabi–Yau periods of the equal-mass four-loop banana integral in two spacetime dimensions. The maximal cut gives homogeneous solutions. The full integral also requires the source term and boundary constants.

Set $t=p^2/m_{\rm mass}^2$ and $z_{\rm CY}=1/t$. For $t<0$,

$$
I(t)=16\int_0^\infty vJ_0(\sqrt{-t}\,v)K_0(v)^5\,dv.
$$

At $t=-7$ we work on the negative real axis with the real logarithm $\log(-z_{\rm CY})$. Section 3 of `BEDROCK_PhaseIV_report.md` and §3 of `phase5/bessel/four_step.md` discuss $L_{34}(tI)=-120$ and the boundary conditions. Expanding $tI/\pi^4$ and its first three derivatives in a period basis gives the real coordinates $x,y$. In particular, $y$ is a coordinate in this basis, distinct from the imaginary part of the integral.

For a Laurent polynomial $A$ in $d$ variables, define its logarithmic Mahler measure by

$$
m(A)=\int_{[0,1]^d}\log\lvert A(e^{2\pi i u_1},\ldots,e^{2\pi i u_d})\rvert\,d^du.
$$

Here we use

$$
\begin{aligned}
P&=7+\left(\sum_{j=1}^5 x_j\right)\left(\sum_{j=1}^5 x_j^{-1}\right),\\
Q&=9-(1+x+y)(1+x^{-1}+y^{-1})+z\\
 &=6-x-x^{-1}-y-y^{-1}-x/y-y/x+z,\\
\mathcal M&=7m(P)-5m(Q).
\end{aligned}
$$

The variables are independent and uniform on the unit circle. Rotation invariance lets us fix $x_5=1$ in $P$. Write $S_j$ for the squared length of the sum of $j$ independent planar unit steps with uniformly distributed directions. Then $m(P)=\mathbb E\log(7+S_5)$ and $m(Q)=\mathbb E\log\max(1,9-S_3)$. The switch at $S_3=8$ selects the cycle used to compare the two calculations.

The two results in equations (1)–(5) of `BEDROCK_PhaseV_report.md` have different dependencies.

| Result | Inputs |
|---|---|
| A. $y_{\rm banana}(-7)=Y_{\rm CY}$ | The physical solution above and the endpoint period ratios $-1/5,-1/6$ in `phase5/involution/periods.md`. The odd-order case has a second derivation using logarithmic moments in `phase5/log_period.md`. |
| $Y_{\rm CY}=16\mathcal M/\pi$ | The common logarithm for four steps (`phase5/bessel/four_step.md`) and the transformation to three steps (`phase5/modular/three_step.md`) give $m(Q)=m(P)-4J_{\ast}/\pi^2$. This eliminates the Bessel integral $J_{\ast}$ independently of A. |

### The modular calculation

Let $f_{14}$ be the level-14 weight-4 newform `14.4.a.a` and $g=f_2$ the weight-2 form `14.2.a.a`, both normalized by $a_1=1$. Write $L(f,s)$ for the analytic continuation of $\sum a_n n^{-s}$ and $L'$ for its derivative in $s$. Modular lemma M1 (`y_research/README.md`) defines $Y_{14}=14112L(f_{14},4)/\pi^5$.

**Conjecture B asks whether $Y_{\rm CY}=Y_{14}$.** The functional equation gives $L'(f_{14},0)=147L(f_{14},4)/(2\pi^4)$. With the physical reduction above, B becomes the question of the factor 12.

The comparison in `phase6/path_comparison.md` follows the cycle $\mathcal C=\partial\{\lvert1+x+y\rvert^2\le8\}$ on $X_0(14)$ once in the boundary orientation. See `phase6/periods/axis.md` for the circle in the upper half-plane and the logarithm branches determined by infinite products. In `phase6/geodesic.md`, combining the periods in a $2:1$ ratio cancels the level-7 contribution and leaves a cusp correction,

$$
\mathcal J=2J_w+J_u+\frac{96}{5}\log 7
=\frac{192}{5}L'(f_{14},0).
$$

This evaluation is independent of the conjectured value of $\mathcal M$. The two kernels now lie on the same cycle with winding number one (`phase6/weight_projection.md`). The missing comparison is $\mathcal M\overset{?}{=}(5/16)\mathcal J$. Proving it would give $(5/16)(192/5)=12$.

### Where the unknown constant enters

| Step | Manuscripts | Result needed in the next step |
|---|---|---|
| 1 · VII | `phase7/regular.md`<br>`phase7/pf14/pf14.md` | Remove singular exact differentials. On $x\in[0,\lambda]$ with $\lambda=4\sqrt2-5$, obtain $\int F_M\,d\mu=\mathcal M$ and $\int F_J\,d\mu=\mathcal J$. |
| 2 · VII | `phase7/connection.md`, (1)–(4) | Match the solutions of $\mathcal A P=U$ analytic at the two endpoints at $m_{\ast}=\lambda/2$. The columns of the determinant $\delta(U)$ contain values and first and second derivatives. One term survives the removal of exact differentials and the symmetry operations. |
| 3 · VIII | `phase8/adjoint.md`, (2)–(3)<br>`phase8/constants.md` | For $D=x(4-x)(7-10x-x^2)$, the factor $c_m=D'(0)D'(\lambda)/(4D(m_{\ast})^3)$ is negative. Then $\delta(U)=c_m\pi^2\int U\,d\mu/(2\sqrt2)$. |
| 4 · VIII | `phase8/algebraic.md`, §§1–3 | Introduce the auxiliary variable $q$ and $\mathscr R=4\sqrt2c_m P_2M_{\ast}-5d$. When both endpoints reach the midpoint at $q=1$, the $\log7$ correction cancels. The formula incorporates the proposed multiplier but requires no initial periods or $L$-values as inputs. |
| 5 · IX | `phase9/holonomic.md`<br>`phase9/minimal.md`<br>`phase9/singularity.md` | Adjoin partial sums to the 228 components. The ordinary residue of $G=\mathscr R/(1-q)$ at $q=1$ on the original real branch is $-E$. Poles and logarithms on other branches leave this value undetermined. |

Phase X starts from

$$
\begin{aligned}
E&=\mathscr R(1)=16\delta(F_M)-5\delta(F_J)\\
 &=4\sqrt2\pi^2c_m\left(\mathcal M-\frac5{16}\mathcal J\right).
\end{aligned}
$$

Thus $E\overset{?}{=}0$ and $7m(P)-5m(Q)\overset{?}{=}12L'(f_{14},0)$ are equivalent open questions. Set $r_n=[q^n]\mathscr R$, $a_n=-r_n$ and $s_n=[q^n]G$. The Phase IX estimates in `phase9/cone.md` give

$$
\begin{aligned}
\tfrac52 a_n &\lt s_n-E\lt 4a_n &&(n\ge5),\\
E=0 &\iff 0\lt s_n\lt 5a_n &&\text{for every }n\ge5.
\end{aligned}
$$

The first bound applies to the **centered** sequence $s_n-E$ at every index from 5 onward. The **uncentered** inequality for $s_n$ has been established only for $5\le n\le10000$. Extending it to the infinite range is [one way to approach Phase X](NEXT.md).

<a id="history"></a>

## 2. Research history and division of work

The following table maps the project's account of the work to public manuscripts and verification code. The identifiers `log0` through `log13` refer to private conversations. The original README in the archive mentions those logs, but the public ZIP omits them. For the scope of each result, consult the manuscripts, corrections and [claim status table](STATUS.md).

| Stage | Work recorded by the project | Where to look |
|---|---|---|
| Origins · `log0`, `log1` | The project lead asked how arithmetic distinctions affect physical quantities. Perplexity surveyed publication and verification status. Claude, ChatGPT and Codex considered examples. | Private discussion of the sunrise integral |
| I · `log2` | Codex investigated $u=17,18$. Claude checked the two elliptic curves from the maximal cut and the Feynman parameters, the normalization and the arithmetic claims. The later corrections take precedence. | `BEDROCK_Claude_report.md`<br>`BEDROCK_PhaseII_BANANA_report.md`, §8<br>`verify_sunrise.py` |
| II · `log3` | Claude studied the four-loop integral at $-7,33\pm8\sqrt{17}$. Codex recomputed the newforms and periods. The relation to a noncritical value was numerical at this stage. | `BEDROCK_PhaseII_BANANA_report.md`<br>`phase2/banana_verify.py`<br>`codex_phase2/README.md` |
| III · late `log3`, `log4` | Codex proposed iterated integrals for the $x$ coordinate. Claude tried to refute the formulas using an independent implementation. The interval for $H_{14}$ and the numerical value of $X_{\rm CY}$ have different evidential status. | `x_research/README.md`<br>`BEDROCK_PhaseIII_report.md`<br>`phase3/README.md` |
| IV · late `log4`, `log5` | Codex derived M1 for $D_1,\Im W$. Claude reviewed the derivation, narrowed A for $y$ to one condition and reformulated B using measures and integrals. | `y_research/README.md`<br>`BEDROCK_PhaseIV_report.md`<br>`phase4/README.md` |
| V · late `log5`, `log7` | Codex wrote up A and the physical reduction of B. Claude checked the period ratios and the reformulation of the comparison. | `BEDROCK_PhaseV_report.md`<br>`phase5/README.md`<br>`BEDROCK_PhaseV_audit_Claude.md` |
| VI · `log6`, `log8` | Codex constructed the cycle and common measure and determined the modular factor. The simple inversion and pointwise proportionality arguments ran into obstructions. Arithmetic reviews continued through Phases VII and VIII. | `phase6/README.md`<br>`phase6/factor12.md`<br>`phase7_claude/phase6_audit.md` |
| VII · `log9`, `log10` | Codex investigated symmetry projections, a genus-5 cover and the connection determinant. Claude studied rationality, lattices and Hecke projections. | `phase7/README.md`<br>`phase7_claude/README.md` |
| VIII · late `log10`, `log11` | Codex compared the specified differential systems and constructed the series with algebraic coefficients. Claude studied the fifth component and the boundary and corrected the Phase VII arithmetic analysis. | `phase8/README.md`<br>`phase8_claude/README.md`<br>`phase8_claude/reaudit.md` |
| IX · `log12` | Codex combined the tail estimates, integer interval arithmetic, monodromy differences and nonexistence results for specified classes. The constant on the original real branch remains undetermined. | `phase9/README.md`<br>`phase9/checks/run_all.py` |
| IX.5 · `log13` | The project paused the search to document dependencies, the remaining coefficient and reproduction steps. | [Claim status](STATUS.md)<br>[Next question](NEXT.md) |

ChatGPT helped organize the questions, suggested how to divide the work and proposed counterexample searches and checks. The project lead directed the research and coordinated the handoffs. The available materials do not document independent checks or reviews by Perplexity at each later stage.

**Gaps in the record.** A standalone copy of `sunrise-note-ja.md` from `log1` could not be located. For Phase I use the report and corrections listed above. The Phase III and IV briefs (`BEDROCK_PhaseIII_Claude.md` and `BEDROCK_PhaseIV_Claude.md`) record the problem statements. The extracted `handoff/bedrock/README.md` also points to the individual manuscripts.

## 3. Reusing earlier results

- **Symbols change meaning.** A and B concern $x$ in Phase III and $y$ from Phase IV onward. In Phase IV, $\mathcal J$ denotes a Bessel integral. From Phase VI onward, it denotes a modular period on the cycle. Phases VIII and IX use an auxiliary $q$ distinct from the Fourier variable. See [notation and branches](NOTATION.md).
- **Reviews have limits.** The Phase V review (`BEDROCK_PhaseV_audit_Claude.md`) did not recheck all the interval code. The Phase VI review and its follow-up (`phase7_claude/phase6_audit.md` and `phase8_claude/reaudit.md`, §§3–4) left the modularity of $D_j$ and the constant term in the interchange calculation without independent derivations. The project distinguishes manuscripts, separate implementations, external peer review and formal verification.
- **Arithmetic corrections matter.** For $f_{14}\equiv\theta g\bmod 14$ and the projector $e_4$, use §§1 and 5 of `phase8_claude/reaudit.md`. The formula $m(P)=\pi Y_{\rm CY}/112+(5/7)m(Q)$ is a coordinate decomposition. Identifying the weight-2 subspace with a cycle still requires assumptions about a rational basis and the intersection form (`phase8_claude/pairing.md`). A correspondence between motives, the rationality of $R_4=\mathcal M/L'(f_{14},0)$ and an upper bound on its denominator remain open (`phase7_claude/denominator_bound.md`).
- **Other open questions persist.** These include the candidate value of $x(-7)$ and the constant in $\Re W$ (`BEDROCK_PhaseIII_report.md`), the numerical relations at the conjugate pair (`codex_phase2/README.md`) and $m(Q)\overset{?}{=}-8L'(g,-1)$ (`phase8_claude/mQ_conditions.md`). For the related polynomial $R=(1+x)(1+y)(x+y)+z$, Phase VII gives a derivation of $m(R)=-3L'(g,-1)$ in `phase7/regulator/R.md`. The relation $m(Q)=8m(R)/3$ is unproved. The reduction of B does not require this special value.
- **Check the hypotheses before trying a method again.** The [obstructions](OBSTRUCTIONS.md) depend on the function field, differential system, auxiliary sequences and loops. For example, differential elimination inside the integral succeeds (`phase9/domb/telescoper.md`), while the particular telescoping certificate for partial sums is ruled out (`phase9/certificate.md`).

<a id="reproduce"></a>

## 4. Reproducing the calculations

### Environment and quick checks

Run these PowerShell commands from the repository root. If you have already extracted the archive, run only the second command.

~~~powershell
python -m zipfile -e zip/BEDROCK-PhaseIX.5-English.zip handoff
Set-Location -LiteralPath handoff
~~~

**Run the remaining commands from `handoff/` unless otherwise indicated.** The recorded environment was Python 3.13.17, SymPy 1.14.0, mpmath 1.3.0 and NumPy 2.5.5. The `-B` flag suppresses bytecode files. The scripts use `assert`, so leave `PYTHONOPTIMIZE` unset and avoid `-O` and `-OO`.

~~~powershell
$env:PYTHONUTF8 = "1"
python -B -c "import sys; print(sys.version, 'assert enabled', __debug__)"
python -B bedrock/phase9/checks/ratios.py
python -B bedrock/phase9/modular/enclosure.py
~~~

Check for `assert enabled True`. Both scripts use only the standard library. Keep Phases VIII and IX together because the first script imports the rational-pair implementation in `phase8/checks/algebraic.py`.

| Script | What to compare |
|---|---|
| `phase9/checks/ratios.py` | Direct comparisons for $0\ldots96$ give failures only at `[0, 1, 2, 3, 4]`. For larger indices, the script checks endpoint inequalities used by the proof in `phase9/cone.md`. |
| `phase9/modular/enclosure.py` | The saved `phase9/modular/enclosure.txt` gives `R(1) outward enclosure [-4550, 4551] * 10^(-1045)`. This includes the initial values and truncation errors. Section 4 of `phase9/modular/enclosure.md` and $a_n>1000(4/5)^n/n$ give $\lvert E\rvert<10^{-20}a_n$ for $5\le n\le10000$ without scanning the entire range. |
| `phase9/checks/obstruction.py` | This additional check requires SymPy. The coefficient `1728 pi^3 i` appears after factoring out $C_0$. The manuscript `phase9/singularity.md` justifies the analytic continuation path. |

### Complete suites for Phases VI–IX

If necessary, install the dependencies in a working Python environment with `python -m pip install sympy==1.14.0 mpmath==1.3.0 numpy==2.5.5`. The scripts share code across phases, so keep the directory layout intact from `bedrock/phase4` onward.

~~~powershell
python -B bedrock/phase6/checks/run_all.py
python -B bedrock/phase7/checks/run_all.py
python -B bedrock/phase8/checks/run_all.py
python -B bedrock/phase9/checks/run_all.py
~~~

| Phase | Scripts | Saved output | Coverage |
|---|---:|---|---|
| VI | 12 | `phase6/checks/run_all.txt` | Boundary, projections, paths and periods, including the Phase V measure check |
| VII | 13 | `phase7/checks/run_all.txt` | Projections, endpoints, local connections, covers and regulators |
| VIII | 6 | `phase8/checks/run_all.txt` | Cofactors, differential systems, normalization, algebraic coefficients and the first 80 terms |
| IX | 8 | `phase9/checks/run_all.txt` | The 228 components and partial sums, coefficient bounds, intervals, monodromy and projections |

The Phase IX.5 project record reports that all 39 scripts exited with code 0 in a working copy and all four outputs matched the saved records byte for byte. The suites include floating-point quadrature and numerical Fourier comparisons. **Passing the suites leaves $E=0$ open.** See [Phase IX claim status](STATUS.md#phase9) for the distinctions between exact finite comparisons, analytic tail bounds and conditional claims.

### Earlier computations and separate audits

The working directories below are relative to `handoff/bedrock/`. Change into the indicated directory and run each set of arguments separately after `python -B`. Keep the saved outputs intact. **Use a working copy for the Phase VII and VIII arithmetic scripts because they write to the output files themselves.**

For example, from `handoff/`, the Phase III interval calculation runs as follows.

~~~powershell
Push-Location bedrock/phase3
try {
    python -B p3_h14_interval.py 150
} finally {
    Pop-Location
}
~~~

Look for `M = 150` and `width  = 6.956e-86`. The Phase IV command `p4_rigorous.py 160` starts with 454 terms and gives an interval of $[-1.74683,1.74709]\cdot10^{-98}$ for `Y_CY - Y_14`. Check the precision and interval width as well as the exit code.

| Phase and working directory | Arguments | Comparison |
|---|---|---|
| I · `./` | `verify_sunrise.py` | Curves, periods and CM points in `verify_sunrise_output.txt` |
| II · `phase2/` | `banana_verify.py` | Bessel representation and coordinates in `phase2/banana_verify_output.txt` |
| II · `codex_phase2/` | `critical.py`, `compare.py` | Checks using saved coefficients in `codex_phase2/checks.txt` |
| III · `x_research/` | `compact.py 80` | Formula and precision in `x_research/README.md`. The 500-digit check has a separate record in `x_research/checks_500.txt`. |
| III · `phase3/` | `p3_identity.py`, `p3_h14_interval.py 150` | Symbolic and interval results in `phase3/README.md` |
| IV · `y_research/` | `check_d1.py`, `check_imw.py` | Finite comparisons for M1 in `y_research/checks.txt` |
| IV · `phase4/` | `p4_ode_proof.py`, `p4_rigorous.py 160` | Overview in `phase4/README.md` and intervals for both sides in `phase4/rigorous_output.txt` |
| V · `phase5/` | `check_mahler.py`, `bessel/check_four_step.py` | Direct computation in `phase5/mahler_results.txt` and four-step calculation in `phase5/bessel/check.txt` |
| V review · `phase5_audit/` | `p5_logid.py`, `p5_split_fast.py` | Section 4 of `BEDROCK_PhaseV_audit_Claude.md` |
| VII arithmetic · `phase7_claude/checks/` | `audit_exact.py` | `phase7_claude/checks/audit_exact_output.txt` |
| VIII arithmetic · `phase8_claude/checks/` | `rigor_checks.py` | `phase8_claude/checks/rigor_checks_output.txt` |

Phase IX.5 used the saved output of `banana_verify.py` and reran the other 16 examples in the table. The Phase II candidate values were recomputed with `compare.py`. The table is a selection of experiments.

**Protect the saved data.** Regenerating the coefficients with `codex_phase2/newforms.py` writes CSV and JSON files. Generating the nine integrals with `phase3/p3_vde.py` writes a pickle file. The two arithmetic checks above write `*_output.txt` files. Run these in a working copy. The `-B` flag still permits ordinary file writes. The separate PARI/GP comparison in `codex_phase2/check.gp` is optional and independent of the Python suites.

[Project overview](../README.md) · [日本語](README.ja.md) · [Claim status](STATUS.md) · [Phase X](NEXT.md)
