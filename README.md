# Project BEDROCK　数学と物理の境界を掘る 🍌⛏️🐾

**Phase IX.5 · Operation Research Consolidation**　2026-12-14　第一次〜第九次の引き継ぎ

物理の境界条件が選ぶ積分値を、保型形式の周期からどこまで復元できるか。現在の焦点は、時空 2 次元の等質量 4 ループ・バナナ積分を $t=p^2/m_{\rm mass}^2=-7$ で評価したときに現れる、次の恒等式である。

$$
\boxed{\quad 7m(P)-5m(Q)\ \overset{?}{=}\ 12L'(f_{14},0) \quad}
$$

**未解決。** 第九次までに、原点から実軸を進む枝で一つの接続係数 $E$ が零になるか、という問いまで絞った。零を含む非常に狭い区間が得られたが、等号の証明も反証も得られていない。

| 知りたいこと | 読み始める文書 |
|---|---|
| どの原稿をどの順に読み、どう再現するか | [研究全体の引き継ぎ](bedrock/README.md)・[実行環境と検算手順](bedrock/README.md#reproduce) |
| 主張の根拠、依存する補題、査読・監査の有無 | [STATUS.md](bedrock/STATUS.md)・[第九次の判定](bedrock/STATUS.md#phase9) |
| 既に失敗した方法と、まだ試せる範囲 | [OBSTRUCTIONS.md](bedrock/OBSTRUCTIONS.md) |
| 同じ文字の使い分け、枝、経路、符号、規格化 | [NOTATION.md](bedrock/NOTATION.md)・[同名記号の早見表](bedrock/NOTATION.md#symbols) |
| 第十次で出発点とする式と、未検証の探索候補 | [NEXT.md](bedrock/NEXT.md) |

## 二つの測度と一つの比較

$d$ 変数の Laurent 多項式 $A$ に対し、$m(A)$ は単位トーラス上での $\log\lvert A\rvert$ の平均である。各角度は独立、対数は自然対数とする。

$$
\begin{aligned}
m(A)&=\int_{[0,1]^d}\log\left|A(e^{2\pi i u_1},\ldots,e^{2\pi i u_d})\right|\,d^du,\\
P&=7+\left(\sum_{j=1}^5x_j\right)\left(\sum_{j=1}^5x_j^{-1}\right),\\
Q&=9-(1+x+y)(1+x^{-1}+y^{-1})+z\\
 &=6-x-x^{-1}-y-y^{-1}-x/y-y/x+z.
\end{aligned}
$$

$P$ は同時回転で不変なので $x_5=1$ に固定できる。$Q$ の $z$ 平均を Jensen の公式で取ると、積分の形が切り替わる境界 $\lvert1+x+y\rvert^2=8$ が現れる。この境界から [保型曲線 $X_0(14)$ と有向閉路](bedrock/phase6/path_comparison.md) が得られる。

- **物理側**では、最大カットが与える同次周期に加え、完全な積分の非同次方程式と境界条件が必要になる。[第五次の原稿](bedrock/BEDROCK_PhaseV_report.md) は、周期基底での実座標 $y_{\rm banana}(-7)=Y_{\rm CY}=(16/\pi)\mathcal M$、$\mathcal M=7m(P)-5m(Q)$ を導く。$y_{\rm banana}$ は積分値そのものとは異なる。
- **保型側**では、$f_{14}$ はレベル 14、重さ 4、先頭係数 1 の新形式 `14.4.a.a`。[第六次の原稿](bedrock/phase6/geodesic.md) は同じ閉路で $\mathcal J=2J_w+J_u+(96/5)\log7=(192/5)L'(f_{14},0)$ を導く。プライムは $L$ 関数の変数での微分である。

同じ閉路を一周しても積分核は異なる。求める比較は $\mathcal M\overset{?}{=}(5/16)\mathcal J$。係数 $5/16$ が決まれば $(5/16)(192/5)=12$ となる。原稿のある還元と、残った比較の証明状況は [主張台帳](bedrock/STATUS.md) に分けた。共同研究内の監査を受けた箇所もあるが、外部査読や形式検証を済ませたとの扱いはしていない。

## 第一次から第九次まで

| 掘削 | 何が分かったか、どこで止まったか | 原稿と検算 |
|---|---|---|
| I　サンライズ | $u=17,18$ で楕円曲線のモデル、同種関係と周期の規格化を比較。代数的独立性の強い主張には外部原稿への依存が残る | [報告](bedrock/BEDROCK_Claude_report.md)・[訂正 §8](bedrock/BEDROCK_PhaseII_BANANA_report.md)・[検算](bedrock/verify_sunrise.py) |
| II　バナナ | $t=-7,33\pm8\sqrt{17}$ の純粋周期と完全な積分を分け、実座標 $y$ と非臨界 $L$ 値の関係を数値で発見 | [報告](bedrock/BEDROCK_PhaseII_BANANA_report.md)・[再計算](bedrock/codex_phase2/compare.py) |
| III　$x$ 側 | 反復 Eisenstein 積分による候補式を提案。$X_{\rm CY}$ の同定は当時条件付き。$H_{14}$ との等式は未解決 | [候補](bedrock/x_research/README.md)・[監査](bedrock/BEDROCK_PhaseIII_report.md)・[区間](bedrock/phase3/p3_h14_interval.py) |
| IV　$y$ 側 | 保型補題 M1 を監査。物理座標の同定には周期比 $-1/5$ が残り、保型値との比較を Bessel 積分と Mahler 測度に変形 | [保型補題](bedrock/y_research/README.md)・[報告](bedrock/BEDROCK_PhaseIV_report.md)・[検算](bedrock/phase4/p4_rigorous.py) |
| V　周期比と測度 | $-1/5,-1/6$ を導く原稿が揃い、物理側の $7,-5$ を決定。倍率 12 が残る | [報告](bedrock/BEDROCK_PhaseV_report.md)・[監査](bedrock/BEDROCK_PhaseV_audit_Claude.md)・[検算](bedrock/phase5/check_mahler.py) |
| VI　共通の閉路 | 閉路の向き・一周と保型側の $192/5$ を固定。指定した核の点ごとの比例は不成立 | [原稿集](bedrock/phase6/README.md)・[検算](bedrock/phase6/checks/run_all.py) |
| VII　接続係数 | 全微分と対称操作を分離。両端の局所解を中点で比べる一つの行列式条件が残る。算術側では比の有理性・分母上界が未決定 | [接続](bedrock/phase7/connection.md)・[算術](bedrock/phase7_claude/README.md)・[検算](bedrock/phase7/checks/run_all.py) |
| VIII　代数係数 | 余因子の符号・大きさを固定し、初期周期を入力しない $\mathbb Q(\sqrt2)$ 係数の級数 $\mathscr R$ を構成。指定の関数体・微分系の限界を特定 | [級数](bedrock/phase8/algebraic.md)・[算術再監査](bedrock/phase8_claude/reaudit.md)・[検算](bedrock/phase8/checks/run_all.py) |
| IX　劣勢解 | 部分和を定数 $E$ と減衰する尾に分離。周回で定数解を抽出。元の枝の $E$ は未決定 | [総括](bedrock/phase9/README.md)・[周回](bedrock/phase9/singularity.md)・[検算](bedrock/phase9/checks/run_all.py) |

第三次の A・B は $x$ 側で、第四次以降の A・B は $y$ 側を指す。現在の本命 B は $Y_{\rm CY}\overset{?}{=}14112L(f_{14},4)/\pi^5$。第一次の会話に登場する `sunrise-note-ja.md` 単体は所在未確認のため資料不足。経緯には [会話記録](log1/log1.txt) と現存する報告書を使った。

## 第十次に渡す問い

[第七次の接続行列式](bedrock/phase7/connection.md) と [第八次の規格化](bedrock/phase8/adjoint.md) を使うと

$$
E=\mathscr R(1)=16\delta(F_M)-5\delta(F_J)
=4\sqrt2\pi^2c_m\left(\mathcal M-\frac5{16}\mathcal J\right),\qquad c_m<0.
$$

原点で選んだ $G(q)=\mathscr R(q)/(1-q)$ の $q=1$ での留数は $-E$。[第九次のモノドロミー恒等式](bedrock/phase9/singularity.md) で別の枝を組み合わせると極が残る。**元の実枝だけでこの留数が消えるか** が次の問題である。[NEXT.md](bedrock/NEXT.md) に経路と作用順を記した。

## 最短の再現手順

`bedrock` の親ディレクトリから、Python 3.13 で実行する。下の 2 本は標準ライブラリだけで動く。`assert` を使うため `-O`、`-OO`、`PYTHONOPTIMIZE` は使わない。フォルダの相対配置を保つ。

~~~powershell
$env:PYTHONUTF8 = "1"
python -B bedrock/phase9/checks/ratios.py
python -B bedrock/phase9/modular/enclosure.py
~~~

[初期係数の検査](bedrock/phase9/checks/ratios.py) では $0\le n\le96$ で不等式に失敗する添字は $0,1,2,3,4$。[区間計算](bedrock/phase9/modular/enclosure.py) では $E\in[-4550,4551]\cdot10^{-1045}$。[全次数の尾の評価](bedrock/phase9/cone.md) と合わせて初めて $5\le n\le10000$ の保証になる。[一括検算の環境・実行方法と出力の読み方](bedrock/README.md) も参照。

## 共同研究の記録

ユーザーが物理と数論の接点を問い、各段階を進行。**ChatGPT** が課題の整理・分担と反証の観点を提案し、**Claude** が初期の理論調査、独立計算・監査、後半の算術・モチーフ側を担当。**Codex** が周期の再計算、候補式、第五次以降の解析側の原稿・検算を担当した。**Perplexity** の初期調査と議論は [発端の記録](log1/log0.txt) に残る。[段階ごとのログと担当の根拠](bedrock/README.md#history) では、提案、実際の成果物、監査範囲を区別している。

## 引き継ぎ用 ZIP の範囲

軽量版 `BEDROCK-PhaseIX.5-Handoff.zip` には、両 README、管理文書 4 点、展開済みの原稿、検算コード、数表、保存出力、`log1` の会話記録を収めた。過去の ZIP、参考文献 PDF、画像は元の作業場所に残した。別の場所に展開し、最上位の `README.md` から読み始める。ログ中の旧パスや添付名は当時の記録なので、資料への移動には本書と [引き継ぎ](bedrock/README.md) の相対リンクを使う。
