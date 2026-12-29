# BEDROCK 記号・経路・規格化

[English](NOTATION.md) · [研究案内](README.ja.md) ｜ [主張の判定](STATUS.ja.md) ｜ [手法の限界](OBSTRUCTIONS.ja.md) ｜ [第十次の出発点](NEXT.ja.md)

> **原稿と検算コードの開き方**　[公開 ZIP](../zip/BEDROCK-PhaseIX.5-Handoff.zip) を `handoff/` に展開してください。本文中の資料のパスは `handoff/bedrock/` が起点です。たとえば `phase9/cone.md` は `handoff/bedrock/phase9/cone.md` にあります。 [展開と検算の手順](README.ja.md#reproduce)

第九次から読むときは、[§4 実区間](#interval) → [§5 接続行列式](#connection) → [§6 補助級数](#series) → [§7 周回](#loops) の順に参照する。[§8 同名記号の早見表](#symbols) も用意した。以下の添字 $\mathrm{kin},\mathrm{CY},\mathrm{per},\mathrm{F}$ と $\tilde x,\tilde y,\tilde z$ は同名の変数を区別するための本表の表記。等号に疑問符を付けた箇所は未解決である。

| どの変数を動かすか | 経路と端点 | 何を評価するか |
|---|---|---|
| II–V の $z_{\rm CY}=1/t_{\rm kin}$ | 負の実軸上を $0^-\to-1/7$ | 物理境界条件で決まる座標 $x(-7),y(-7)$ |
| V の質量二乗 $M$ | $t_{\rm kin}=M-8$ 上の $M=0\to1$ | 四歩の二つの符号 $F_\pm(1)$ |
| VI–VIII の $r,x,z$ | 四分の一周で $r:2\to7-4\sqrt2,\ x:0\to\lambda,\ z:1\to0$ | 共通の測度に関する二つの積分 |
| VIII–IX の補助変数 $q$ | 原点の正則な芽を実軸上で $0\to1$ | 両端から中点へ接続し、 $\mathscr R(1)=E$ を評価 |

**物理側の $z_{\rm CY}=-1/7$、区間の $z=1$、級数の $q=1$ はそれぞれ別の点を指す。** 特に $q=1$ で行列式の左右の列が出会うのは $x=\lambda/2$ である。

## 1　I–III の周期と物理解

**I のサンライズ。** 第一次 §2.1（`BEDROCK_Claude_report.md`）と第二次 §8 の訂正（`BEDROCK_PhaseII_BANANA_report.md`）を併読する。等質量二ループの $u=p^2/m^2>9$ では、Feynman パラメータの四次判別式 $D$ の根を $r_0<r_1<r_2<r_3$ とする。正の平方根で $A=2\int_{r_1}^{r_2}dx/\sqrt D$、 $B=2\int_{r_0}^{r_1}dx/\sqrt{|D|}$。報告の規格化は $\Im I=\pi A$。実周期 $A$、虚周期 $iB$ に対応する Fourier 変数は $e^{-2\pi B/A}$。後の四ループの基底や A・B の課題名とは独立である。

**II 以降のバナナ。** 第二次 §§1–3（`BEDROCK_PhaseII_BANANA_report.md`）と Frobenius 基底 §§1–4（`x_research/primitive.md`）に従う。時空二次元、等質量四ループで $t_{\rm kin}=u=p^2/m^2,\ z_{\rm CY}=\phi=1/t_{\rm kin},\ s_{\rm XW}=-t_{\rm kin}$。ループごとに $d^2k/\pi$ を使い、 $d^2k/(2\pi)^2$ の場合は $I_{\rm phys}=I/(4\pi)^4$。 $t=t_{\rm kin}<0$ では

$$
I(t)=16\int_0^\infty v J_0(\sqrt{-t}\,v)K_0(v)^5\,dv,\qquad
G_{\rm phys}=tI(t),\qquad L_{34}G_{\rm phys}=-120.
$$

ここだけ $z=z_{\rm CY}$、 $\theta=z\partial_z$。AESZ 34 の四階作用素で積は右からの合成とする。

$$
\begin{aligned}
L_{34}&=\theta^2\Delta\theta^2+\theta R\theta+V,\\
\Delta&=(1-z)(1-9z)(1-25z),\\
R&=-28z+544z^2-900z^3,\qquad V=-5z+285z^2-900z^3 .
\end{aligned}
$$

$H=e^{\epsilon\ell}\sum_{n\ge0}c_n(\epsilon)z^n$ は $c_0=1,\ L_{34}H=\epsilon^4e^{\epsilon\ell}$ で指定する。 $\varpi_j=\partial_\epsilon^j H\vert_0=j!Y_j$。負の実軸では $\ell=\log(-z)$ を使い、**プライムは枝の印**。通常の $\log z$ による基底と区別する。 $t+i0$ で閾値 $25$ の上へ続けると $\log(-z)=\log z+i\pi$。共役二点 $z_\pm=33\pm8\sqrt{17}$ では $t=z_\mp$ であり、同 §4（`x_research/primitive.md`）の $z_+$ への経路は上半 $z$ 平面を通る。

$$
h=2\pi i,\quad
b'=\left(\varpi'_0,\frac{\varpi'_1}h,\frac{\varpi'_2}{h^2},
\frac{\varpi'_3-4\zeta(3)\varpi'_0}{h^3}\right)^{\mathsf T},
\qquad
\frac{\theta^kG_{\rm phys}}{\pi^4}=(\theta^kb')^{\mathsf T}r'\quad(0\le k\le3).
$$

値と三階までの導関数で $r'$ を決める。境界条件は $z\to0^-$ で $G_{\rm phys}=-5\ell^4+80\zeta(3)\ell+o(1)$。有限部分 $P_j=\operatorname{FP}\int_0^{-1/7}\varpi'_j(z)\,dz/z$ は $z^0\ell^k$ の原始関数を $\ell^{k+1}/(k+1)$ とし定数を足さない。 $r'$ に残る積分定数ベクトルは $(0,160i\zeta(3)/\pi^3,0,0)^{\mathsf T}$。

II §3.2（`BEDROCK_PhaseII_BANANA_report.md`）の $tI/\pi^4=xp_r+(q+iy)p_i$ では、 $q$ は切断に関する有理係数で $t=-7$ では零。 $t=-7$ の周期比（V §3）（`BEDROCK_PhaseV_report.md`）は $p_r=b_0',\ p_i=b_1'$（純虚数）、 $\mu_{\rm per}=b_2'/b_0'=-1/6,\ \lambda_{\rm per}=b_3'/b_1'=-1/5$。III の $P_i$ は虚周期の絶対値。比は端点の値に適用し、微分した周期には代入しない。

$$
\begin{aligned}
x(-7)&=\Re(r'_0+\mu_{\rm per}r'_2),&
X_{\rm CY}&=\frac{20}{\pi^4}(P_3-4\zeta(3)P_0+2\pi^2P_1),\\
y_{\rm banana}(-7)&=\Im(r'_1+\lambda_{\rm per}r'_3),&
Y_{\rm CY}&=\frac{8}{\pi^3}(20\zeta(3)-15P_2-4\pi^2P_0).
\end{aligned}
$$

| 課題 | A の意味 | B の意味 |
|---|---|---|
| III §§0–4（`BEDROCK_PhaseIII_report.md`） | $x(-7)=X_{\rm CY}$ | $X_{\rm CY}\overset?=-(1416+5H_{14})/42$ |
| IV §§3–4（`BEDROCK_PhaseIV_report.md`）、V §§1–3（`BEDROCK_PhaseV_report.md`） | $y_{\rm banana}(-7)=Y_{\rm CY}$ | $Y_{\rm CY}\overset?=Y_{14}=14112L(f_{14},4)/\pi^5$ |

III の実積分 $H_{14}$（`x_research/formulas.md`）は虚軸を $i/\sqrt{14}$ で折り返し、有限項 $2700/7$ を含む。複素積分 $W=\sum C_{de}V_{de}$（`x_research/rational.md`）は $3/14+iv$ 上に取る。IV の M1 は虚軸の一次モーメント $D_1$（`y_research/D1.md`）と複素経路の $\Im W$（`y_research/ImW.md`）に関する保型側の主張である。

## 2　IV–V の物理側と算術側の座標

$m(A)=\int_{[0,1]^k}\log|A(e^{2\pi i\theta_1},\ldots,e^{2\pi i\theta_k})|\,d^k\theta$ とする。 $\tilde x,\tilde y,\tilde z$ は原稿の $x,y,z$ を表す独立な単位複素数。 $S_j=|\sum_{i=1}^j x_i|^2$ は独立一様な単位歩の和の**二乗長**である。V §§1–2（`BEDROCK_PhaseV_report.md`）では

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

同時回転で $x_5=1$ としてよい。IV §4.2 の $m_7=-P_0=m(P)$。同節の $\mathcal J$ は Bessel 積分で、V の $J_{\ast}=\sqrt7\,\mathcal J_{\rm IV}$。VI 以降の $\mathcal J$ は §3 で定義する閉路の値である。

**固定直線。** V の二つの符号 §§1–2（`phase5/split.md`）で $M$ は第五の質量二乗、 $P_{\rm kin}=8-M=-t_{\rm kin}$。同稿 §2 で引用先に合わせた $t=-1/P_{\rm kin}$ は $z_{\rm CY}$ に当たる。 $S=S_4$ とし、

$$
\begin{aligned}
D_M(s)&=(s+8)^2-4Ms,\qquad
h_M(s)=\log\frac{s+8+\sqrt{D_M(s)}}{16},\\
F_\pm(M)&=\log8+\mathbb E[(1\pm8/S)h_M(S)],\qquad C_\pm=F_\pm(0).
\end{aligned}
$$

$0\le M<8$ で根は正、 $S=0$ は連続極限。三歩への変換（`phase5/modular/three_step.md`）により $F_-(1)=m(Q),\ F_+(1)=2m(P)-m(Q)$。 $2\mathcal M=7F_+(1)-3F_-(1)$。 $M\partial_M$ で微分して戻すときは $C_\pm$ が必要になる。

**算術側。** IV §4.3（`BEDROCK_PhaseIV_report.md`）と VIII 算術側 §2（`phase8_claude/pairing.md`）の $\nu=\Im r'$ では $m(P)=-\pi\nu_3/160,\ m(Q)=-\pi(2\nu_1+\nu_3)/160$。 $U_h$ の虚部側の方向 $(0,1,0,-2)$ を $2\nu_1+\nu_3$ が消し、 $E_h$ 側の $(0,1/5,0,1)$ には $7/5$ を返す。 $y_E=(5/7)(2\nu_1+\nu_3)$。 $E_h$ は周期の部分空間、IX の $E$ は一つの数である。座標計算をサイクルの主張として読む際の有理基底・交叉形式の仮定は VIII 算術側 §7（`phase8_claude/README.md`）参照。

## 3　VI の閉路、対数の枝、保型側の規格化

$q_{\rm F}=e^{2\pi i\tau},\ \eta_d=\eta(d\tau)$。 $g=f_2=\eta_1\eta_2\eta_7\eta_{14}$ は重さ 2 の 14.2.a.a、 $f_{14}$ は重さ 4 の 14.4.a.a。いずれも $a_1=1$、 $L(f,s)=\sum a_n n^{-s}$ の解析接続を用い、 $L'$ は $s$ 微分。VI の座標（`phase6/boundary.md`）と向き §§1–3（`phase6/path_comparison.md`）は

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

$d\arg\tilde x\wedge d\arg\tilde y$ の境界向きに $s$ を増やし、 $\ell=\operatorname{arsinh}1$ として長さ $4\ell$ で一周する。VI の $\tau(t)$ の $t$ をここでは $s$ とした。この向きで $\omega<0$。 $W_2$ は半周移動、 $W_7$ は向きの反転。 $r$ 区間を四度通る。正の虚軸 $0\to i\infty$ はカスプ間の開いた経路である。

閉測地線 §§2–4（`phase6/periods/axis.md`）の $u=(\eta_7\eta_{14}/(\eta_1\eta_2))^4$ と、無限積の正則対数から構成した $L_w,L_v,L_u$ について、円上では

$$
L_w=i\operatorname{Arg}w,\qquad \pi/2<\Im L_v<3\pi/2,\qquad
L_u=\log u+2\pi i,\quad u>0.
$$

$L_v$ を途中で主値に戻さない。 $H(\tau)=14\tau^2-8\tau+1$、 $B_w=L_w/4,\ B_u=(L_u+2\log7-2\pi i)/4$。 $d=(1,2,7,14)$ の順に $\alpha_w=(1,-1,-1,1),\ \alpha_u=(-1,-1,1,1)$ とし、 $G_j=\sum_{d\mid14}\alpha_{j,d}d^2E_4(d\tau)$ で $E_4$ の定数項は 1。VI の測地線 §1（`phase6/geodesic.md`）と Mellin 規格化（`phase6/modular_kernel.md`）では

$$
\begin{aligned}
J_j&=\Re\int_{\mathcal C}H B_jG_j\,d\tau,\qquad
\mathcal J=2J_w+J_u+\frac{96}{5}\log7=\frac{192}{5}L'(f_{14},0),\\
L'(f_{14},0)&=\frac{147}{2\pi^4}L(f_{14},4)=196\int_0^\infty s^3f_{14}(is)\,ds .
\end{aligned}
$$

この規格化で $R_4=\mathcal M/L'(f_{14},0)=(192/5)\mathcal M/\mathcal J$。 $R_4\overset?=12$ が IV 以降の B と同値である。

<a id="interval"></a>

## 4　VI–VIII の共通実区間

VI の射影 §§2–4（`phase6/weight_projection.md`）では三歩の二乗長 $s$ ごとに $a_s=s-1-2\sqrt s,\ b_s=s-1+2\sqrt s,\ c_s=\min(2,b_s),\ d_s=\max(2,b_s)$ とし、 $r_s(z)=a_s+(c_s-a_s)z,\ W_s=\sqrt{(r_s+2)(d_s-r_s)}$ に移す。境界 $s=8$ では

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

$W,\sqrt D$ は $0<x<\lambda$ で正。 $x$ が増える四分の一周では $\omega=-dx/\sqrt D$。区間上の正の測度を移すときは積分限界を反転する。

$$
d\nu=\frac{dz}{\pi\sqrt{z(1-z)}}\quad(0<z<1),\qquad
d\mu=\frac{2t(x)\,dx}{\pi\sqrt D}\quad(0<x<\lambda).
$$

**物理核。** VI の $B_M(z)$ は $z=0$ に対数を持つ。VII の正則代表 §§1–2（`phase7/regular.md`）は平均を保って次の $H_M$ を使う。

$$
H_M(z)=2\log8+
\mathbb E\left[(1+20/S)\log\frac{(S+8)^2-4zS}{64}\right],\qquad S=S_4 .
$$

実対数から $|z|<8$ の枝を選ぶ。VIII のカスプ §1（`phase8/domb/cusp.md`）の重み $1+b/S$ の核では $H_M=2H_{20}$、 $C_\pm=H_{\pm8}(0)$。 $H_M$ の $M$ はこの節では物理側の印。VII の反転円 §§1–2（`phase7/domb/arc.md`）では $z$ を $u=4(1-\cos\theta)$ と書き、 $X=8e^{i\theta}$ が $8$ から $6+2i\sqrt7$ まで上側の弧を進む。反転 $64/X$ は共役な下側の弧を与える。

**保型核。** VII の外部経路 §§3–4（`phase7/pf14/pf14.md`）で関数 $W,U$ と呼ばれる二つを、VIII の系 §2（`phase8/system.md`）に合わせ $W_0,U_0$ と書く。 $a=w^{-1}-w,\ b=v^{-1}-8v$ とし、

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

端点は解析極限で $W_0(0)=1/2,\ U_0(0)=1/14$。 $U_0$ の外部積分は $-\infty\to-2$ と $\beta\to+\infty$ の向きで、係数は順に $1,-2$。この節の $J_{\ast}$ は V の Bessel 定数と区別する。

**二つの測度での対応。** VII の接続 §1（`phase7/connection.md`）で

$$
\begin{aligned}
F_M(x)&=\frac{W(x)}{2t(x)}H_M(1-x/\lambda),&
F_J(x)&=K(2-x),\\
\mathcal M&=\int_0^1 B_M\,d\nu=\int_0^1 H_M\,d\nu=\int_0^\lambda F_M\,d\mu,&
\mathcal J&=2\int_0^1 J_*\,d\nu=\int_0^\lambda F_J\,d\mu .
\end{aligned}
$$

$d\nu$ は確率測度、 $d\mu$ の規格化は $\int N\,d\mu=4$。VI の係数判定 §3（`phase6/factor12.md`）の $D(z)$ はここでの $J_{\ast}(z)$。VII の三辺平均 §1（`phase7/trace.md`）は $r_i$ を三辺に対応する三つの値とし、 $p=\sum_{i<j}r_ir_j\in[33/4,32\sqrt2-37]$ に移して $\Phi=WH_M-\tfrac58tK$ の三枝の平均を $\Psi(p)$ と書く。

<a id="connection"></a>

## 5　VII–VIII の微分作用素と接続係数

**同次系。** 物理側と保型側の系 §§1–3（`phase8/system.md`）を照合する。物理側の $\Delta_H=z(8-z)(9-z)$ に対し $16\Delta_H y_{zz}+8(\Delta_H)_z y_z+(z-7)y=0$。二解 $f,g$ は $f,g/\sqrt z$ が $z=0$ で正則、値 1 となる枝。ここでの $g$ は Heun 解である。 $k=\mathbb E(8+S)^{-1},\ l=1/(1536\pi^2k)$ とすると

$$
\partial_z H_M=-7\sqrt{\frac8{8-z}}(kf^2-lg^2)-\frac{3fg}{4\pi\sqrt{3z}},
\qquad H_M(0)=(7C_+-3C_-)/2 .
$$

保型側は $\partial=\partial_x,\ V=x^2/2+x-2$。以下のプライムは $x$ 微分。

$$
L=D\partial^3+\tfrac32D'\partial^2+(\tfrac12D''+2V)\partial+V',
\quad Lt=0,\qquad
\mathcal A P=\sqrt D\,L(\sqrt D\,P).
$$

$P$ はここでは未知関数。 $t$ の正の端点値と傾きは VIII の CM 値 (1)（`phase8/modular/cm.md`）にあり、保存量は $D(2tt''-t'^2)+D'tt'+2Vt^2=-2/\pi^2$。VII の変換 (10)（`phase7/pf14/pf14.md`）で測地線の原点を $x=0$ へ移し、 $s\in[0,\ell]$ とすると

$$
h=\pi t/\sqrt2,\quad \dot x=h\sqrt D,\quad
Z=\frac{\dot x}{h^2}P,\qquad
(\partial_s^3-\partial_s)Z=h^2\mathcal A P .
$$

VIII の随伴 §1（`phase8/adjoint.md`）の $q=\dot x/h^2$ は変換因子である。同稿 §§2–4 では $dx$ での形式随伴と、端点条件を課した $L^2(dx/\sqrt D)$ での作用素随伴を区別している。

**左右の列。** VII の接続 (1)–(2)（`phase7/connection.md`）と VIII の随伴 (2)–(3)（`phase8/adjoint.md`）では、端 $e=0,\lambda$ ごとにそこで解析的な解を

$$
\mathcal A h_e=0,\quad h_e(e)=1,\qquad
\mathcal A P_e[U]=U,\quad \left.P_e[U]\right|_{x=e}=0
$$

と定める。 $j_xY=(Y,Y',Y'')^{\mathsf T}$、 $j=j_{m_{\ast}}$。原稿の中点 $m$ は $m_{\ast}$ と書き、Mahler 測度 $m(\cdot)$ と区別した。第三列は左から右を引く。

$$
\begin{aligned}
\delta(U)&=\det[jh_0,\ jh_\lambda,\ jP_0[U]-jP_\lambda[U]],\\
c_m&=\frac{D'(0)D'(\lambda)}{4D(m_*)^3}<0,\qquad
\delta(U)=\frac{c_m\pi^2}{2\sqrt2}\int_0^\lambda U\,d\mu,\\
\delta(N)&=\sqrt2\,\pi^2 c_m,\qquad
\kappa(U)=\delta(U)/\delta(N)=\tfrac14\int_0^\lambda U\,d\mu .
\end{aligned}
$$

$h_e$ は端点で規格化した同次解で、 $h=\pi t/\sqrt2$ とは異なる。閉区間の近傍で実解析的な入力 $U$ に対し、 $\delta(U)=0$ は $\mathcal AP=U$ が両端で解析的な解を持つ必要十分条件。VIII の初期定数 (2)–(3)（`phase8/constants.md`）では、左で解析的かつ右で有限な解の $\sqrt{\lambda-x}$ 係数が $2\delta(U)/(c_m|D'(\lambda)|^{3/2}h(\lambda))$ になる。

**原始関数の周回。** VIII の拡大 §§1, 3, 6（`phase8/extension.md`）では $\eta=2\arccos\sqrt z,\ d\eta=dx/\sqrt{x(\lambda-x)}=-dz/\sqrt{z(1-z)}$ で、 $\omega_M=H_M\,d\eta,\ \omega_J=tK\,dx/\sqrt D$。 $x=0\to\lambda$ の周期は $(\pi\mathcal M,\pi\mathcal J/2)$。 $z=1,0$ の二反射が元の端点対を使う。原始関数の非存在証明で使う交換子の対は $z=1,8$ である。

<a id="series"></a>

## 6　VIII–IX の補助級数と残差

ここから $q$ は VIII の代数係数 §§1–3（`phase8/algebraic.md`）の補助変数。 $q_{\rm F}$ との変換は仮定しない。原点の芽には以下の規格化を使う。

**物理側。** $Z$ は $S=S_4$ と独立で分布 $d\nu$ に従う確率変数。 $\rho=4/5,\ A=(320-(S+8)^2+4SZ)/320$ とおく。

$$
\begin{aligned}
P_2(q)&=36\arcsin^2(\sqrt q/2)=18\sum_{n\ge1}\frac{q^n}{n^2\binom{2n}n},\\
M_*(q)&=\sum_{n\ge1}d_nq^n,\qquad
d_n=\frac1n\left(\frac6{8^n}-\frac{12}{2^n}+
\mathbb E[(1+20/S)(\rho^n-A^n)]\right).
\end{aligned}
$$

逆正弦は $0<q\le1$ で正の主値。 $P_2(1)=\pi^2,\ M_{\ast}(1)=\mathcal M-6\log7$。先に差を作ってから $S$ で割る。 $d_n$ は $M_{\ast}$ の係数。 $d(q)$ は以下の別の関数である。

**保型側。** $J_e(q)Y=(j_xY)\vert_{x=e+(m_{\ast}-e)q}$ とし、微分は代入前の $x$ について行う。右端で $W_0$ の一次方程式を初期値 0 の特解と初期値 1 の同次解に分ける。前者と通常の $U_0$ で作る $K_{\ast}$ を $K_{\lambda,0}$、後者の項だけを $K_{\lambda,1}$ と書く。実際の右端値は $w(1)=W_0(\lambda)=\arccos(1-\lambda/2)/\sqrt{\lambda(4-\lambda)}$ で、 $U_0(\lambda)=2(1-3\lambda)/D'(\lambda)$。

$$
\begin{aligned}
w(q)&=W_0(\lambda q)=\sum_{n\ge0}w_n(\lambda q)^n,\quad
w_0=1/2,\quad w_n=\frac{n}{4n+2}w_{n-1},\\
V(q)&=J_0(q)P_0[K_*]-J_\lambda(q)P_\lambda[K_{\lambda,0}]
-w(q)J_\lambda(q)P_\lambda[K_{\lambda,1}],\\
d(q)&=\det[J_0(q)h_0,\ J_\lambda(q)h_\lambda,\ V(q)],\qquad d(1)=\delta(K_*).
\end{aligned}
$$

$V(q)$ は列ベクトルで、§5 の $V(x)$ は多項式。 $w(q)$ は $x$ 微分の外に置く。 $w(1)$ を全次数に使うと別の列になる。IX の連立漸化式 A3–A4（`phase9/holonomic.md`）は行ごとに $1,q,q^2$ を掛けるため、直接の出力は $\widetilde d=q^3d$。係数を読む際は三項ずらす。

**残差と部分和。** IX §§1, 4（`phase9/README.md`）と特異点 §1（`phase9/singularity.md`）では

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

$P_2,M_{\ast},d$ はそれぞれ $|q|<4,\ |q|<5/4,\ |q|<2$ で正則。 $-6\log7$ の補正は $K_{\ast}=F_J-(24/5)N\log7$ と $\delta(N)$ により $E$ の式で消える。 $s_n-E=\sum_{j\ge1}a_{n+j}$。原点の枝で $G=E/(1-q)-\mathscr R'(1)+O(q-1)$ だから **通常の留数は $-E$**。 $E=0$ は未証明である。

<a id="loops"></a>

## 7　IX のモノドロミーと添字

特異点 §§1–3（`phase9/singularity.md`）の基点は $0<q_{\ast}<1$。 $\gamma_j$ は **点 $q=j$** へ向かい、反時計回りに小さく一周し、同じ経路を逆に戻る解析接続。途中の特異点を微小に迂回する。積は右端から作用し、 $1$ は恒等作用素。 $\phi=\arcsin(\sqrt q/2)$ に対し $\gamma_0\phi=-\phi,\ \gamma_4\phi=\pi-\phi$ で、 $(\gamma_2-1)M_{\ast}=24\pi i$。

$$
(\gamma_2-1)(1+\gamma_0)(\gamma_4-1)G
=\frac{1728C_R\pi^3i}{1-q}.
$$

三次差分 §§1–5（`phase9/geometry/monodromy.md`）の $\gamma$ は $5/4$ の周回。 $\gamma^j$ の **指数 $j$ は周回数**。同稿の $\mathscr S$ は $G$ である。

$$
(\gamma-1)^3 M_*=60\pi i,\qquad
(\gamma-1)^3 G=\frac{60\pi i C_RP_2(q)}{1-q}.
$$

帰路の選択は $h=1/(\rho q)-1$ の平面で記す。同稿 §4 は $h=0$ の周回後、根の衝突区間 $[9/64,1/4]$ を下から避けて $h>1/4$ に戻る。上側なら対数係数の符号が変わる。 $\gamma^jG$ の対数分岐と非零の極係数の主張はこの経路の $j\ne0$ に限る。

Fricke 射影 §§1, 4–5（`phase9/domb/fricke.md`）では混同を避け、原稿の $d=320/q-256$ を $d_{\rm aux}=256h$ と書く。 $q=1,5/4$ は順に $d_{\rm aux}=64,0$。 $\gamma_\pm$ は $[36,64]$ の上側・下側を通り、いずれも $d_{\rm aux}=0$ を正向きに一周する。正負の添字は経路の区別である。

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

$\Pi$ の射影性は同稿 §5 の三つの芽 $u,v,w$ の張る空間で示された。二項を分離しても、その和の消滅は残る。VII の向き付き射影 $\Pi_\varepsilon$ とは作用対象も異なる。

<a id="symbols"></a>

## 8　原稿間で特に紛らわしい略記

| 記号 | 出典ごとの読み分け |
|---|---|
| $\theta$ | III（`x_research/primitive.md`）は $z_{\rm CY}\partial_{z_{\rm CY}}$、V（`phase5/split.md`）は $M\partial_M$、保型展開では $q_{\rm F}\partial_{q_{\rm F}}$、IX（`phase9/holonomic.md`）は $q\partial_q$ |
| $D,D_j$ | I の四次判別式、VI の約数列、VII 以降の $D(x)$ は別。IV の $D_1$ は保型モーメント、V の反転（`phase5/involution/periods.md`）の $D_j$ は Bessel 積分、VI の測地線 (4)（`phase6/geodesic.md`）の $D_j$ はレベル 196 の形式、IX A1（`phase9/holonomic.md`）の $D_j=\mathbb E S_4^j$ は Domb 数 |
| $\lambda,\mu$ | IV–V の周期比 $\lambda_{\rm per},\mu_{\rm per}$、VII の実区間長 $\lambda$ と測度 $\mu$、VII のレギュレーター（`phase7/regulator/Q.md`）の $\lambda=(3+i\sqrt7)/4$ を区別する |
| $P_2$ | IV の $P_2$ は有限部分の周期。VIII–IX の $P_2(q)$ は逆正弦平方 |
| $q$ | §1 の有理座標、§3 の Fourier 変数、§5 の変換因子、§6 の補助変数を区別する。§6 で $q=1$ を代入しても、保型形式をカスプで評価することにはならない |
| $\mathcal J,J_{\ast}$ | VIII 算術側 §3(a)（`phase8_claude/bridge.md`）左辺の $\mathcal J$ は IV の Bessel 積分で、V の $J_{\ast}/\sqrt7$。同じ式の右辺では VI の閉路の規格化を使う。VII の $J_{\ast}(z)$ は共通区間の核 |
| $C_0$ | III の実対数基底 §3（`x_research/primitive.md`）は積分定数ベクトル、IX の周回 §1（`phase9/singularity.md`）は負の実数 $4\sqrt2\,c_m$ |
| $G$ | II–IV は $tI$、VII（`phase7/connection.md`）と VIII（`phase8/system.md`）では原始関数、四歩側（`phase8/domb/cusp.md`）では $G(r)=\mathbb E(r+S)^{-1}$、IX では部分和母関数 |
| $B_M$ | VI の $B_M(z)$ は積分核、VIII の $B_M$（`phase8/system.md`）は物理側の微分行列 |
| $\delta,d,E$ | VII–IX の $\delta(U)$ は接続行列式。IX A1（`phase9/holonomic.md`）の $\delta$ は $d_{\rm aux}$、三次差分 §4（`phase9/geometry/monodromy.md`）の $\delta$ は $8h-2$。 $d(q)$ は行列式。VIII の系 §2（`phase8/system.md`）の $E=x(4-x)$ は IX の残差 $E$ と別 |
| $r_0,a_n$ | VIII の代数係数 §1（`phase8/algebraic.md`）の $r_0=4/5$ は本表の $\rho$。残差の定数項 $r_0=\mathscr R(0)$ は同稿 §3 を参照。V の $a_n$（`phase5/split.md`）は $[M^n]A(M)$、IX は $-r_n$ |
| $b_n,C,E_n$ | IX の行列式の上界（`phase9/modular/bound.md`）では $b_n=[q^n]d(q)$、係数比較（`phase9/cone.md`）では $b_n=5a_n-s_n$、 $C=-C_R>0$、 $E_n=s_n-E$ |
| $Q,Z$ | V の $Q$ は Laurent 多項式。VIII のカスプ §1（`phase8/domb/cusp.md`）の $Q$ は $q_{\rm F}\partial_{q_{\rm F}}\log X$、 $Z$ はエータ商。IX の三次差分 §2（`phase9/geometry/monodromy.md`）は Fourier 変数を $Q$、エータ商を $Z_6$、独立な逆正弦分布の変数を $Z$ と書く |
