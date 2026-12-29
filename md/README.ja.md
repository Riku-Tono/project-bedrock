# BEDROCK　研究の経緯と検算手順

**Phase IX.5 · 2026-12-14**　[概要](../README.ja.md) ｜ [English](README.md) ｜ [主張・依存関係・査読状況](STATUS.ja.md) ｜ [非存在定理の範囲](OBSTRUCTIONS.ja.md) ｜ [記号・経路・規格化](NOTATION.ja.md) ｜ [第十次の出発点](NEXT.ja.md)

> **原稿と検算コードの開き方**　[公開 ZIP](../zip/BEDROCK-PhaseIX.5-Handoff.zip) を `handoff/` に展開してください。本文中の資料のパスは `handoff/bedrock/` が起点です。たとえば `phase9/cone.md` は `handoff/bedrock/phase9/cone.md` にあります。 [検算の手順](#reproduce)

**残る問題は、元の実枝で $E=\mathscr R(1)=0$ を独立に示すこと。** 第九次の周回恒等式 (2)（`phase9/singularity.md`）は定数解を抽出する。その定数方向に、実際の境界条件がどれだけ寄与するかは決まっていない。

- **第十次から参加する場合**は [NEXT](NEXT.ja.md) → 周回と帰路（`phase9/geometry/monodromy.md`） → 射影の範囲 §5（`phase9/domb/fricke.md`） → [既に排除された方法](OBSTRUCTIONS.ja.md) の順に読む。
- **規格化を監査する場合**は以下の §1 を物理側と保型側から別々に追い、[記号表 §§4–7](NOTATION.ja.md#interval) を開いておく。各主張の証明段階と検算は [STATUS](STATUS.ja.md) に集約した。
- **計算から再現する場合**は [§4 の標準ライブラリによる検査](#reproduce) から始める。既存の出力と比較でき、過去の整数関係探索からやり直す必要はない。

## 1　物理積分から最後の一式まで

### 二つの出発点

問いは、数論的に特別なファイバーの周期が、物理の境界条件で選んだ完全な積分にどう現れるかである。等質量 2 ループ・サンライズで楕円周期と規格化を調べた後、時空 2 次元の等質量 4 ループ・バナナの Calabi–Yau 周期に移った。最大カットは同次方程式に関わる。完全な積分では非同次項と境界定数が必要になる。

**物理側。** 運動学変数を $t=p^2/m_{\rm mass}^2$、 $z_{\rm CY}=1/t$ とする。 $t<0$ では $I(t)=16\int_0^\infty vJ_0(\sqrt{-t}\,v)K_0(v)^5\,dv$。 $t=-7$ では負の実軸、実対数 $\log(-z_{\rm CY})$ を選ぶ。第四次 §3（`BEDROCK_PhaseIV_report.md`）と第五次の四歩 §3（`phase5/bessel/four_step.md`）は $L_{34}(tI)=-120$ と境界条件を扱う。 $tI/\pi^4$ と三階までの導関数を周期基底で展開し、その係数から実座標 $x,y$ を読む。ここで $y$ は積分の虚部ではない。

$d$ 変数 Laurent 多項式 $A$ の対数 Mahler 測度を
$m(A)=\int_{[0,1]^d}\log\lvert A(e^{2\pi i u_1},\ldots,e^{2\pi i u_d})\rvert\,d^du$
とする。対象は

$$
\begin{aligned}
P&=7+\left(\sum_{j=1}^5 x_j\right)\left(\sum_{j=1}^5 x_j^{-1}\right),\\
Q&=9-(1+x+y)(1+x^{-1}+y^{-1})+z
=6-x-x^{-1}-y-y^{-1}-x/y-y/x+z,\\
\mathcal M&=7m(P)-5m(Q).
\end{aligned}
$$

各変数は独立な単位複素数。 $P$ では $x_5=1$ に固定できる。 $S_j$ を独立一様な平面単位歩 $j$ 個の和の二乗長とすると、 $m(P)=\mathbb E\log(7+S_5)$、 $m(Q)=\mathbb E\log\max(1,9-S_3)$。後者の切替点 $S_3=8$ が比較する閉路を選ぶ。

第五次の報告、式 (1)–(5)（`BEDROCK_PhaseV_report.md`）の二つの成果は依存関係が異なる。

| 主張 | 何を使うか |
|---|---|
| A $y_{\rm banana}(-7)=Y_{\rm CY}$ | 上記の物理解と端点の周期比 $-1/5,-1/6$（`phase5/involution/periods.md`）。奇数次には対数モーメントによる別証明（`phase5/log_period.md`）がある |
| $Y_{\rm CY}=16\mathcal M/\pi$ | 四歩の共通対数（`phase5/bessel/four_step.md`）と三歩への変換（`phase5/modular/three_step.md`）から $m(Q)=m(P)-4J_{\ast}/\pi^2$ を用いて Bessel 積分 $J_{\ast}$ を消す。この還元は A と独立 |

**保型側。** $f_{14}$ をレベル 14・重さ 4 の正規化新形式 `14.4.a.a`、 $g=f_2$ を重さ 2 の `14.2.a.a` とする。いずれも $a_1=1$。 $L(f,s)$ は $\sum a_n n^{-s}$ の解析接続、 $L'$ は $s$ 微分である。保型側の補題 M1（`y_research/README.md`）では $Y_{14}=14112L(f_{14},4)/\pi^5$ と定義する。**本命 B は $Y_{\rm CY}\overset{?}{=}Y_{14}$**。関数等式から $L'(f_{14},0)=147L(f_{14},4)/(2\pi^4)$ なので、この B が冒頭の倍率 12 の問題になる。

第六次の経路比較（`phase6/path_comparison.md`）は $X_0(14)$ 上で $\mathcal C=\partial\{\lvert1+x+y\rvert^2\le8\}$ を境界の向きに一周する。対応する上半平面の円、無限積からの対数の枝は閉測地線の原稿（`phase6/periods/axis.md`）を参照。非臨界値の計算（`phase6/geodesic.md`）はレベル 7 の寄与を $2:1$ で消し、カスプの補正を残す。

$$
\mathcal J=2J_w+J_u+\frac{96}{5}\log 7
=\frac{192}{5}L'(f_{14},0).
$$

この評価に $\mathcal M$ の候補値を使わない。同じ閉路に移した二つの核（`phase6/weight_projection.md`）で残るのは、 $\mathcal M\overset{?}{=}(5/16)\mathcal J$。 $5/16$ が証明されて初めて $(5/16)(192/5)=12$ が使える。巻き数は 1 である。

### どこに未決定の定数があるか

| 順 | 原稿 | 次の段階に渡すもの |
|---|---|---|
| 1 | VII 正則化（`phase7/regular.md`）<br>三階方程式（`phase7/pf14/pf14.md`） | 特異な全微分を除き、 $x\in[0,\lambda]$、 $\lambda=4\sqrt2-5$ で $\int F_M\,d\mu=\mathcal M,\ \int F_J\,d\mu=\mathcal J$ |
| 2 | VII 接続 (1)–(4)（`phase7/connection.md`） | $\mathcal AP=U$ の両端の解析解を中点 $m_{\ast}=\lambda/2$ で接続。値・一階・二階微分の列で $\delta(U)$ を作る。全微分と対称操作を除いても一つの項が残る |
| 3 | VIII 随伴 (2)–(3)（`phase8/adjoint.md`）<br>初期定数（`phase8/constants.md`） | $D=x(4-x)(7-10x-x^2)$、 $c_m=D'(0)D'(\lambda)/(4D(m_{\ast})^3)<0$。 $\delta(U)=c_m\pi^2\int U\,d\mu/(2\sqrt2)$ |
| 4 | VIII 代数係数 §§1–3（`phase8/algebraic.md`） | 補助変数 $q$ と $\mathscr R=4\sqrt2c_m P_2M_{\ast}-5d$。両端を中点へ運ぶ $q=1$ で $\log7$ の補正が消える。候補倍率は式に含まれるが、初期周期や $L$ 値は入力しない |
| 5 | IX 連立漸化式（`phase9/holonomic.md`）<br>劣勢解（`phase9/minimal.md`）<br>特異点（`phase9/singularity.md`） | 228 成分に部分和を加える。 $G=\mathscr R/(1-q)$ の元の実枝での通常の留数は $-E$。他の枝の極や対数はこの値を決めない |

したがって第十次の出発点を次に固定する。

$$
\begin{aligned}
E&=\mathscr R(1)=16\delta(F_M)-5\delta(F_J)\\
 &=4\sqrt2\pi^2c_m\left(\mathcal M-\frac5{16}\mathcal J\right).
\end{aligned}
$$

**未解決の同値な問い**は $E\overset{?}{=}0$、すなわち $7m(P)-5m(Q)\overset{?}{=}12L'(f_{14},0)$。第九次の全次数の評価（`phase9/cone.md`）は $r_n=[q^n]\mathscr R,\ a_n=-r_n,\ s_n=[q^n]G$ として

$$
\tfrac52 a_n<s_n-E<4a_n\quad(n\ge5),\qquad
E=0\iff\forall n\ge5,\quad 0<s_n<5a_n .
$$

$E$ を引かない右の不等式まで保証されたのは $5\le n\le10000$。この違いを保ったまま [NEXT](NEXT.ja.md) に進む。

<a id="history"></a>

## 2　プロジェクトに記録された調査・検証の分担

プロジェクトに記録された作業の流れを、公開した原稿や検算コードと対応づけた。表の `log0` から `log13` は非公開の会話記録を識別する番号で、公開 ZIP には含まれない。ZIP 内の旧 README にはログの同梱を前提とした記述が残っている。検証範囲は各原稿、訂正、[主要主張の判定表](STATUS.ja.md) で確認できる。

| 段階・経緯 | 主な担当と到達点 | 原稿・実装の入口 |
|---|---|---|
| 発端　`log0`<br>`log1` | 発起人が数論的区別と物理量の接点を問い、Perplexity が発表・検証状況を調査。Claude、ChatGPT、Codex が具体例を検討 | サンライズの議論（非公開） |
| I　`log2` | Codex が $u=17,18$ を調べ、Claude が最大カットと Feynman パラメータの二つの楕円曲線、規格化と数論的主張を点検。後の訂正を優先 | 報告（`BEDROCK_Claude_report.md`）<br>訂正 §8（`BEDROCK_PhaseII_BANANA_report.md`）<br>コード（`verify_sunrise.py`） |
| II　`log3` | Claude が 4 ループの $-7,33\pm8\sqrt{17}$ を調べ、Codex が新形式と周期を再計算。非臨界値との関係は数値段階 | 報告（`BEDROCK_PhaseII_BANANA_report.md`）<br>Claude の実装（`phase2/banana_verify.py`）<br>Codex の照合（`codex_phase2/README.md`） |
| III　`log3 後半`<br>`log4` | Codex が $x$ 側の反復積分候補を作り、Claude が別実装で反証を試みた。 $H_{14}$ の区間と $X_{\rm CY}$ の数値を区別 | 候補（`x_research/README.md`）<br>報告（`BEDROCK_PhaseIII_report.md`）<br>検算（`phase3/README.md`） |
| IV　`log4 後半`<br>`log5` | Codex が $D_1,\Im W$ の M1 を導出。Claude が監査し、 $y$ の A の条件を一つに絞り、B を測度と積分に変形 | M1（`y_research/README.md`）<br>報告（`BEDROCK_PhaseIV_report.md`）<br>検算（`phase4/README.md`） |
| V　`log5 後半`<br>`log7` | Codex が A と B の物理側の還元を記述。Claude が周期比と比較の変形を監査 | 総括（`BEDROCK_PhaseV_report.md`）<br>原稿と検算（`phase5/README.md`）<br>監査（`BEDROCK_PhaseV_audit_Claude.md`） |
| VI　`log6`<br>`log8` | Codex が閉路、保型側の係数、共通測度を構成。単純反転と点ごとの比例に障害。監査は算術側 VII–VIII に続く | 解析（`phase6/README.md`）<br>倍率の判定（`phase6/factor12.md`）<br>監査（`phase7_claude/phase6_audit.md`） |
| VII　`log9`<br>`log10` | Codex が対称射影・種数 5 の被覆・接続行列式を、Claude が有理性・格子・Hecke 射影を検討 | 解析（`phase7/README.md`）<br>算術（`phase7_claude/README.md`） |
| VIII　`log10 後半`<br>`log11` | Codex が指定微分系の比較と代数係数化を実施。Claude が第五成分と境界を検討し、第七次算術側を訂正 | 解析（`phase8/README.md`）<br>算術（`phase8_claude/README.md`）<br>再監査（`phase8_claude/reaudit.md`） |
| IX　`log12` | Codex が尾、整数区間、周回差、指定クラスでの非存在を整理。元の実枝の定数が残る | 総括（`phase9/README.md`）<br>一括検算（`phase9/checks/run_all.py`） |
| IX.5　`log13` | 探索をいったん区切り、依存関係、未決定の係数、再現手順を整理 | [主張台帳](STATUS.ja.md)<br>[次の問い](NEXT.ja.md) |

**ChatGPT** は各段階で論点を整理し、課題の分担、反例や監査の観点を提案した。発起人が研究の方向と受け渡しを調整した。Perplexity の後続各段階における独立検算・査読の完了を裏付ける資料は確認できない。

**資料不足。** `log1` の `sunrise-note-ja.md` は現存する単独ファイルを確認できない。第一次の議論には上表の報告と訂正を使う。第三・四次の依頼文 III（`BEDROCK_PhaseIII_Claude.md`）・依頼文 IV（`BEDROCK_PhaseIV_Claude.md`）は問題設定の記録である。各段階をまたいで調べるときは、展開した `handoff/bedrock/README.md` から個別の原稿をたどれる。

## 3　過去の結論を再利用するときの注意

- **文字の衝突**　III の A・B は $x$ 側、IV 以降は $y$ 側。IV の $\mathcal J$ は Bessel 積分。VI 以降は閉路の保型周期。VIII–IX の $q$ は Fourier 変数とは異なる。[記号表](NOTATION.ja.md) に枝と適用箇所がある。
- **監査の範囲**　第五次の監査（`BEDROCK_PhaseV_audit_Claude.md`）は区間コード全体の再検証を含まない。第六次の監査（`phase7_claude/phase6_audit.md`）と再監査 §§3–4（`phase8_claude/reaudit.md`）でも $D_j$ の保型性や入替え計算の定数項は独立再導出が未了。研究用原稿、別実装、外部査読、形式検証を区別する。
- **算術側の訂正**　合同式 $f_{14}\equiv\theta g\bmod 14$ と射影 $e_4$ は VIII の再監査 §§1,5（`phase8_claude/reaudit.md`）を使う。 $m(P)=\pi Y_{\rm CY}/112+(5/7)m(Q)$ は座標上の分解。重さ 2 の部分空間とサイクルを同定するには有理基底と交叉形式の前提（`phase8_claude/pairing.md`）が残る。モチーフ間の対応や $R_4=\mathcal M/L'(f_{14},0)$ の有理性・分母上界（`phase7_claude/denominator_bound.md`）も未確立。
- **別の未解決問題**　III の $x(-7)$ の候補と $\Re W$ の定数（`BEDROCK_PhaseIII_report.md`）、共役二点での数値関係（`codex_phase2/README.md`）、 $m(Q)\overset{?}{=}-8L'(g,-1)$（`phase8_claude/mQ_conditions.md`）は保留。兄弟多項式 $R=(1+x)(1+y)(x+y)+z$ には既に VII の $m(R)=-3L'(g,-1)$ の原稿（`phase7/regulator/R.md`）がある。 $m(Q)=8m(R)/3$ は未証明。本命 B の還元にはこの特殊値を要しない。
- **再探索の前に**　[非存在の一覧](OBSTRUCTIONS.ja.md) で関数体、微分系、補助列、周回の仮定を確認する。例えば積分内部の微分消去（`phase9/domb/telescoper.md`）は成功しているが、部分和に対する指定の望遠鏡証明書（`phase9/certificate.md`）は排除されている。

<a id="reproduce"></a>

## 4　再現方法と照合先

### 実行環境

リポジトリのルートから、PowerShell で次のコマンドを実行する。展開済みの場合は 2 行目だけを実行する。

~~~powershell
python -m zipfile -e zip/BEDROCK-PhaseIX.5-Handoff.zip handoff
Set-Location -LiteralPath handoff
~~~

**ここからは展開先の `handoff/` で作業する。** 確認環境は Python 3.13.17、SymPy 1.14.0、mpmath 1.3.0、NumPy 2.5.5。`-B` はバイトコードの保存を防ぐ。検査に `assert` を使うので `-O`・`-OO` や環境変数 `PYTHONOPTIMIZE` による最適化を避ける。

~~~powershell
$env:PYTHONUTF8 = "1"
python -B -c "import sys; print(sys.version, 'assert enabled', __debug__)"
python -B bedrock/phase9/checks/ratios.py
python -B bedrock/phase9/modular/enclosure.py
~~~

この 2 本は標準ライブラリだけで動く。`assert enabled True` を確認する。前者は VIII の有理数対の実装（`phase8/checks/algebraic.py`）を読み込むので、IX のみを切り離さない。

| 検査 | 期待する結果と読み方 |
|---|---|
| `phase9/checks/ratios.py` | 直接比較は $0\ldots96$。失敗は `[0, 1, 2, 3, 4]` のみ。大きい次数については証明（`phase9/cone.md`）の端点不等式を検査 |
| `phase9/modular/enclosure.py` | 保存出力（`phase9/modular/enclosure.txt`）は `R(1) outward enclosure [-4550, 4551] * 10^(-1045)`。初期値と打切り誤差を含む。導出 §4（`phase9/modular/enclosure.md`）と $a_n>1000(4/5)^n/n$ から $5\le n\le10000$ で $\lvert E\rvert<10^{-20}a_n$。全項を直接走査したわけではない |
| `phase9/checks/obstruction.py` | `1728 pi^3 i` は $C_0$ をくくった後の係数。解析接続の道の正当化は原稿（`phase9/singularity.md`）にある。要 SymPy |

### 第六次〜第九次の一括検算

依存パッケージが必要な場合は作業用の Python 環境で `python -m pip install sympy==1.14.0 mpmath==1.3.0 numpy==2.5.5` を実行する。段階をまたいで共通コードを読むため、`bedrock/phase4` 以降の配置を保つ。

~~~powershell
python -B bedrock/phase6/checks/run_all.py
python -B bedrock/phase7/checks/run_all.py
python -B bedrock/phase8/checks/run_all.py
python -B bedrock/phase9/checks/run_all.py
~~~

| 実行入口 | 本数 | 保存出力 | 主な照合点 |
|---|---:|---|---|
| VI（`phase6/checks/run_all.py`） | 12 | `phase6/checks/run_all.txt` | 境界・射影・経路・周期。V の測度検算も呼ぶ |
| VII（`phase7/checks/run_all.py`） | 13 | `phase7/checks/run_all.txt` | 射影・端点・局所接続・被覆・レギュレーター |
| VIII（`phase8/checks/run_all.py`） | 6 | `phase8/checks/run_all.txt` | 余因子、微分系、規格化、代数係数と初期 80 項 |
| IX（`phase9/checks/run_all.py`） | 8 | `phase9/checks/run_all.txt` | 228 成分と部分和、係数の上下界、区間、周回、射影 |

IX.5 では作業用コピーで上の一括検算を再実行した。計 39 本が終了コード 0 で完了し、4 件の出力は保存記録とバイト単位で一致した。浮動小数点の求積や Fourier 照合を含む。**検算の通過は $E=0$ の認定ではない。** 厳密な有限比較、解析的な尾の評価、仮定が必要な主張は [STATUS](STATUS.ja.md#phase9) を参照。

### 初期の計算と別系統の監査

次の表の作業ディレクトリは `handoff/bedrock/` が起点で、第一次はその直下で実行する。各行のディレクトリへ移ってから `python -B` に続けて引数欄のコマンドを一つずつ指定する。出力を既存の記録へリダイレクトしない。**VII・VIII 算術側はスクリプト自身が記録ファイルに書き込むため、作業用コピーで実行する。**

例えば III の区間評価は次の手順で、出力には `M = 150` と `width  = 6.956e-86` が現れる。IV の `p4_rigorous.py 160` は 454 項から始まり、`Y_CY - Y_14` の区間は $[-1.74683,1.74709]\cdot10^{-98}$。終了コードと併せて精度と区間幅も照合する。

~~~powershell
Push-Location bedrock/phase3
try {
    python -B p3_h14_interval.py 150
} finally {
    Pop-Location
}
~~~

| 段階と作業ディレクトリ | 引数 | 照合先 |
|---|---|---|
| I　`./` | `verify_sunrise.py` | 曲線・周期・CM 点（`verify_sunrise_output.txt`） |
| II　`phase2/` | `banana_verify.py` | Bessel 表示・各座標（`phase2/banana_verify_output.txt`） |
| II　`codex_phase2/` | `critical.py`、`compare.py` | 保存係数を使う照合（`codex_phase2/checks.txt`） |
| III　`x_research/` | `compact.py 80` | 式と精度（`x_research/README.md`）。500 桁での検査は別記録（`x_research/checks_500.txt`） |
| III　`phase3/` | `p3_identity.py`、`p3_h14_interval.py 150` | 記号計算と区間の記録（`phase3/README.md`） |
| IV　`y_research/` | `check_d1.py`、`check_imw.py` | M1 の有限比較（`y_research/checks.txt`） |
| IV　`phase4/` | `p4_ode_proof.py`、`p4_rigorous.py 160` | 一覧（`phase4/README.md`）<br>物理側と保型側の区間（`phase4/rigorous_output.txt`） |
| V　`phase5/` | `check_mahler.py`、`bessel/check_four_step.py` | 直接計算（`phase5/mahler_results.txt`）<br>四歩の計算（`phase5/bessel/check.txt`） |
| V 監査　`phase5_audit/` | `p5_logid.py`、`p5_split_fast.py` | 監査 §4（`BEDROCK_PhaseV_audit_Claude.md`） |
| VII 算術　`phase7_claude/checks/` | `audit_exact.py` | 保存出力（`phase7_claude/checks/audit_exact_output.txt`） |
| VIII 算術　`phase8_claude/checks/` | `rigor_checks.py` | 保存出力（`phase8_claude/checks/rigor_checks_output.txt`） |

上表では II の `banana_verify.py` は保存済みの出力を参照し、それ以外の 16 件を IX.5 で再実行した。II の候補値は `compare.py` で再計算した。この表は代表例で、各段階の全実験を網羅しない。

**保存データに注意。** 係数の再生成（`codex_phase2/newforms.py`）は CSV と JSON、九つの積分の生成（`phase3/p3_vde.py`）は pickle、上表の VII・VIII 算術側の実装は `*_output.txt` に書き出す。これらは作業用コピーで実行する。`-B` でも通常のファイル書き込みは行われる。PARI/GP による別照合（`codex_phase2/check.gp`）は任意で、Python の一括検算には不要。

[日本語版の概要へ](../README.ja.md) ｜ [English](README.md) ｜ [主張を照合する](STATUS.ja.md) ｜ [第十次の問いへ](NEXT.ja.md)
