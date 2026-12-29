# Project BEDROCK　数学と物理の境界を掘る 🍌⛏️🐾

[English](README.md) · 日本語 · Phase IX.5 · 2026年12月14日

[![v1.1.1 の DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25770300.svg)](https://doi.org/10.5281/zenodo.25770300)

素粒子物理と数論で別々の計算をすると、どちらの答えも $8.66669639763812\ldots$ で始まる。この二つの数は厳密に等しいのだろうか。Project BEDROCK では、物理の計算に使うファインマン積分と、数論で研究される保型形式の間に、この一致を説明する関係を探している。

$$
\boxed{7m(P)-5m(Q)\ \overset{?}{=}\ 12L'(f_{14},0)}
$$

**この予想は未解決。** [第五次の計算](md/STATUS.ja.md#measures) で倍率 12 が浮かび上がった。[第九次の区間評価](md/STATUS.ja.md#phase9) でも、ごく小さな差が残る可能性は排除できていない。

**[英語版 ZIP をダウンロード](https://github.com/Riku-Tono/project-bedrock/releases/download/v1.1.1/BEDROCK-PhaseIX.5-English.zip)** ・ [日本語版 ZIP をダウンロード](https://github.com/Riku-Tono/project-bedrock/releases/download/v1.1.1/BEDROCK-PhaseIX.5-Handoff.zip) ・ [原稿一覧](md/ARCHIVE.md)

英語版は Markdown 100件を本文まで英訳し、日本語版と同じファイル名、同じフォルダ構成にした。展開後は最上位の `README.md` から読める。日英を対照するときは別々のフォルダに展開する。

[検算を再現する](#reproduce) ・ [記号の早見表](#symbols) ・ [研究資料](#notes) ・ [調査と検証の記録](#verification) ・ [引用とライセンス](#citation)

<a id="reproduce"></a>

## 最短の再現手順

[v1.1.1 のソース ZIP](https://github.com/Riku-Tono/project-bedrock/archive/refs/tags/v1.1.1.zip) を展開するか、リポジトリをクローンする。Python 3.13 を使い、リポジトリのルートで次の 3 行を実行する。新しい `handoff/` に展開し、標準ライブラリだけで検算できる。`assert` を有効にするため、`PYTHONOPTIMIZE` は設定せず、`-O` や `-OO` は付けない。

~~~sh
python -m zipfile -e zip/BEDROCK-PhaseIX.5-Handoff.zip handoff
python -B handoff/bedrock/phase9/modular/enclosure.py
python -B handoff/bedrock/phase9/checks/ratios.py
~~~

- **`enclosure.py`** の出力は `R(1) outward enclosure [-4550, 4551] * 10^(-1045)`。区間が零を含むため、等号の成否は決まらない。
- **`ratios.py`** は 0 次から 96 次までを直接検査する。失敗が `[0, 1, 2, 3, 4]` だけなら記録と一致する。[判定に使う不等式](#criterion) の対象は 5 次以上である。

[公開 ZIP](zip/BEDROCK-PhaseIX.5-Handoff.zip) だけをダウンロードした場合は、`handoff/` に展開し、その親フォルダから最後の 2 行を実行する。[一括検算の手順と出力の読み方](md/README.ja.md#reproduce) も参照。

<a id="symbols"></a>

## 記号の早見表

| 記号 | この予想での意味 |
|---|---|
| $P$ | 4 ループの計算から現れる 5 変数の Laurent 多項式 |
| $Q$ | 積分経路を決める境界が現れる 3 変数の Laurent 多項式 |
| $m(A)$ | 対数 Mahler 測度。各変数を独立に単位円上で一様に動かしたときの $\log\lvert A\rvert$ の平均 |
| $\mathcal M$ | 物理側から得られる組み合わせ $7m(P)-5m(Q)$ |
| $\mathcal J$ | 同じ閉路で求めた保型側の周期 $(192/5)L'(f_{14},0)$ |
| $E$ | 両者の差を測る接続係数。 $\mathcal M=(5/16)\mathcal J$ のとき、かつそのときに限り零になる |

## 二つの測度と一つの比較

物理側の出発点は、時空 2 次元の等質量 4 ループ・バナナ積分を $t=p^2/m_{\mathrm{mass}}^2=-7$ で評価する問題である。対数は自然対数を使う。

$$
\begin{aligned}
m(A)&=\int_{[0,1]^d}\log\left|A(e^{2\pi i u_1},\ldots,e^{2\pi i u_d})\right|\,d^du,\\
P&=7+\left(\sum_{j=1}^5x_j\right)\left(\sum_{j=1}^5x_j^{-1}\right),\\
Q&=9-(1+x+y)(1+x^{-1}+y^{-1})+z\\
 &=6-x-x^{-1}-y-y^{-1}-x/y-y/x+z.
\end{aligned}
$$

$P$ は同時回転で不変なので $x_5=1$ に固定できる。 $Q$ の $z$ 平均を Jensen の公式で取ると、積分の形が切り替わる境界 $\lvert1+x+y\rvert^2=8$ が現れる。この境界から保型曲線 $X_0(14)$ と[有向閉路](md/STATUS.ja.md#measures) が得られる。

- **物理側**では、最大カットが与える同次周期に加え、完全な積分の非同次方程式と境界条件が必要になる。[第五次の原稿](md/STATUS.ja.md#measures) は、周期基底での実座標 $y_{\rm banana}(-7)=Y_{\rm CY}=(16/\pi)\mathcal M$、 $\mathcal M=7m(P)-5m(Q)$ を導く。 $y_{\rm banana}$ は積分値そのものとは異なる。
- **保型側**では、 $f_{14}$ はレベル 14、重さ 4、先頭係数 1 の新形式 `14.4.a.a`。[第六次の原稿](md/STATUS.ja.md#measures) は同じ閉路で $\mathcal J=2J_w+J_u+(96/5)\log7=(192/5)L'(f_{14},0)$ を導く。プライムは $L$ 関数の変数での微分である。

同じ閉路を一周しても積分核は異なる。求める比較は $\mathcal M\overset{?}{=}(5/16)\mathcal J$。係数 $5/16$ が決まれば $(5/16)(192/5)=12$ となる。原稿のある還元と、残った比較の証明状況は [主張台帳](md/STATUS.ja.md) に分けた。共同研究内の監査を受けた箇所もあるが、外部査読や形式検証を済ませたとの扱いはしていない。

<a id="notes"></a>

## 研究資料

`md/` の文書は GitHub 上で読める。個別の原稿は [日本語版](zip/BEDROCK-PhaseIX.5-Handoff.zip) と [英語版](zip/BEDROCK-PhaseIX.5-English.zip) に収めた。検算コード、数表、保存出力など、原稿以外の178件は両版で同一である。文書内の資料のパスは展開後の `handoff/bedrock/` を起点とする。どちらの ZIP にも会話ログは含まれない。

| 知りたいこと | 読み始める文書 |
|---|---|
| どの原稿をどの順に読み、どう再現するか | [研究案内](md/README.ja.md)・[実行環境と検算手順](md/README.ja.md#reproduce) |
| 主張の根拠、依存する補題、査読・監査の有無 | [STATUS.ja.md](md/STATUS.ja.md)・[第九次の判定](md/STATUS.ja.md#phase9) |
| 既に失敗した方法と、まだ試せる範囲 | [OBSTRUCTIONS.ja.md](md/OBSTRUCTIONS.ja.md) |
| 同じ文字の使い分け、枝、経路、符号、規格化 | [NOTATION.ja.md](md/NOTATION.ja.md)・[同名記号の早見表](md/NOTATION.ja.md#symbols) |
| 第十次で出発点とする式と、未検証の探索候補 | [NEXT.ja.md](md/NEXT.ja.md) |

## 第一次から第九次まで

[研究の経緯と分担](md/README.ja.md#history) に原稿と検算コードの一覧がある。個別の原稿は展開後に `handoff/bedrock/README.md` から開ける。

| 掘削 | 何が分かったか、どこで止まったか | 主張と検証範囲 |
|---|---|---|
| I　サンライズ | $u=17,18$ で楕円曲線のモデル、同種関係と周期の規格化を比較。代数的独立性の強い主張には外部原稿への依存が残る | [周期と訂正](md/STATUS.ja.md#periods) |
| II　バナナ | $t=-7,33\pm8\sqrt{17}$ の純粋周期と完全な積分を分け、実座標 $y$ と非臨界 $L$ 値の関係を数値で発見 | [周期と数値比較](md/STATUS.ja.md#periods) |
| III $x$ 側 | 反復 Eisenstein 積分による候補式を提案。 $X_{\rm CY}$ の同定は当時条件付き。 $H_{14}$ との等式は未解決 | [座標と候補式](md/STATUS.ja.md#coordinates) |
| IV $y$ 側 | 保型補題 M1 を監査。物理座標の同定には周期比 $-1/5$ が残り、保型値との比較を Bessel 積分と Mahler 測度に変形 | [保型補題と還元](md/STATUS.ja.md#coordinates) |
| V　周期比と測度 | $-1/5,-1/6$ を導く原稿が揃い、物理側の $7,-5$ を決定。倍率 12 が残る | [周期比と測度](md/STATUS.ja.md#measures) |
| VI　共通の閉路 | 閉路の向き・一周と保型側の $192/5$ を固定。指定した核の点ごとの比例は不成立 | [閉路と倍率](md/STATUS.ja.md#measures) |
| VII　接続係数 | 全微分と対称操作を分離。両端の局所解を中点で比べる一つの行列式条件が残る。算術側では比の有理性・分母上界が未決定 | [接続行列式](md/STATUS.ja.md#connection)・[算術](md/STATUS.ja.md#arithmetic) |
| VIII　代数係数 | 余因子の符号・大きさを固定し、初期周期を入力しない $\mathbb Q(\sqrt2)$ 係数の級数 $\mathscr R$ を構成。指定の関数体・微分系の限界を特定 | [級数と規格化](md/STATUS.ja.md#connection)・[算術](md/STATUS.ja.md#arithmetic) |
| IX　劣勢解 | 部分和を定数 $E$ と減衰する尾に分離。周回で定数解を抽出。元の枝の $E$ は未決定 | [尾の評価と定数](md/STATUS.ja.md#phase9) |

第三次の A・B は $x$ 側で、第四次以降の A・B は $y$ 側を指す。現在の本命 B は $Y_{\rm CY}\overset{?}{=}14112L(f_{14},4)/\pi^5$。第一次の会話に登場する `sunrise-note-ja.md` 単体は所在未確認のため資料不足。第一次の検討には、現存する報告書と第二次の訂正（第 8 節）を参照。

<a id="criterion"></a>

## 第十次に渡す問い

[第七次の接続行列式](md/STATUS.ja.md#connection) と [第八次の規格化](md/NOTATION.ja.md#connection) を使うと

$$
E=\mathscr R(1)=16\delta(F_M)-5\delta(F_J)
=4\sqrt2\pi^2c_m\left(\mathcal M-\frac5{16}\mathcal J\right),\qquad c_m<0.
$$

原点で選んだ $G(q)=\mathscr R(q)/(1-q)$ の $q=1$ での留数は $-E$。[第九次のモノドロミー恒等式](md/NEXT.ja.md) で別の枝を組み合わせると極が残る。**元の実枝だけでこの留数が消えるか** が次の問題である。[NEXT.ja.md](md/NEXT.ja.md) に経路と作用順を記した。

冒頭の検算に使う [第九次の判定条件](md/NEXT.ja.md) は、 $\mathscr R(q)=\sum_{n\ge0}r_n q^n$、 $s_n=\sum_{k=0}^{n}r_k$ として次のように書ける。

$$
E=0\quad\Longleftrightarrow\quad 0\lt s_n\lt -5r_n\quad(\forall n\ge5).
$$

区間 $E\in[-4550,4551]\times10^{-1045}$ と [尾の評価](md/STATUS.ja.md#phase9) を合わせると、 $5\le n\le10000$ でこの不等式が成り立つ。**すべての $n\ge5$ で成り立つか** は未解決である。

<a id="verification"></a>

## 調査と検証の記録

プロジェクトの発起人が問いを立て、研究の方向を決めた。以下は [プロジェクトの作業記録](md/README.ja.md#history) に基づく、**Codex、Claude、ChatGPT、Perplexity** による調査と検証の分担である。

| AI | 主な担当 |
|---|---|
| **Codex** | 周期の再計算、候補式の提案、第五次以降の解析側の原稿と検算コードの作成 |
| **Claude** | 理論調査、独立計算、一部の導出の監査、後半の算術・モチーフに関する検討 |
| **ChatGPT** | 論点の整理、分担の提案、反例を探す方法や監査の観点の提案 |
| **Perplexity** | 研究の初期段階での先行研究の調査と、発表・検証状況の確認 |

公開コードの実行結果は、保存された出力と照合できる。会話ログは非公開のため、各 AI の担当を第三者が確認できる範囲には限りがある。[主張台帳](md/STATUS.ja.md) に示したのはプロジェクト内での検証範囲であり、外部査読や形式検証は完了していない。

<a id="citation"></a>

## 引用とライセンス

> Riku Tono (2026). *Project BEDROCK — Mahler measures, modular periods and the four-loop banana integral (Phase IX.5).* [Version 1.1.1](https://github.com/Riku-Tono/project-bedrock/releases/tag/v1.1.1). Research notes and verification code.

[v1.1.1 の Zenodo DOI](https://doi.org/10.5281/zenodo.25770300) · [全バージョン共通の DOI](https://doi.org/10.5281/zenodo.25769302) · [引用情報](CITATION.cff)

[MIT ライセンス](LICENSE.txt) · Copyright © 2026 Riku Tono
