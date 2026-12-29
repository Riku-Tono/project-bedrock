# BEDROCK notation, paths, and normalizations

[日本語](NOTATION.ja.md) · [Research guide](README.md) · [Claim status](STATUS.md) · [Obstructions](OBSTRUCTIONS.md) · [Starting points for Phase X](NEXT.md)

> **Manuscripts and verification scripts.** Extract the [English ZIP](../zip/BEDROCK-PhaseIX.5-English.zip) into `handoff/`. All paths in the text are relative to `handoff/bedrock/`. For example, `phase9/cone.md` is at `handoff/bedrock/phase9/cone.md`. See the [extraction and verification instructions](README.md#reproduce).

If you start with Phase IX, follow [§4 on the real interval](#interval), [§5 on the connection determinant](#connection), [§6 on the auxiliary series](#series), and [§7 on monodromy](#loops) in order. [Section 8](#symbols) lists symbols with several meanings. This guide uses the subscripts $\mathrm{kin},\mathrm{CY},\mathrm{per},\mathrm{F}$ and the variables $\tilde x,\tilde y,\tilde z$ to distinguish symbols that the manuscripts reuse. A question mark over an equals sign marks an open problem.

| Variable and phases | Path and endpoints | Quantity to evaluate |
|---|---|---|
| $z_{\rm CY}=1/t_{\rm kin}$ in II–V | $0^-\to-1/7$ along the negative real axis | The coordinates $x(-7),y(-7)$ fixed by the physical boundary conditions |
| Squared mass $M$ in V | Along the line $t_{\rm kin}=M-8$ with $M=0\to1$ | The two sign choices $F_\pm(1)$ for the four-step walk |
| $r,x,z$ in VI–VIII | A quarter circuit with $r:2\to7-4\sqrt2,\ x:0\to\lambda,\ z:1\to0$ | Two integrals with respect to the same measure |
| Auxiliary variable $q$ in VIII–IX | Continue the holomorphic germ at the origin along the real axis, $0\to1$ | Match solutions from both endpoints at the midpoint to evaluate $\mathscr R(1)=E$ |

**The physical point $z_{\rm CY}=-1/7$, the interval endpoint $z=1$, and the series argument $q=1$ refer to different points.** In particular, at $q=1$ the left and right columns of the determinant meet at $x=\lambda/2$.

## 1. Periods and the physical solution in Phases I–III

**The sunrise integral in Phase I.** Read Phase I §2.1 (`BEDROCK_Claude_report.md`) together with the correction in Phase II §8 (`BEDROCK_PhaseII_BANANA_report.md`). For the equal-mass two-loop integral at $u=p^2/m^2>9$, label the roots of the quartic discriminant $D$ in the Feynman parameter by $r_0<r_1<r_2<r_3$. Take positive square roots in $A=2\int_{r_1}^{r_2}dx/\sqrt D$ and $B=2\int_{r_0}^{r_1}dx/\sqrt{|D|}$. The report uses the normalization $\Im I=\pi A$. The real period $A$ and the imaginary period $iB$ give the Fourier variable $e^{-2\pi B/A}$. The later four-loop basis and the labels A and B for the research questions are independent of this notation.

**The banana integral from Phase II onward.** We follow Phase II §§1–3 (`BEDROCK_PhaseII_BANANA_report.md`) and the discussion of the Frobenius basis in §§1–4 of `x_research/primitive.md`. For the equal-mass four-loop integral in two spacetime dimensions, set $t_{\rm kin}=u=p^2/m^2,\ z_{\rm CY}=\phi=1/t_{\rm kin},\ s_{\rm XW}=-t_{\rm kin}$. The integration measure per loop is $d^2k/\pi$. With the measure $d^2k/(2\pi)^2$ the normalization becomes $I_{\rm phys}=I/(4\pi)^4$. For $t=t_{\rm kin}<0$ we have

$$
I(t)=16\int_0^\infty v J_0(\sqrt{-t}\,v)K_0(v)^5\,dv,\qquad
G_{\rm phys}=tI(t),\qquad L_{34}G_{\rm phys}=-120.
$$

In this calculation alone, set $z=z_{\rm CY}$ and $\theta=z\partial_z$. Products in the fourth-order operator AESZ 34 act from right to left.

$$
\begin{aligned}
L_{34}&=\theta^2\Delta\theta^2+\theta R\theta+V,\\
\Delta&=(1-z)(1-9z)(1-25z),\\
R&=-28z+544z^2-900z^3,\qquad V=-5z+285z^2-900z^3 .
\end{aligned}
$$

Define $H=e^{\epsilon\ell}\sum_{n\ge0}c_n(\epsilon)z^n$ by $c_0=1,\ L_{34}H=\epsilon^4e^{\epsilon\ell}$. Set $\varpi_j=\partial_\epsilon^j H\vert_0=j!Y_j$. On the negative real axis, use $\ell=\log(-z)$. **A prime marks the branch** and distinguishes this basis from the usual one built with $\log z$. Continuing via $t+i0$ above the threshold $25$ gives $\log(-z)=\log z+i\pi$. At the two algebraically conjugate points $z_\pm=33\pm8\sqrt{17}$ we have $t=z_\mp$. The path in §4 of `x_research/primitive.md` approaches $z_+$ through the upper half of the $z$-plane.

$$
h=2\pi i,\quad
b'=\left(\varpi'_0,\frac{\varpi'_1}h,\frac{\varpi'_2}{h^2},
\frac{\varpi'_3-4\zeta(3)\varpi'_0}{h^3}\right)^{\mathsf T},
\qquad
\frac{\theta^kG_{\rm phys}}{\pi^4}=(\theta^kb')^{\mathsf T}r'\quad(0\le k\le3).
$$

The value and the first three derivatives determine $r'$. As $z\to0^-$ the physical boundary condition is $G_{\rm phys}=-5\ell^4+80\zeta(3)\ell+o(1)$. In the finite part $P_j=\operatorname{FP}\int_0^{-1/7}\varpi'_j(z)\,dz/z$, take the primitive of $z^0\ell^k$ to be $\ell^{k+1}/(k+1)$ with zero additive constant. The remaining vector of integration constants in $r'$ is $(0,160i\zeta(3)/\pi^3,0,0)^{\mathsf T}$.

In Phase II §3.2 (`BEDROCK_PhaseII_BANANA_report.md`), the decomposition $tI/\pi^4=xp_r+(q+iy)p_i$ uses $q$ for a rational coefficient associated with the cut. It vanishes at $t=-7$. At $t=-7$, Phase V §3 (`BEDROCK_PhaseV_report.md`) gives $p_r=b_0',\ p_i=b_1'$ (the latter purely imaginary) and the period ratios $\mu_{\rm per}=b_2'/b_0'=-1/6,\ \lambda_{\rm per}=b_3'/b_1'=-1/5$. In Phase III, $P_i$ is the absolute value of the imaginary period. Apply the ratios only to the endpoint values. They do not carry over to derivatives of the periods.

$$
\begin{aligned}
x(-7)&=\Re(r'_0+\mu_{\rm per}r'_2),&
X_{\rm CY}&=\frac{20}{\pi^4}(P_3-4\zeta(3)P_0+2\pi^2P_1),\\
y_{\rm banana}(-7)&=\Im(r'_1+\lambda_{\rm per}r'_3),&
Y_{\rm CY}&=\frac{8}{\pi^3}(20\zeta(3)-15P_2-4\pi^2P_0).
\end{aligned}
$$

| Research question | Part A | Part B |
|---|---|---|
| III §§0–4 (`BEDROCK_PhaseIII_report.md`) | $x(-7)=X_{\rm CY}$ | $X_{\rm CY}\overset?=-(1416+5H_{14})/42$ |
| IV §§3–4 (`BEDROCK_PhaseIV_report.md`), V §§1–3 (`BEDROCK_PhaseV_report.md`) | $y_{\rm banana}(-7)=Y_{\rm CY}$ | $Y_{\rm CY}\overset?=Y_{14}=14112L(f_{14},4)/\pi^5$ |

The real integral $H_{14}$ in Phase III (`x_research/formulas.md`) folds the imaginary axis at $i/\sqrt{14}$ and includes the finite term $2700/7$. The complex integral $W=\sum C_{de}V_{de}$ (`x_research/rational.md`) runs along $3/14+iv$. Claim M1 in Phase IV concerns two modular quantities, the first moment $D_1$ along the imaginary axis (`y_research/D1.md`) and $\Im W$ along the complex path (`y_research/ImW.md`).

## 2. Physical and arithmetic coordinates in Phases IV–V

Define $m(A)=\int_{[0,1]^k}\log|A(e^{2\pi i\theta_1},\ldots,e^{2\pi i\theta_k})|\,d^k\theta$. The independent complex numbers $\tilde x,\tilde y,\tilde z$ on the unit circle correspond to $x,y,z$ in the manuscripts. The variable $S_j=|\sum_{i=1}^j x_i|^2$ is the **squared length** of the sum of independent unit steps with uniformly distributed directions. In Phase V §§1–2 (`BEDROCK_PhaseV_report.md`) we have

$$
\begin{aligned}
P&=7+\left(\sum_{i=1}^5x_i\right)\left(\sum_{i=1}^5x_i^{-1}\right),&
m(P)&=\mathbb E\log(7+S_5),\\
Q&=9-(1+\tilde x+\tilde y)(1+\tilde x^{-1}+\tilde y^{-1})+\tilde z,&
m(Q)&=\mathbb E\log\max(1,9-S_3),\\
\mathcal M&=7m(P)-5m(Q),&
Y_{\rm CY}&=16\mathcal M/\pi .
\end{aligned}
$$

A common rotation lets us set $x_5=1$. In Phase IV §4.2, $m_7=-P_0=m(P)$. The symbol $\mathcal J$ in that section denotes the Bessel integral related to the Phase V constant by $J_{\ast}=\sqrt7\,\mathcal J_{\rm IV}$. From Phase VI onward, $\mathcal J$ denotes the value of the closed-cycle integral defined in §3.

**The fixed line.** In the Phase V analysis of the two signs (§§1–2 of `phase5/split.md`), $M$ is the square of the fifth mass and $P_{\rm kin}=8-M=-t_{\rm kin}$. To match a cited reference, §2 uses $t=-1/P_{\rm kin}$ for our $z_{\rm CY}$. With $S=S_4$, define

$$
\begin{aligned}
D_M(s)&=(s+8)^2-4Ms,\qquad
h_M(s)=\log\frac{s+8+\sqrt{D_M(s)}}{16},\\
F_\pm(M)&=\log8+\mathbb E[(1\pm8/S)h_M(S)],\qquad C_\pm=F_\pm(0).
\end{aligned}
$$

For $0\le M<8$ use the positive square root. At $S=0$ take the continuous limit. The reduction to three steps (`phase5/modular/three_step.md`) gives $F_-(1)=m(Q),\ F_+(1)=2m(P)-m(Q)$. Thus $2\mathcal M=7F_+(1)-3F_-(1)$. To recover the functions after applying $M\partial_M$, retain the integration constants $C_\pm$.

**Arithmetic coordinates.** Phase IV §4.3 (`BEDROCK_PhaseIV_report.md`) and the Phase VIII arithmetic analysis (§2 of `phase8_claude/pairing.md`) use $\nu=\Im r'$ and give $m(P)=-\pi\nu_3/160,\ m(Q)=-\pi(2\nu_1+\nu_3)/160$. On the imaginary part of $U_h$, the direction $(0,1,0,-2)$ lies in the kernel of the linear functional $2\nu_1+\nu_3$. On the $E_h$ direction $(0,1/5,0,1)$, the same functional takes the value $7/5$. Hence $y_E=(5/7)(2\nu_1+\nu_3)$. Here $E_h$ is a period subspace, while $E$ in Phase IX is a scalar. Interpreting these coordinate calculations as statements about cycles requires assumptions on the rational basis and the intersection form. See the Phase VIII arithmetic analysis (§7 of `phase8_claude/README.md`).

## 3. The closed cycle, logarithm branches, and modular normalization in Phase VI

Set $q_{\rm F}=e^{2\pi i\tau},\ \eta_d=\eta(d\tau)$. The weight-2 form $g=f_2=\eta_1\eta_2\eta_7\eta_{14}$ has label 14.2.a.a, and the weight-4 form $f_{14}$ has label 14.4.a.a. Both use $a_1=1$ and the analytic continuation of $L(f,s)=\sum a_n n^{-s}$. The prime in $L'$ denotes differentiation with respect to $s$. The Phase VI coordinates (`phase6/boundary.md`) and orientation (§§1–3 of `phase6/path_comparison.md`) give

$$
\begin{aligned}
\mathcal C&=\partial\{|1+\tilde x+\tilde y|^2\le8\},&
v&=-\tilde x/(1+\tilde x+\tilde y),\quad w=\tilde y,\\
r&=w+w^{-1}=7+8v+v^{-1},&
f_{14}&=g^2(r-4),\\
\omega&=2\pi i g\,d\tau=\frac{dv}{v(w^{-1}-w)},&
\tau(s)&=\frac{4+\sqrt2(\tanh s+i\operatorname{sech}s)}{14}.
\end{aligned}
$$

The boundary orientation induced by $d\arg\tilde x\wedge d\arg\tilde y$ corresponds to increasing $s$. With $\ell=\operatorname{arsinh}1$, one circuit has length $4\ell$. In the Phase VI parametrization $\tau(t)$ we have relabeled $t$ as $s$. In this orientation, $\omega<0$. The involution $W_2$ shifts the parameter by half a circuit, and $W_7$ reverses orientation. Each circuit traverses the $r$-interval four times. The positive imaginary axis $0\to i\infty$ is an open path between cusps.

In the discussion of the closed geodesic (§§2–4 of `phase6/periods/axis.md`), set $u=(\eta_7\eta_{14}/(\eta_1\eta_2))^4$ and construct $L_w,L_v,L_u$ from holomorphic logarithms of the infinite products. On the circle these branches satisfy

$$
L_w=i\operatorname{Arg}w,\qquad \pi/2<\Im L_v<3\pi/2,\qquad
L_u=\log u+2\pi i,\quad u>0.
$$

Keep $L_v$ on its continuous branch throughout the path, without resetting it to the principal value. Set $H(\tau)=14\tau^2-8\tau+1$ and $B_w=L_w/4,\ B_u=(L_u+2\log7-2\pi i)/4$. In the order $d=(1,2,7,14)$, take $\alpha_w=(1,-1,-1,1),\ \alpha_u=(-1,-1,1,1)$ and define $G_j=\sum_{d\mid14}\alpha_{j,d}d^2E_4(d\tau)$, where $E_4$ has constant term 1. The Phase VI geodesic calculation (§1 of `phase6/geodesic.md`) and Mellin normalization (`phase6/modular_kernel.md`) yield

$$
\begin{aligned}
J_j&=\Re\int_{\mathcal C}H B_jG_j\,d\tau,\qquad
\mathcal J=2J_w+J_u+\frac{96}{5}\log7=\frac{192}{5}L'(f_{14},0),\\
L'(f_{14},0)&=\frac{147}{2\pi^4}L(f_{14},4)=196\int_0^\infty s^3f_{14}(is)\,ds .
\end{aligned}
$$

This normalization gives $R_4=\mathcal M/L'(f_{14},0)=(192/5)\mathcal M/\mathcal J$. The conjecture $R_4\overset?=12$ is equivalent to part B as formulated from Phase IV onward.

<a id="interval"></a>

## 4. The common real interval in Phases VI–VIII

In the Phase VI projection (§§2–4 of `phase6/weight_projection.md`), for each squared length $s$ of the three-step walk, set $a_s=s-1-2\sqrt s,\ b_s=s-1+2\sqrt s,\ c_s=\min(2,b_s),\ d_s=\max(2,b_s)$ and change variables using $r_s(z)=a_s+(c_s-a_s)z,\ W_s=\sqrt{(r_s+2)(d_s-r_s)}$. At the boundary $s=8$ this gives

$$
\begin{aligned}
\alpha&=7-4\sqrt2,\quad \beta=7+4\sqrt2,\quad
\lambda=2-\alpha=4\sqrt2-5,\quad m_*=\lambda/2,\\
r&=r_8(z)=\alpha+\lambda z,\quad x=2-r=\lambda(1-z),\\
W(x)&=W_8(z)=\sqrt{(4-x)(\beta-2+x)},\\
D(x)&=x(4-x)(7-10x-x^2)=x(\lambda-x)W(x)^2,\\
t(x)&=T(2-x),\qquad T(r)=iH(\tau)g(\tau)>0 .
\end{aligned}
$$

Both $W,\sqrt D$ are positive on $0<x<\lambda$. On the quarter circuit with increasing $x$, we have $\omega=-dx/\sqrt D$. Reverse the integration limits when transferring the positive measure between the intervals.

$$
d\nu=\frac{dz}{\pi\sqrt{z(1-z)}}\quad(0<z<1),\qquad
d\mu=\frac{2t(x)\,dx}{\pi\sqrt D}\quad(0<x<\lambda).
$$

**Physical kernel.** In Phase VI, $B_M(z)$ has a logarithmic singularity at $z=0$. Phase VII (§§1–2 of `phase7/regular.md`) replaces it by the regular kernel $H_M$ with the same mean.

$$
H_M(z)=2\log8+
\mathbb E\left[(1+20/S)\log\frac{(S+8)^2-4zS}{64}\right],\qquad S=S_4 .
$$

Continue the real logarithm to select the branch on $|z|<8$. In terms of the kernels in the Phase VIII cusp calculation (§1 of `phase8/domb/cusp.md`) with weight $1+b/S$, we have $H_M=2H_{20}$ and $C_\pm=H_{\pm8}(0)$. In $H_M$ the subscript $M$ labels the physical side in this section. The Phase VII inversion circle (§§1–2 of `phase7/domb/arc.md`) uses $z$ in the form $u=4(1-\cos\theta)$. The point $X=8e^{i\theta}$ runs along the upper arc from $8$ to $6+2i\sqrt7$. Inversion by $64/X$ gives the conjugate lower arc.

**Modular kernel.** The Phase VII discussion of exterior paths (§§3–4 of `phase7/pf14/pf14.md`) calls two functions $W,U$. Following the Phase VIII system (§2 of `phase8/system.md`), we denote them by $W_0,U_0$. With $a=w^{-1}-w,\ b=v^{-1}-8v$, we have

$$
\begin{aligned}
W_0(x)&=-\frac{\log w}{a}=\frac{\arccos(1-x/2)}{\sqrt{x(4-x)}},&
U_0(x)&=\frac{\log(49u)}{ab},\\
x(4-x)W_0'+(2-x)W_0&=1,&
DU_0'+D'U_0/2&=1-3x,\\
N(x)&=63-26x-25x^2,&
K_*&=-24x(28+5x-3x^2)W_0+60DU_0,\\
K(2-x)&=K_*+\frac{24}5N\log7,&
J_*(z)&=\frac{t(x)K(2-x)}{W(x)} .
\end{aligned}
$$

The analytic limits at the endpoint give $W_0(0)=1/2,\ U_0(0)=1/14$. The two exterior integrals for $U_0$ run in the directions $-\infty\to-2$ and $\beta\to+\infty$ with respective coefficients $1,-2$. The symbol $J_{\ast}$ here has a different meaning from the Bessel constant in Phase V.

**The two measures.** The Phase VII connection formula (§1 of `phase7/connection.md`) gives the following representations.

$$
\begin{aligned}
F_M(x)&=\frac{W(x)}{2t(x)}H_M(1-x/\lambda),&
F_J(x)&=K(2-x),\\
\mathcal M&=\int_0^1 B_M\,d\nu=\int_0^1 H_M\,d\nu=\int_0^\lambda F_M\,d\mu,&
\mathcal J&=2\int_0^1 J_*\,d\nu=\int_0^\lambda F_J\,d\mu .
\end{aligned}
$$

Here $d\nu$ is a probability measure, and the normalization of $d\mu$ is $\int N\,d\mu=4$. The Phase VI coefficient criterion (§3 of `phase6/factor12.md`) uses $D(z)$ for our $J_{\ast}(z)$. In the Phase VII average over three sides (§1 of `phase7/trace.md`), the three values $r_i$ correspond to the three sides. After the change of variable to $p=\sum_{i<j}r_ir_j\in[33/4,32\sqrt2-37]$, the average of the three branches of $\Phi=WH_M-\tfrac58tK$ is denoted by $\Psi(p)$.

<a id="connection"></a>

## 5. Differential operators and connection coefficients in Phases VII–VIII

**Homogeneous systems.** Compare the physical and modular systems in §§1–3 of `phase8/system.md`. On the physical side, put $\Delta_H=z(8-z)(9-z)$. The equation is $16\Delta_H y_{zz}+8(\Delta_H)_z y_z+(z-7)y=0$. Choose the branches of the two solutions $f,g$ so that $f,g/\sqrt z$ are holomorphic at $z=0$ and both take the value 1 there. Here $g$ is a Heun solution. Setting $k=\mathbb E(8+S)^{-1},\ l=1/(1536\pi^2k)$ gives

$$
\partial_z H_M=-7\sqrt{\frac8{8-z}}(kf^2-lg^2)-\frac{3fg}{4\pi\sqrt{3z}},
\qquad H_M(0)=(7C_+-3C_-)/2 .
$$

On the modular side put $\partial=\partial_x,\ V=x^2/2+x-2$. Primes below denote derivatives with respect to $x$.

$$
L=D\partial^3+\tfrac32D'\partial^2+(\tfrac12D''+2V)\partial+V',
\quad Lt=0,\qquad
\mathcal A P=\sqrt D\,L(\sqrt D\,P).
$$

Here $P$ is the unknown function. For the positive endpoint values of $t$ and its slopes, see the Phase VIII calculation of CM values (equation (1) in `phase8/modular/cm.md`). The conserved quantity satisfies $D(2tt''-t'^2)+D'tt'+2Vt^2=-2/\pi^2$. In transformation (10) from Phase VII (`phase7/pf14/pf14.md`), shift the origin of the geodesic parameter to $x=0$ and take $s\in[0,\ell]$. With dots denoting derivatives with respect to this parameter, we obtain

$$
h=\pi t/\sqrt2,\quad \dot x=h\sqrt D,\quad
Z=\frac{\dot x}{h^2}P,\qquad
(\partial_s^3-\partial_s)Z=h^2\mathcal A P .
$$

In the Phase VIII discussion of adjoints (§1 of `phase8/adjoint.md`), $q=\dot x/h^2$ is the transformation factor. Sections 2–4 distinguish the formal adjoint with respect to $dx$ from the operator adjoint in $L^2(dx/\sqrt D)$ with endpoint conditions imposed.

**Left and right columns.** The Phase VII connection formulas (1)–(2) in `phase7/connection.md` and the Phase VIII adjoint formulas (2)–(3) in `phase8/adjoint.md` specify the solutions analytic at each endpoint $e=0,\lambda$ by

$$
\mathcal A h_e=0,\quad h_e(e)=1,\qquad
\mathcal A P_e[U]=U,\quad \left.P_e[U]\right|_{x=e}=0
$$

Write $j_xY=(Y,Y',Y'')^{\mathsf T}$ and $j=j_{m_{\ast}}$. The midpoint $m$ of the manuscripts appears here as $m_{\ast}$ to distinguish it from the Mahler measure $m(\cdot)$. Form the third column by subtracting the right column from the left.

$$
\begin{aligned}
\delta(U)&=\det[jh_0,\ jh_\lambda,\ jP_0[U]-jP_\lambda[U]],\\
c_m&=\frac{D'(0)D'(\lambda)}{4D(m_*)^3}<0,\qquad
\delta(U)=\frac{c_m\pi^2}{2\sqrt2}\int_0^\lambda U\,d\mu,\\
\delta(N)&=\sqrt2\,\pi^2 c_m,\qquad
\kappa(U)=\delta(U)/\delta(N)=\tfrac14\int_0^\lambda U\,d\mu .
\end{aligned}
$$

The homogeneous solution $h_e$ is normalized at the endpoint. The function $h=\pi t/\sqrt2$ plays a separate role. For an input $U$ that is real analytic on a neighborhood of the closed interval, $\delta(U)=0$ holds if and only if $\mathcal AP=U$ has a solution analytic at both endpoints. The Phase VIII initial constants (equations (2)–(3) in `phase8/constants.md`) give the coefficient of $\sqrt{\lambda-x}$ in the solution analytic at the left and finite at the right as $2\delta(U)/(c_m|D'(\lambda)|^{3/2}h(\lambda))$.

**Monodromy of the primitives.** In the Phase VIII extension (§§1, 3, and 6 of `phase8/extension.md`), set $\eta=2\arccos\sqrt z,\ d\eta=dx/\sqrt{x(\lambda-x)}=-dz/\sqrt{z(1-z)}$ and $\omega_M=H_M\,d\eta,\ \omega_J=tK\,dx/\sqrt D$. The periods along $x=0\to\lambda$ are $(\pi\mathcal M,\pi\mathcal J/2)$. The two reflections at $z=1,0$ use the original pair of endpoints. The commutator in the proof that no primitive exists in the specified class uses the pair $z=1,8$.

<a id="series"></a>

## 6. Auxiliary series and the discrepancy in Phases VIII–IX

From here on, $q$ is the auxiliary variable in the Phase VIII construction of algebraic coefficients (§§1–3 of `phase8/algebraic.md`). We assume no change of variables relating it to $q_{\rm F}$. We normalize the germs at the origin as follows.

**Physical side.** Let $Z$ be independent of $S=S_4$ and have distribution $d\nu$. Set $\rho=4/5,\ A=(320-(S+8)^2+4SZ)/320$.

$$
\begin{aligned}
P_2(q)&=36\arcsin^2(\sqrt q/2)=18\sum_{n\ge1}\frac{q^n}{n^2\binom{2n}n},\\
M_*(q)&=\sum_{n\ge1}d_nq^n,\qquad
d_n=\frac1n\left(\frac6{8^n}-\frac{12}{2^n}+
\mathbb E[(1+20/S)(\rho^n-A^n)]\right).
\end{aligned}
$$

Use the positive principal value of the inverse sine for $0<q\le1$. Then $P_2(1)=\pi^2,\ M_{\ast}(1)=\mathcal M-6\log7$. Form the difference before dividing by $S$. The numbers $d_n$ are the coefficients of $M_{\ast}$. The function $d(q)$ below is a separate object.

**Modular side.** Set $J_e(q)Y=(j_xY)\vert_{x=e+(m_{\ast}-e)q}$, taking derivatives with respect to $x$ before substitution. At the right endpoint, split the solution of the first-order equation for $W_0$ into a particular solution with initial value 0 and a multiple of the homogeneous solution with initial value 1. Use the particular solution and the usual $U_0$ to form the version of $K_{\ast}$ denoted by $K_{\lambda,0}$. Write $K_{\lambda,1}$ for the contribution of the normalized homogeneous solution alone. The actual right endpoint values are $w(1)=W_0(\lambda)=\arccos(1-\lambda/2)/\sqrt{\lambda(4-\lambda)}$ and $U_0(\lambda)=2(1-3\lambda)/D'(\lambda)$.

$$
\begin{aligned}
w(q)&=W_0(\lambda q)=\sum_{n\ge0}w_n(\lambda q)^n,\quad
w_0=1/2,\quad w_n=\frac{n}{4n+2}w_{n-1},\\
V(q)&=J_0(q)P_0[K_*]-J_\lambda(q)P_\lambda[K_{\lambda,0}]
-w(q)J_\lambda(q)P_\lambda[K_{\lambda,1}],\\
d(q)&=\det[J_0(q)h_0,\ J_\lambda(q)h_\lambda,\ V(q)],\qquad d(1)=\delta(K_*).
\end{aligned}
$$

Here $V(q)$ is a column vector, whereas $V(x)$ in §5 is a polynomial. Keep $w(q)$ outside the derivatives with respect to $x$. Using $w(1)$ at every order would give a different column. The Phase IX coupled recurrences A3–A4 (`phase9/holonomic.md`) multiply successive rows by $1,q,q^2$, so their direct output is $\widetilde d=q^3d$. Shift the coefficient indices by three places when reading the result.

**Discrepancy and partial sums.** Phase IX §§1 and 4 (`phase9/README.md`) and the singularity analysis (§1 of `phase9/singularity.md`) use the following conventions.

$$
\begin{aligned}
C_R&=C_0=4\sqrt2\,c_m<0,\qquad
\mathscr R(q)=C_R P_2(q)M_*(q)-5d(q),\qquad G(q)=\frac{\mathscr R(q)}{1-q},\\
r_n&=[q^n]\mathscr R,\quad a_n=-r_n,\quad
s_n=[q^n]G=\sum_{k=0}^n r_k,\quad s_{-1}=0,\\
E&=\mathscr R(1)=16\delta(F_M)-5\delta(F_J)
=4\sqrt2\pi^2 c_m\left(\mathcal M-\tfrac5{16}\mathcal J\right).
\end{aligned}
$$

The functions $P_2,M_{\ast},d$ are holomorphic on $|q|<4,\ |q|<5/4,\ |q|<2$, respectively. The correction $-6\log7$ cancels by virtue of $K_{\ast}=F_J-(24/5)N\log7$ and the value of $\delta(N)$ in the formula for $E$. The tail satisfies $s_n-E=\sum_{j\ge1}a_{n+j}$. On the branch from the origin, $G=E/(1-q)-\mathscr R'(1)+O(q-1)$, so **the residue in the usual convention is $-E$**. The equality $E=0$ remains unproved.

<a id="loops"></a>

## 7. Monodromy and indices in Phase IX

The singularity analysis (§§1–3 of `phase9/singularity.md`) uses a base point $0<q_{\ast}<1$. The operator $\gamma_j$ acts by analytic continuation toward **the point $q=j$**, once counterclockwise around a small circle there, and back along the reverse path. Make small detours around intervening singularities. Products act from right to left, and $1$ is the identity operator. For $\phi=\arcsin(\sqrt q/2)$ we have $\gamma_0\phi=-\phi,\ \gamma_4\phi=\pi-\phi$, and $(\gamma_2-1)M_{\ast}=24\pi i$.

$$
(\gamma_2-1)(1+\gamma_0)(\gamma_4-1)G
=\frac{1728C_R\pi^3i}{1-q}.
$$

In the third-difference calculation (§§1–5 of `phase9/geometry/monodromy.md`), $\gamma$ denotes a loop around $5/4$. In $\gamma^j$ the **exponent $j$ counts turns**. That manuscript uses $\mathscr S$ for $G$.

$$
(\gamma-1)^3 M_*=60\pi i,\qquad
(\gamma-1)^3 G=\frac{60\pi i C_RP_2(q)}{1-q}.
$$

Describe the return path in the plane of $h=1/(\rho q)-1$. After circling $h=0$, the path in §4 of the same manuscript passes below the interval $[9/64,1/4]$ where roots collide and returns to $h>1/4$. Passing above it reverses the sign of the logarithmic coefficient. The claims about logarithmic branching and a nonzero pole coefficient for $\gamma^jG$ apply only to this specified path with $j\ne0$.

For the Fricke projection (§§1 and 4–5 of `phase9/domb/fricke.md`), we write the manuscript's $d=320/q-256$ as $d_{\rm aux}=256h$ to avoid ambiguity. The points $q=1,5/4$ correspond to $d_{\rm aux}=64,0$, respectively. The paths $\gamma_\pm$ pass above and below $[36,64]$, respectively, and both circle $d_{\rm aux}=0$ once in the positive direction. The subscripts distinguish the two paths.

$$
\begin{aligned}
\Delta_\pm&=\gamma_\pm+\gamma_\pm^{-1}-2,\quad
\mathfrak D=(\Delta_++\Delta_-)/2,\quad
\mathfrak E=\gamma_0^2+\gamma_0^{-2}-2,\quad
\Pi=\mathfrak E\mathfrak D/72,\\
(\Pi\mathscr R)(1)&=16\delta(F_M),\qquad
((1-\Pi)\mathscr R)(1)=-5\delta(F_J).
\end{aligned}
$$

Section 5 of the same manuscript proves that $\Pi$ is a projection on the span of the three germs $u,v,w$. Separating the two terms leaves open whether their sum vanishes. The oriented projection $\Pi_\varepsilon$ of Phase VII acts on different objects.

<a id="symbols"></a>

## 8. Symbols shared by different manuscripts

| Symbol | Meaning in each source |
|---|---|
| $\theta$ | Phase III (`x_research/primitive.md`) uses $z_{\rm CY}\partial_{z_{\rm CY}}$, Phase V (`phase5/split.md`) uses $M\partial_M$, modular expansions use $q_{\rm F}\partial_{q_{\rm F}}$, and Phase IX (`phase9/holonomic.md`) uses $q\partial_q$. |
| $D,D_j$ | The quartic discriminant in I, the list of divisors in VI, and the polynomial $D(x)$ from VII onward are distinct. In IV, $D_1$ is a modular moment. In the Phase V involution (`phase5/involution/periods.md`), $D_j$ denotes Bessel integrals. In the Phase VI geodesic calculation (equation (4) in `phase6/geodesic.md`), $D_j$ denotes forms of level 196. In Phase IX A1 (`phase9/holonomic.md`), $D_j=\mathbb E S_4^j$ gives the Domb numbers. |
| $\lambda,\mu$ | Phases IV–V use the period ratios $\lambda_{\rm per},\mu_{\rm per}$. Phase VII uses the real interval length $\lambda$ and the measure $\mu$. The Phase VII regulator calculation (`phase7/regulator/Q.md`) uses $\lambda=(3+i\sqrt7)/4$. |
| $P_2$ | In IV, $P_2$ is a finite-part period. In VIII–IX, $P_2(q)$ is a multiple of the squared inverse sine. |
| $q$ | This is a rational coordinate in §1, a Fourier variable in §3, a transformation factor in §5, and an auxiliary variable in §6. Setting $q=1$ in §6 does not evaluate a modular form at a cusp. |
| $\mathcal J,J_{\ast}$ | In the Phase VIII arithmetic analysis (§3(a) of `phase8_claude/bridge.md`), $\mathcal J$ on the left is the Phase IV Bessel integral, equal to $J_{\ast}/\sqrt7$ in the notation of Phase V. The right side of the same equation uses the Phase VI normalization of the closed cycle. In VII, $J_{\ast}(z)$ is the kernel on the common interval. |
| $C_0$ | In the Phase III basis with real logarithms (§3 of `x_research/primitive.md`), this is a vector of integration constants. In Phase IX monodromy (§1 of `phase9/singularity.md`), it is the negative real number $4\sqrt2\,c_m$. |
| $G$ | In II–IV this means $tI$. In VII (`phase7/connection.md`) and VIII (`phase8/system.md`) it denotes a primitive. The four-step analysis (`phase8/domb/cusp.md`) uses $G(r)=\mathbb E(r+S)^{-1}$. In IX it is the generating function of the partial sums. |
| $B_M$ | In VI, $B_M(z)$ is an integral kernel. In VIII, $B_M$ (`phase8/system.md`) is the coefficient matrix of the physical differential system. |
| $\delta,d,E$ | In VII–IX, $\delta(U)$ is the connection determinant. In Phase IX A1 (`phase9/holonomic.md`), $\delta$ denotes $d_{\rm aux}$. In the third-difference calculation (§4 of `phase9/geometry/monodromy.md`), $\delta$ denotes $8h-2$. The function $d(q)$ is a determinant. In the Phase VIII system (§2 of `phase8/system.md`), $E=x(4-x)$ has a different meaning from the Phase IX discrepancy $E$. |
| $r_0,a_n$ | In the Phase VIII construction of algebraic coefficients (§1 of `phase8/algebraic.md`), $r_0=4/5$ is our $\rho$. For the constant term $r_0=\mathscr R(0)$ of the discrepancy series, see §3 of the same manuscript. In V, $a_n$ (`phase5/split.md`) means $[M^n]A(M)$. In IX it means $-r_n$. |
| $b_n,C,E_n$ | The Phase IX determinant bound (`phase9/modular/bound.md`) uses $b_n=[q^n]d(q)$. The coefficient comparison (`phase9/cone.md`) uses $b_n=5a_n-s_n$, $C=-C_R>0$, and $E_n=s_n-E$. |
| $Q,Z$ | In V, $Q$ is a Laurent polynomial. In the Phase VIII cusp calculation (§1 of `phase8/domb/cusp.md`), $Q$ means $q_{\rm F}\partial_{q_{\rm F}}\log X$ and $Z$ is an eta quotient. In the Phase IX third-difference calculation (§2 of `phase9/geometry/monodromy.md`), the Fourier variable is $Q$, the eta quotient is $Z_6$, and the independent random variable with the arcsine distribution is $Z$. |
