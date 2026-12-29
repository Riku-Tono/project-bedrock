# Phase X. Does the connection coefficient vanish on the original real branch?

[日本語](NEXT.ja.md) · [Project overview](../README.md) · [Research guide](README.md) · [Claim status](STATUS.md) · [Notation and branches](NOTATION.md) · [Obstructions](OBSTRUCTIONS.md)

> **Manuscripts and verification scripts.** Extract the [English ZIP](../zip/BEDROCK-PhaseIX.5-English.zip) into `handoff/`. All archive paths below are relative to `handoff/bedrock/`. For example, `phase9/cone.md` is at `handoff/bedrock/phase9/cone.md`. See the [extraction and verification instructions](README.md#reproduce).

**Open problem. Prove analytically and independently that $E=0$ on the branch obtained by continuing the power series at the origin along the real axis.** The manuscripts through Phase IX reduce the problem to two identities.

$$
\boxed{E=\mathscr R(1)=16\delta(F_M)-5\delta(F_J)}
$$

$$
\boxed{E=4\sqrt2\pi^2c_m
\left(\mathcal M-\frac5{16}\mathcal J\right).}
$$

Here $c_m<0$, $\mathcal M=7m(P)-5m(Q)$, and $\mathcal J=(192/5)L'(f_{14},0)$. Thus $E=0$ is equivalent to $\mathcal M=12L'(f_{14},0)$. **The proposed proportionality factor is $5/16$.** The normalization used in the manuscripts leaves the equality to be proved.

## 1. The branch and the quantity to determine

In the Phase VIII construction (`phase8/algebraic.md`, §§1–3), $q$ is an auxiliary variable distinct from the Fourier variable. Write $C_0=4\sqrt2\,c_m$ (denoted by $C_R$ in the geometry notes).

$$
P_2(q)=36\arcsin^2(\sqrt q/2),\qquad
\mathscr R(q)=C_0P_2(q)M_*(q)-5d(q),\qquad
G(q)=\frac{\mathscr R(q)}{1-q}.
$$

Start with the real power series at the origin and approach $q=1$ through $0<q<1$. On this branch, $P_2$, $M_{\ast}$, and $d$ are holomorphic in the disks centered at the origin with radii $4$, $5/4$, and $2$, respectively. Their values are $P_2(1)=\pi^2$, $M_{\ast}(1)=\mathcal M-6\log 7$, and $d(1)=\delta(K_{\ast})$. Both identities above rely on including the correction $K=K_{\ast}+(24/5)N\log 7$.

$$
G(q)=\frac{E}{1-q}-\mathscr R'(1)+O(q-1),\qquad
\operatorname{Res}_{q=1}G(q)\,dq=-E.
$$

We already know that $\mathscr R$ is holomorphic here. **Is the singularity of this branch of $G$ removable?** The usual residue is the negative of the coefficient of $1/(1-q)$.

## 2. The Phase IX monodromy identity

Fix a base point $0<q_{\ast}<1$. Let $\gamma_j$ denote continuation along the positive real axis with small detours around intervening singularities, followed by one counterclockwise loop around $q=j$ and a return along the reverse path. Apply the operators **from right to left**. The singularity manuscript (`phase9/singularity.md`, §§1–2, equation (2)) gives

$$
\boxed{(\gamma_2-1)(1+\gamma_0)(\gamma_4-1)G
=\frac{1728\,C_0\pi^3 i}{1-q}.}
$$

1. The loop around $4$ sends $\phi=\arcsin(\sqrt q/2)$ to $\pi-\phi$ and changes $P_2(1)$ from $\pi^2$ to $25\pi^2$. It fixes $M_{\ast}$ and $d$, so taking the difference eliminates $d$.
2. The operator $1+\gamma_0$ eliminates the odd part in $\phi$, leaving $72C_0\pi^2 M_{\ast}/(1-q)$.
3. The identity $(\gamma_2-1)M_{\ast}=24\pi i$ gives the right-hand side. The left-hand side is **a linear combination of several branches**. Its nonzero value determines neither the value nor the sign of $E$ on the original real branch.

Two related calculations give different information.

| Manuscript | What it establishes | What remains open |
|---|---|---|
| Cubic logarithm and return path (`phase9/geometry/monodromy.md`, equations (1), (7), (8)) | For $\gamma=\gamma_{5/4}$, we have $(\gamma-1)^3M_{\ast}=60\pi i$. On the branches $\gamma^j$ obtained by the prescribed detour around the interval where the roots collide in the variable $h=5/(4q)-1$, both a nonzero pole term and a nonzero logarithmic term remain in $G$ for $j\ne0$. | Here $j$ counts turns. The result leaves $j=0$ undecided. |
| Symmetric Fricke differences (`phase9/domb/fricke.md`, equations (4)–(5)) | Form $\mathfrak D$ by averaging the symmetric differences for positive and negative turns around $5/4$ over the upper and lower paths. With $\mathfrak E=\gamma_0^2+\gamma_0^{-2}-2$, the operator $\Pi=\mathfrak E\mathfrak D/72$ is a projection on the specified three-dimensional space. | $(\Pi\mathscr R)(1)=16\delta(F_M)$ and $((1-\Pi)\mathscr R)(1)=-5\delta(F_J)$. It remains to prove that these two terms sum to zero. |

The scripts check the symbolic identities (`phase9/checks/obstruction.py`), branching and asymptotics (`phase9/geometry/check.py`), and the projection (`phase9/domb/fricke.py`). See the corresponding manuscripts for the justifications of analytic continuation along the paths and of the integrations.

## 3. Equivalent criteria and the limits of finite checks

Set $r_n=[q^n]\mathscr R$, $a_n=-r_n$, $s_{-1}=0$, and $s_n=\sum_{k=0}^n r_k=[q^n]G$. The coefficient estimates (`phase9/cone.md`) and the analysis of the minimal (recessive) solution (`phase9/minimal.md`, B2–B3) distinguish the following claims.

- For every $n\ge5$, $\tfrac52 a_n<s_n-E=\sum_{j\ge1}a_{n+j}<4a_n$. This tail is known to decay.
- $E=0$ if and only if $0<s_n<5a_n$ for every $n\ge5$, or equivalently if the inequality holds for infinitely many $n$. Changing the initial value to $s_{-1}=-E$ selects the decaying solution. The question is whether the prescribed initial value already agrees with it.
- The integer interval calculation (`phase9/modular/enclosure.md`, §4, with output in `phase9/modular/enclosure.txt`) gives $E\in[-4550,4551]\cdot10^{-1045}$. Combined with the lower bound on the coefficients, this yields the inequality for $5\le n\le10000$. The interval contains zero. The fixed-precision estimate cannot extend the conclusion to the entire infinite range.

By the monodromy identity, every homogeneous recurrence with polynomial coefficients that annihilates the actual sequence $s_n$ admits a constant solution. Before revisiting recurrence minimization, the specified forward-invariant cones, linear telescoping certificates, or the construction of a system with an ordinary point for every branch, check the [hypotheses and scope of the nonexistence results](OBSTRUCTIONS.md).

## 4. Possible directions for further research

These are **untested questions**. A proof cannot assume their answers. For each approach, first identify the data that select the original real branch at the origin.

| Approach | Question | Relevant manuscripts |
|---|---|---|
| Geometry of the original integration cycle | Which data distinguish the original branch from the continued branches — the orientation of the torus boundary, a single traversal, or the physical boundary conditions? | Path comparison (`phase6/path_comparison.md`)<br>Four-step integral (`phase5/bessel/four_step.md`) |
| Relative homology and cohomology | How should one choose a pair incorporating endpoints or logarithmic cuts so that both integration constants and boundary terms can be tracked? | Boundary regulator (`phase6/regulator/real_period.md`)<br>Boundary correction (`phase8_claude/boundary.md`) |
| Extension class of the monodromy representation | How can we compare the additive change in the constant direction with the representative selected by the original integral? | Extensions and commutators (`phase8/extension.md`)<br>Extracting the constant solution (`phase9/singularity.md`) |
| Real structure and complex conjugation | Does conjugation, which exchanges the upper and lower return paths, determine the normalization of the original real branch? | Return paths (`phase9/geometry/monodromy.md`, §§4–5) |
| Dual periods and the intersection form | Can we identify the dual of the real cycle independently and relate it to the cofactor normalization? | Adjoint (`phase8/adjoint.md`, §1)<br>Pairing (`phase8_claude/pairing.md`, §3) |
| Vanishing of the residue on one real branch | Can we derive $\operatorname{Res}_{q=1}G(q)\,dq=0$ from the original real integral while allowing poles and logarithms on other branches? | Singularities (`phase9/singularity.md`, §3)<br>Coefficients at the origin (`phase8/algebraic.md`) |
| New iterated integrals incorporating both branch points | Which increments and endpoint constants could we describe outside the existing function field by using both Phase VIII branch points $z=1,8$? | Phase VIII differential systems (`phase8/system.md`)<br>Scope of the nonexistence theorem (`phase8/extension.md`) |

## 5. Checks before starting

Verify the column order, correction terms, and branches in the following order.

1. Connection determinants (`phase7/connection.md`, equations (2)–(4)).
2. Absolute normalization (`phase8/adjoint.md`, equations (2)–(3)).
3. Sum of algebraic coefficients (`phase8/algebraic.md`, equation (1)).
4. Phase IX monodromy (`phase9/singularity.md`, equation (2)).

Run the Phase IX suite (`phase9/checks/run_all.py`) from the extracted `handoff/` directory with `python -B bedrock/phase9/checks/run_all.py`. See the [environment and instructions for other phases](README.md#reproduce).

Any new argument should identify the original cycle and path, specify the class of functions used, and explain where each constant is fixed. An independent proof cannot insert the unknown ratio into the initial data, assume the period vanishes to make a primitive single-valued, or infer equality from agreement to finitely many digits.
