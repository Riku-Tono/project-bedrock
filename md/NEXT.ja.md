# 第十次掘削の出発点　元の実枝での零判定

[English](NEXT.md) · [研究の入口](../README.ja.md) ・ [引き継ぎ](README.ja.md) ・ [主張と査読状況](STATUS.ja.md) ・ [記号と枝](NOTATION.ja.md) ・ [手法の限界](OBSTRUCTIONS.ja.md)

> **原稿と検算コードの開き方**　[公開 ZIP](../zip/BEDROCK-PhaseIX.5-Handoff.zip) を `handoff/` に展開してください。本文中の資料のパスは `handoff/bedrock/` が起点です。たとえば `phase9/cone.md` は `handoff/bedrock/phase9/cone.md` にあります。 [展開と検算の手順](README.ja.md#reproduce)

**未解決。目標は、原点の級数を実軸に沿って続けた枝で $E=0$ を独立に解析的に証明すること。** 第九次までの原稿では次の二式に帰着している。

$$
\boxed{E=\mathscr R(1)=16\delta(F_M)-5\delta(F_J)}
$$

$$
\boxed{E=4\sqrt2\pi^2c_m
\left(\mathcal M-\frac5{16}\mathcal J\right).}
$$

$c_m<0$ であり、 $\mathcal M=7m(P)-5m(Q)$、 $\mathcal J=(192/5)L'(f_{14},0)$。したがって $E=0$ は $\mathcal M=12L'(f_{14},0)$ と同値。 **ここで $5/16$ は倍率の候補である。** 原稿の規格化と等号の成否を分けて扱う。

## 1　どの枝の何を求めるか

第八次の構成 §§1–3（`phase8/algebraic.md`）の $q$ は補助変数で、Fourier 変数とは異なる。 $C_0=4\sqrt2\,c_m$（幾何側の $C_R$）と書く。

$$
P_2(q)=36\arcsin^2(\sqrt q/2),\qquad
\mathscr R(q)=C_0P_2(q)M_*(q)-5d(q),\qquad
G(q)=\frac{\mathscr R(q)}{1-q}.
$$

原点の実係数級数から $0<q<1$ を通って $q=1$ へ進む。 $P_2,M_{\ast},d$ はこの枝でそれぞれ $\lvert q\rvert<4,5/4,2$ に正則。 $P_2(1)=\pi^2$、 $M_{\ast}(1)=\mathcal M-6\log 7$、 $d(1)=\delta(K_{\ast})$。 $K=K_{\ast}+(24/5)N\log 7$ の補正を合わせて初めて冒頭の二式になる。

$$
G(q)=\frac{E}{1-q}-\mathscr R'(1)+O(q-1),\qquad
\operatorname{Res}_{q=1}G(q)\,dq=-E.
$$

ここで $\mathscr R$ の正則性は既知。求めるのは **この $G$ の特異点が除去可能か** である。 $1/(1-q)$ の係数と通常の留数は符号が逆になる。

## 2　出発点となる第九次のモノドロミー恒等式

基点 $0<q_{\ast}<1$ を固定する。 $\gamma_j$ は正の実軸に沿って手前の特異点を小さく避け、点 $q=j$ の周りを反時計回りに一周して往路を逆に戻る作用。作用素は**右から**適用する。特異点の原稿 §§1–2、式 (2)（`phase9/singularity.md`）の恒等式は

$$
\boxed{(\gamma_2-1)(1+\gamma_0)(\gamma_4-1)G
=\frac{1728\,C_0\pi^3 i}{1-q}.}
$$

1. $4$ の周回で $\phi=\arcsin(\sqrt q/2)$ が $\pi-\phi$ に移り、 $P_2(1)$ が $\pi^2$ から $25\pi^2$ になる。 $M_{\ast},d$ はこの周回で変わらず、差で $d$ が消える。
2. $1+\gamma_0$ が $\phi$ に関する奇成分を消し、 $72C_0\pi^2 M_{\ast}/(1-q)$ が残る。
3. $(\gamma_2-1)M_{\ast}=24\pi i$ から右辺を得る。これは**複数の枝の線形結合**である。右辺の非零性は、元の実枝の $E$ の値も符号も決めない。

関連する二つの計算を区別して使う。

| 原稿 | 取り出せる情報 | 残る問題 |
|---|---|---|
| 三重対数と帰路、式 (1), (7), (8)（`phase9/geometry/monodromy.md`） | $\gamma=\gamma_{5/4}$ として $(\gamma-1)^3M_{\ast}=60\pi i$。 $h=5/(4q)-1$ の衝突区間を指定どおり迂回した $\gamma^j$ の枝では、 $j\ne0$ で $G$ に非零の極項と対数項が残る | ここで $j$ は周回数。 $j=0$ は判定の対象外 |
| Fricke 対称差分、式 (4)–(5)（`phase9/domb/fricke.md`） | $5/4$ の正負の周回差分を上下の経路で平均した $\mathfrak D$ と $\mathfrak E=\gamma_0^2+\gamma_0^{-2}-2$ から $\Pi=\mathfrak E\mathfrak D/72$ を作る。指定の三次元空間で射影となる | $(\Pi\mathscr R)(1)=16\delta(F_M)$、 $((1-\Pi)\mathscr R)(1)=-5\delta(F_J)$。分離した二項の和の消滅が未証明 |

記号検算（`phase9/checks/obstruction.py`） ・ 分岐と漸近の検算（`phase9/geometry/check.py`） ・ 射影の検算（`phase9/domb/fricke.py`）。経路上の解析接続や積分の正当化は各原稿で確認する。

## 3　既存の同値条件と検算の限界

$r_n=[q^n]\mathscr R$、 $a_n=-r_n$、 $s_{-1}=0$、 $s_n=\sum_{k=0}^n r_k=[q^n]G$ とする。係数評価（`phase9/cone.md`）と劣勢解 B2–B3（`phase9/minimal.md`）の区別は次のとおり。

- 全 $n\ge5$ で $\tfrac52 a_n<s_n-E=\sum_{j\ge1}a_{n+j}<4a_n$。減衰するのはこの尾である。
- $E=0\iff$ 全 $n\ge5$ で $0<s_n<5a_n\iff$ 無限個の $n$ で $0<s_n<5a_n$。初期値を $s_{-1}=-E$ に変更すれば減衰解が選ばれるが、指定の初期値がそれに一致することが問題である。
- 整数区間の原稿 §4（`phase9/modular/enclosure.md`）と出力（`phase9/modular/enclosure.txt`）では $E\in[-4550,4551]\cdot10^{-1045}$。係数の下界との併用で $5\le n\le10000$ の不等式が従う。区間は零を含み、固定精度の評価から無限範囲へは進めない。

この周回恒等式により、実際の $s_n$ を消す斉次多項式係数漸化式には必ず定数解がある。最小化、指定の順方向不変錐、指定の線形望遠鏡和、全枝の通常点化を再検討する前に、[非存在の仮定と適用外の範囲](OBSTRUCTIONS.ja.md) を確認する。

## 4　新規探索候補

以下は**未検証の問い**であり、証明の前提には置けない。最初の作業は、各候補で原点の実枝を選ぶ情報が何かを明示することである。

| 候補 | 調べる問い | 戻る原稿 |
|---|---|---|
| 元の積分サイクルの幾何学的特徴 | トーラス境界の向き、一周という回数、物理的境界条件のどれが、継続後の枝と元の枝を区別するか | 経路比較（`phase6/path_comparison.md`）<br>四歩の積分（`phase5/bessel/four_step.md`） |
| 相対ホモロジーおよび相対コホモロジー | 端点や対数の切断を含む対をどう選べば、積分定数と境界項を同時に追えるか | 境界のレギュレーター（`phase6/regulator/real_period.md`）<br>境界補正（`phase8_claude/boundary.md`） |
| モノドロミー表現の拡大類 | 定数方向への加法的な変化と、元の積分が選ぶ代表元をどう比較できるか | 拡大と交換子（`phase8/extension.md`）<br>定数解の抽出（`phase9/singularity.md`） |
| 実構造と複素共役 | 上下の帰路を交換する共役作用に、元の実枝の規格化を固定する情報があるか | 帰路の計算 §§4–5（`phase9/geometry/monodromy.md`） |
| 双対周期と交叉形式 | 実サイクルの双対を独立に同定し、余因子の規格化と対応させられるか | 随伴 §1（`phase8/adjoint.md`）<br>ペアリング §3（`phase8_claude/pairing.md`） |
| 特定の実枝における留数の消滅 | 他の枝の極や対数を残したまま、元の実積分から $\operatorname{Res}_{q=1}G(q)\,dq=0$ を導けるか | 特異点 §3（`phase9/singularity.md`）<br>原点の係数（`phase8/algebraic.md`） |
| 両側の分岐を同時に含む新しい反復積分 | 第八次の $z=1,8$ の両方の分岐を使うと、既存の関数体の外でどの増分と端点定数を記述できるか | 第八次の微分系（`phase8/system.md`）<br>非存在の範囲（`phase8/extension.md`） |

## 5　着手前に照合するもの

接続行列式 (2)–(4)（`phase7/connection.md`） → 絶対規格化 (2)–(3)（`phase8/adjoint.md`） → 代数係数の和 (1)（`phase8/algebraic.md`） → 第九次の周回 (2)（`phase9/singularity.md`）の順に、列の順序、補正項、枝を確認する。第九次の一括検算（`phase9/checks/run_all.py`）は展開先の `handoff/` から `python -B bedrock/phase9/checks/run_all.py` で再現できる。[環境と他の段階の手順](README.ja.md#reproduce) を参照。

新しい議論では、元のサイクル・経路、使う関数の範囲、定数を決めた箇所を明記する。未知の比を初期値に入れる、消したい周期を零と置いて原始関数を閉じる、有限桁の一致から等号を採用する、という手順では独立な証明にならない。
