# Methods ruled out and what remains open

[日本語](OBSTRUCTIONS.ja.md) · [Research guide](README.md) · [Claim status](STATUS.md) · [Notation and branches](NOTATION.md) · [Starting points for Phase X](NEXT.md)

> **Manuscripts and verification scripts.** Extract the [English ZIP](../zip/BEDROCK-PhaseIX.5-English.zip) into `handoff/`. All archive paths below are relative to `handoff/bedrock/`. For example, `phase9/cone.md` is at `handoff/bedrock/phase9/cone.md`. See the [extraction and verification instructions](README.md#reproduce).

**Whether the connection coefficient $E=\mathscr R(1)=16\delta(F_M)-5\delta(F_J)$ vanishes remains open.** This index lists the hypotheses refuted in the research manuscripts and the nonexistence results proved under specific assumptions. Before trying a new approach, identify which assumptions it changes. The scripts check selected equations and inequalities. Independent review and formal verification of the full proofs remain incomplete.

| Objects of comparison | Sections | Key assumptions |
|---|---|---|
| Kernels on a real interval or a closed path | [§§1–2. Proportionality and inversion](#kernels) | Which representatives, measures, orientations, and branches must be preserved? |
| Functions of $x$ or $z=1-x/\lambda$ | [§§3–4. Primitives and maps](#systems) | In which function field or differential system must a formula work on all branches? |
| Coefficient sequences in the auxiliary variable $q$ | [§§5–7. Cones, telescoping, and constant solutions](#sequences) | Which auxiliary sequences and coefficients are allowed? Do we impose the initial or the terminal condition? |
| Analytic continuation at $q=1$ | [§8. An ordinary point for all branches](#branches) | Must the point be ordinary for every solution, or is regularity of the real branch from the origin sufficient? |

<a id="kernels"></a>

## 1. Pointwise proportionality on the common interval

**Ruled out.** In the affine coordinate $z$ of Phase VI, with $d\nu=dz/(\pi\sqrt{z(1-z)})$, we have $\mathcal M=\int B_M\,d\nu$ and $L'(f_{14},0)=\int B_L\,d\nu$. The kernel $B_L$ is bounded at both endpoints, whereas $B_M=-(B(1)/\pi)\log z+O(1)$ with $B(1)>0$. Hence $B_M=cB_L$ fails for every constant $c$. The logarithm persists under any reparametrization that is analytic up to the endpoints and has nonvanishing derivative there.

After removing exact differentials in Phase VII, the representatives give $\mathcal M=\int H_M\,d\nu$ and $\mathcal J=2\int J_{\ast}\,d\nu$. Now $H_M'<0<J_{\ast}'$, and $H_M-\tfrac58J_{\ast}$ changes sign exactly once. In the auxiliary family with both arguments replaced by $az$, the difference $D_c(a)=\mathcal M(a)-c\mathcal J(a)$ satisfies $D_c'(a)<0$ for $c\ge0$. Differentiating this family therefore cannot establish that the difference is constant.

**Still open.** The positive and negative areas may cancel. Other possibilities include adding a different exact differential or comparing definite integrals that combine several branches. The argument based on the original logarithm does not carry over directly to smooth representatives.

See Phase VI on the common measure (`phase6/weight_projection.md`, §§2–4) and Phase VII on regularization (`phase7/regular.md`, §§1–4). Also see the regularization check (`phase7/checks/regular.py`) and Claude's Phase VI audit (`phase7_claude/phase6_audit.md`, §2). The audit did not recheck the derivation of the joint density.

## 2. Simple inversion symmetries

| Operation ruled out | Obstruction | What remains open |
|---|---|---|
| Combine $s\mapsto64/s$ and $v\mapsto1/(8v)$ on the positive real axis and make the folded measures proportional by a real-analytic diffeomorphism preserving the endpoints and intertwining the inversions. | $h(64/s)=h(s)-\log(s/8)$. On the physics side, a one-sided square-root term survives to the right of the interior point $s=4$. The modular side is real analytic throughout the interior. | Piecewise changes of variable, integration by parts, or relations involving other periods. |
| Use $W_2,W_7$ on the boundary to cancel the difference form $\Delta_c$. | Accounting for the differential and orientation gives $\tfrac14(1+W_2^{\ast})(1-W_7^{\ast})\Delta_c=\Delta_c$. | Other symmetries or a comparison of the integrals remaining after projection. |
| Fold the representative $\Psi(p)$ averaged over the three sides, writing $y=p+37+32\sqrt2$ and $y_\pm=y(p_\pm)$. | For the unique decreasing bijection $y\mapsto y_-y_+/y$ preserving the full measure, $\Psi(p_-)+\Psi(p_+)<0$. For the reflection $p\mapsto p_-+p_+-p$ preserving the arcsine factor, $\Psi(p_-)/\sqrt{y_-}+\Psi(p_+)/\sqrt{y_+}>0$. Both violate a necessary condition for cancellation. | A different representative, a change of path or measure, or cancellation in the integral as a whole. |
| Obtain the proportionality factor by a simple trace on the specified genus-5 cover. | Summing the two branches of the pullback along $p_{14}$ doubles both sides, giving a relative factor of 1. For any integrable 1-form single-valued on the path image under $p_6$, the outward and return contributions cancel on each lift. | Changing branches by a detour, connection terms between different paths, or base point corrections. |

The manuscripts and checks are as follows.

- Phase VI inversion (`phase6/involution.md`, §§1, 3–4) and change of variables (`phase6/checks/check_involution.py`).
- Phase VII oriented projection (`phase7/projection.md`, §1) and average over three sides (`phase7/trace.md`).
- Endpoint obstruction (`phase7/reflection.md`) and integer interval check (`phase7/checks/reflection.py`).
- The cover (`phase7/cover.md`, §4) and rational identities (`phase7/checks/symmetry.py`).

These restrictions are compatible with the inversion used to derive the endpoint period ratio in Phase V (`phase5/involution/periods.md`).

<a id="systems"></a>

## 3. Primitives in specified function fields

Set $\lambda=4\sqrt2-5$ and $z=1-x/\lambda$. Use the differentials from the Phase VIII manuscript on extensions (`phase8/extension.md`, §§1–4).

$$
\omega_M=H_M(z)\frac{dx}{\sqrt{x(\lambda-x)}},\qquad
\omega_J=t(x)K(2-x)\frac{dx}{\sqrt D}.
$$

**Ruled out.** For constants $A\ne0,B$, no primitive of $A\omega_M+B\omega_J$ can be constructed from the following generators by finitely many arithmetic operations and algebraic extensions, even with no bound on the degrees.

- Algebraic functions, their logarithms, and $\eta=2\arccos\sqrt z$.
- All solutions of the specified Heun equation and their derivatives, together with all functions $H$ obtained from $dH=(p_1Y_1+p_2Y_2)dz$ for arbitrary solutions $Y_1,Y_2$ of the symmetric square equation.
- The specified level-14 Picard–Fuchs solutions, the two logarithms along the exterior path, their derivatives, and a primitive of $\omega_J$.
- Functions admitting analytic continuation for which a small loop around at least one of $z=1$ and $z=8$ acts trivially **on every branch**. This includes iterated integrals from either side that satisfy this condition.

The manuscript uses a commutator of loops around $z=1,8$ and a commutator on a cover that fixes even the logarithms of the added algebraic functions. It shows that the primitive on the physics side acquires a nonzero additive constant. The adjoint boundary form (`phase8/adjoint.md`) extends this obstruction to solving $\mathcal A P=16F_M-5F_J$ in the same field.

**Still open.** The original endpoints are $z=1,0$. It suffices to show that $(8,-5)$ annihilates the vector $(2\pi\mathcal M,\pi\mathcal J)$ obtained from the product of the two corresponding reflections (`phase8/extension.md`, §6). The argument leaves open the evaluation of definite integrals along specific paths, new iterated integrals outside the field that use both branch points $1,8$, and primitives constructed by analytic continuation along an interval. It is also consistent with the Phase VII decomposition into a single-valued exact differential and a remainder (`phase7/connection.md`).

**Restrictions under other assumptions.** Two further results use different generators.

- On the modular side alone (`phase8/geometry/modular_obstruction.md`, §§1, 4–5), $tK/\sqrt D$ has no primitive in $\overline{\mathbb C(x)}(\tau,g,g',\ell_w,\ell_u)$ or any algebraic extension of that field. The mixed theorem above allows such a primitive from the outset. Adding other differential systems requires the commutativity and fixed-field hypotheses of §5 of that manuscript.
- For finitely many modular transforms of the inversion circle (`phase8/domb/monodromy.md`, §§1, 5), the field is an algebraic extension of the field generated by single-valued meromorphic functions on the upper half-plane and finitely many angle functions $W(\gamma z)$ with $\gamma\in{\rm PGL}_2^+(\mathbb Q)$. Group the pullbacks in equation (1) of that manuscript by distinct cosets $G\gamma_i$. If the coefficient polynomials have degree at most 2, the sum can be an exact differential plus a single-valued meromorphic 1-form only when all coefficients vanish. Here $z$ is the upper half-plane variable. The result leaves open new multivalued integrals and deformations of definite integrals.

See the lower bound on the physical branch (`phase8/domb/reflection.md`), auxiliary checks on the physics side (`phase8/domb/check.py`), and symbolic checks on the modular side (`phase8/geometry/check.py`).

## 4. Maps between the specified differential systems

**Ruled out.** For the seven-component physical system $M$ and nine-component modular system $J$ of Phase VIII (`phase8/system.md`, §§1–4), the only matrix of algebraic functions satisfying $R'=B_JR-RB_M$ is zero. The reverse direction gives the same result over any finite algebraic extension of $\mathbb C(x)$. Even on a cover where the square roots are single-valued, the composition factors are $(\mathbf1,U,U)$ and $(V_t,V_t,V_t)$, respectively. The two symmetric square representations belong to distinct factors of a direct product. The systems have no nonzero common subquotient.

Adjoining a primitive on each side yields systems of dimensions 8 and 10 that **share a constant factor**. Any common subquotient is constant and at most one-dimensional. Additive monodromy still forces maps between the full systems to vanish in both directions. The statement about the absence of common factors applies only before adjoining the primitives.

**Still open.** Individual connection coefficients or period values may agree. Other local systems or relative cycles may allow a comparison. The finite-field output test (`phase8/system.md`, §5) and symbolic checks (`phase8/checks/verify.py`) cannot replace the proof of nonexistence for maps of arbitrary degree. The minimal orders of 16 for the density and 17 for a primitive (`phase8/extension.md`, §5) apply when both components occur in this variable.

<a id="sequences"></a>

## 5. Forward-invariant polyhedral cones in the specified class

The following sections use the auxiliary series of Phase VIII (`phase8/algebraic.md`) and the coupled recurrences of Phase IX (`phase9/holonomic.md`). Set $G=\mathscr R/(1-q)$, $r_n=[q^n]\mathscr R$, $a_n=-r_n$, $s_n=[q^n]G$, and $s_{-1}=0$.

**Auxiliary sequences $y_n$ for §§5–6.** Start with the components of the coupled system before adjoining the partial sums, the original factors, $r_n$, and their finite shifts. Allow finite sums, products, differentiation, and multiplication by Laurent polynomials at the level of generating functions. **Products correspond to convolution of coefficients.** Only after these operations may one adjoin constant sequences and take linear combinations of the coefficient sequences with rational functions of $n$ as coefficients. The class excludes multiplying an arbitrary factor by the generating function $1/(1-q)$ of the constant sequence.

**Ruled out.** The Phase IX cone argument (`phase9/cone.md`, §3) concerns regions that contain the actual point $(s_n,y_n)$ for each sufficiently large $n$, are forward invariant, and guarantee $0\le s_n\le5a_n$ at every point of the region. No fixed finite set of linear equalities and inequalities with coefficients rational in $n$ defines such regions. The result also covers finite unions, separate formulas for residue classes modulo a fixed integer, and changes of the active face at every step.

With $y_n$ fixed at its actual value, a constant shift of $s_n$ persists under the recurrence, while $5a_n\to0$. Thus only one point is admissible for this $y_n$. One of the finitely many faces must give equality along an arithmetic progression, contradicting §6.

**Still open.** Other auxiliary sequences or nonlinear conditions may work. In fact, §2 of the same manuscript (`phase9/cone.md`) gives a backward-invariant interval $[5/2,4]$ for $z_n=(s_n-E)/a_n$ under $z_n=(a_{n+1}/a_n)(1+z_{n+1})$ for $n\ge6$. This bounds the tail after subtracting the unknown $E$. See the coefficient ratio check (`phase9/checks/ratios.py`).

## 6. Linear telescoping certificates with rational function coefficients

**Ruled out.** The Phase IX certificate theorem (`phase9/certificate.md`, §§2–3) applies to any fixed $h\ge1$ and residue class $b\bmod h$. For an auxiliary sequence $y_n$ with $\ell$ components as in §5, it rules out an identity of the following form for all sufficiently large $n\equiv b\bmod h$.

$$
p(n)s_n=u(n)y_n,\qquad 0\ne p\in\mathbb C(n),\quad u\in\mathbb C(n)^{1\times\ell}
$$

A loop around $q=4$ changes $P_2(1)$ from $\pi^2$ to $25\pi^2$. The monodromy difference (`phase9/singularity.md`, equation (1)) therefore satisfies

$$
\lim_{q\uparrow1}(1-q)(\gamma_4-1)G
=24(4\sqrt2c_m)\pi^2 M_*(1)\ne0,\qquad
M_*(1)=\mathcal M-6\log7<0 .
$$

After clearing denominators, the corresponding monodromy difference on the auxiliary generating function side is holomorphic at $1$. The other rotated points $4\zeta$ with $\zeta^h=1,\ \zeta\ne1$ are ordinary points, so the pole survives restriction to a residue class. This argument is independent of the commutator in the variable $z$ in §3.

Consequently, there is no $T_n=u(n)y_n$ satisfying $r_n=T_n-T_{n+1}$ even if only one boundary condition is imposed. The excluded cases include $T_n=R(n)r_n$ and rational solutions of the adjoint of the specified system. Allowing an additional term $v(n)s_n$ forces $v\equiv-1$, leaving $T_n=T_0-s_{n-1}$.

**Still open.** The theorem does not automatically cover general termwise products or auxiliary sequences from new multiple sums. First check whether the monodromy difference remains holomorphic and the rotated points remain ordinary. Elimination within the four-step integral has already been achieved (`phase9/domb/telescoper.md`). If $T_0=0$, then $T_\infty=-E$. If $T_\infty=0$, then $T_0=E$. Satisfying both conditions simultaneously (`phase9/certificate.md`) is equivalent to the original goal. See the check of the coupled system (`phase9/checks/system.py`).

## 7. Eliminating the constant solution by minimizing the recurrence

**Ruled out.** Set $C_0=4\sqrt2c_m$. With base point $0<q_{\ast}<1$, let $\gamma_j$ denote continuation along the prescribed path to a small counterclockwise loop around $q=j$ and back along the reverse path. Products act from right to left. The Phase IX singularity manuscript (`phase9/singularity.md`, §§1–2) gives

$$
(\gamma_2-1)(1+\gamma_0)(\gamma_4-1)G
=\frac{1728C_0\pi^3 i}{1-q}.
$$

Every linear differential operator $L$ with rational function coefficients for which $LG$ is rational has $(1-q)\partial_q-1$ as a right factor. Every homogeneous recurrence with polynomial coefficients $\sum_j p_j(n)s_{n+j}=0$ satisfied by the actual $s_n$ for all sufficiently large $n$ has $\sum_j p_j(n)\equiv0$. The constant sequence remains a solution even after minimization. See the symbolic check of the monodromy differences (`phase9/checks/obstruction.py`).

**Still open.** The constant component of the selected solution could vanish. In the first-order inhomogeneous problem with $r_n$ fixed, the initial condition $s_{-1}=\eta$ gives the constant component $\eta+E$. Whether the condition $\eta=-E$ selecting the recessive solution agrees with the actual value $\eta=0$ remains undecided. See Phase IX on recessive solutions (`phase9/minimal.md`, B2–B3).

<a id="branches"></a>

## 8. Making $q=1$ an ordinary point for all branches at once

**Ruled out.** The pole in §7 precludes a linear system with rational function coefficients, an ordinary point at $q=1$, and $G$ as a holomorphic output. Even on a finite algebraic cover, taking a suitable positive power of $\gamma=\gamma_{5/4}$ to restore the branches of the coefficients gives

$$
(\gamma^k-1)^3G=\frac{60\pi i\,k^3 C_0 P_2(q)}{1-q},\qquad P_2(1)=\pi^2 .
$$

Furthermore, the Phase IX analysis of the cubic logarithm (`phase9/geometry/monodromy.md`, §§3–5) prescribes a return path through the lower half-plane of $h=5/(4q)-1$. On a branch obtained after $j\ne0$ turns, it gives

$$
\gamma^jG=\frac{A_j(q)}{1-q}+B_j(q)\log(1-q),\qquad
\Re A_j(1)>0,\quad B_j(1)\ne0
$$

with $A_j,B_j$ holomorphic at $1$. The logarithm survives every finite cover. Even allowing meromorphic outputs, a system with an ordinary point there cannot recover all branches of $G$ or $\mathscr R$. See the local algebra check (`phase9/geometry/check.py`).

**Still open.** The case $j=0$ lies outside the scope of this result. On the real branch from the origin through $0<q<1$, the function $\mathscr R$ is holomorphic at $1$ and $G=E/(1-q)-\mathscr R'(1)+O(q-1)$. The usual residue on this branch is $-E$. Its vanishing is precisely the open problem. See the distinction between the real branch and the full system (`phase9/singularity.md`).

## Related restrictions and gaps in the argument

| Existing result | Remaining question |
|---|---|
| In Phase V at level 6 (`phase5/modular/level6.md`, §3), simple branching in the upper half-plane prevents $e^D$ from becoming a modular unit merely by passing to a finite-index subgroup. In Phase VII on the inversion circle (`phase7/domb/arc.md`, §5), no single rational linear fractional transformation of positive determinant sends the non-CM endpoint to the specified CM endpoint. | Can one join several paths or use a different correspondence that allows branching? |
| For the Phase VI family of deformations of the $Q$ boundary (`phase6/deformation.md`, §3), $j'(8)\ne0$. The fibers cannot all be isomorphic or isogenous to the fixed $X_0(14)$ throughout a neighborhood of $M=1$. | Can one use a varying local system or compare the fibers only at the equal-mass point? |
| In the Phase VIII arithmetic study of the fifth component (`phase8_claude/fifth_component.md`, §3), the sign projection vanishes if a transposition fixes the class on the base. The flatness argument assumes a morphism of local systems into the sign component, which is irreducible for generic $t$. The restriction on correspondences of Hecke type on the base (`phase8_claude/bridge.md`, §2) has manuscript rating C and applies only to the specified pullback. | Cycles over a special line and other correspondences remain possible. No general nonexistence result for correspondences has been established. |
| The separate Phase VIII problem for $m(Q)$ (`phase8_claude/mQ_conditions.md`, §2) stalls at the direct application of the conductor-15 decomposition and modular units. The manuscript gives only numerical evidence that the noncuspidal points are CM points. | Other symbol relations or representatives may help. The main problem does not assume $m(Q)=-8L'(g,-1)$. |
| The initial constant in Phase VIII (`phase8/constants.md`, equation (4)) is undetermined by the homogeneous connection alone. The Phase IX projection (`phase9/domb/fricke.md`, §§5–6) separates the two determinants on the specified three-dimensional space. | Why should their sum vanish? The integer interval calculation (`phase9/modular/enclosure.md`) and the sign guarantee for $5\le n\le10000$ alone cannot establish the result for the infinite range. |

See [NEXT.md](NEXT.md) for the next steps. Falling outside the scope of a nonexistence theorem provides no evidence that an approach will succeed.
