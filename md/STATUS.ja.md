# BEDROCK 主要主張の判定表

[English](STATUS.md) · Phase IX.5　｜　[研究案内](README.ja.md) · [記号・規格化](NOTATION.ja.md) · [手法ごとの限界](OBSTRUCTIONS.ja.md) · [第十次の出発点](NEXT.ja.md)

> **原稿と検算コードの開き方**　[公開 ZIP](../zip/BEDROCK-PhaseIX.5-Handoff.zip) を `handoff/` に展開してください。本文中の資料のパスは `handoff/bedrock/` が起点です。たとえば `phase9/cone.md` は `handoff/bedrock/phase9/cone.md` にあります。 [展開と検算の手順](README.ja.md#reproduce)

**本命 B は未解決。** 第九次までに得たのは、次の三つの問いの同値性と、残差を含む区間である。

$$
\begin{aligned}
7m(P)-5m(Q)&\overset{?}=12L'(f_{14},0),\\
\mathcal M&\overset{?}=\tfrac5{16}\mathcal J,\\
E=\mathscr R(1)&=16\delta(F_M)-5\delta(F_J)
=4\sqrt2\pi^2c_m\left(\mathcal M-\tfrac5{16}\mathcal J\right)\overset{?}=0 .
\end{aligned}
$$

同値性を追う順は第五次 §1（`BEDROCK_PhaseV_report.md`） → 第六次の閉測地線（`phase6/geodesic.md`） → 第七次の接続条件（`phase7/connection.md`） → 第八次の余因子（`phase8/adjoint.md`）・級数（`phase8/algebraic.md`） → 第九次の判定（`phase9/minimal.md`）。元の実枝に対する独立した解析的証明が残る。 $f_{14}$ は 14.4.a.a、 $g=f_2$ は 14.2.a.a。 $\mathcal M=7m(P)-5m(Q)$、 $R_4=\mathcal M/L'(f_{14},0)$ とする。

## 判定と査読状況の読み方

[I–II 周期](#periods) ｜ [III–IV 座標](#coordinates) ｜ [V–VI 測度と閉路](#measures) ｜ [VII–VIII 接続](#connection) ｜ [算術側](#arithmetic) ｜ [IX 尾と定数](#phase9)

| 表の略記 | 区分 | 意味 |
|---|---|---|
| 原稿 | 研究用証明原稿あり | 導出または引用定理からの論証が保存されている。導出の全体をコードが検証するとは限らない。 |
| 条件 | 条件付き証明 | 明記した前提を採用した場合に限る。 |
| 有限 | 厳密な有限範囲の計算 | 整数・有理数・有限体・区間演算等による所定の検査。無限和の区間には解析的な尾の評価も必要。 |
| 数値 | 数値的検証 | 浮動小数点、整数関係探索、統計的支持など。表示桁数は誤差保証にならない。 |
| 予想 | 構造的予想 | 機構や対応の具体案。後続の証明には使えない。 |
| 非存在 | 指定範囲での非存在証明 | 当該原稿が明記する対象と仮定に限る。未排除の範囲は [OBSTRUCTIONS](OBSTRUCTIONS.ja.md) を参照。 |
| 未解決 | 未解決 | 目標とする等号、必要な追加補題、解釈などが未確定。 |

**全行とも、BEDROCK 内の主張について外部の独立査読が完了した記録は確認できない。** 最終列はプロジェクト内の追加確認を示す。「未監査」は独立監査の記録を確認できなかった項目。「別計算」「部分監査」「再監査」は他の実装との照合や原稿の点検を指す。引用文献自体の査読状況は判定しない。検算欄の「なし」は当該主張を直接判定するコードが見当たらない場合で、関連計算のみなら対象を添えた。原稿のない主張は出所となる報告・問題設定を示した。

<a id="periods"></a>

## 第一次・第二次　物理量と周期の区別

| 区分 | 主張と依存する事実 | 原稿・出所 | 検算コード | 監査・留保 |
|---|---|---|---|---|
| 原稿 | 等質量サンライズの最大カットと Feynman パラメータの二曲線は 2 同種。 $u=17$ の二つの $j$ は異なり、いずれも非 CM。モジュラー多項式と CM の整数性を使用。 | I §§2.1–2.3（`BEDROCK_Claude_report.md`） | 曲線と周期（`verify_sunrise.py`） | Codex の指摘を反映した訂正（`BEDROCK_PhaseII_BANANA_report.md`） §8 |
| 有限 | 当該サンライズ族の非特異な有理 CM 点は $u=\pm3$。有理 CM の $j$ の既知の 13 値と有理根を照合。 | I §2.4 A9（`BEDROCK_Claude_report.md`） | 有理根の照合（`verify_sunrise.py`） | 未監査。超越的な $u$ には適用しない |
| 原稿 | 代数的な物理点での周期比と CM 判定、規格化した虚部と傾きの独立性は Schneider・Chudnovsky 等に依存。CM と非 CM が稠密でも、物理領域内部での滑らかさの根拠は実解析性。 | I §§2.4, 3, 5–6（`BEDROCK_Claude_report.md`） | 個別値の照合（`verify_sunrise.py`）のみ | II §8（`BEDROCK_PhaseII_BANANA_report.md`）で規格化、精度と判別式、有限精度での所属判定を訂正 |
| 条件 | $u=17$ の 4 周期・準周期の超越次数 4、 $u=17,18$ の虚部の独立性などは I が参照するモノドロミー定理 7.3 と各適用条件に依存。 $\pi$ まで加えた 5 個には Legendre 関係がある。 | I §§1, 2.6, 5 B（`BEDROCK_Claude_report.md`） | 定理の検証コードなし | 依存原稿の監査は部分的。第九次の周回計算とは別件 |
| 原稿 | 4 ループ等質量バナナの物理シートでは $t>25$ の虚部は五粒子切断、閾値未満は零。Cutkosky 則の適用条件と $t+i0$ を固定。 | II §§1, 4（`BEDROCK_PhaseII_BANANA_report.md`） | 分散関係の数値照合（`phase2/dispersion_check.py`）<br>Bessel 接続（`codex_phase2/bessel.py`） | 別計算は数値のみ |
| 条件 | アトラクター点での純粋周期の分解・Galois 表現との対応は各引用定理の対象と補助計算に依存。共役二点の Betti 分解と商のエタール実現を区別する。 | II §2（`BEDROCK_PhaseII_BANANA_report.md`）<br>独立検算末尾（`codex_phase2/README.md`） | 周期（`codex_phase2/periods.py`）は数値のみ | Xiao–Wu の C1・C1b・C2 等は未再現。 $-7$ の比は第五次に別導出あり |
| 有限 | レベル 14・34 の重さ 2・4 の係数各 1,000 項。エータ積からの整数計算と固有形式計算を照合。 | II 独立検算（`codex_phase2/README.md`） | 係数生成（`codex_phase2/newforms.py`）<br>PARI/GP（`codex_phase2/check.gp`） | Codex の別計算。係数生成は保存データを書き出す |
| 数値 | $t=-7,33\pm8\sqrt{17}$ の周期・完全積分・臨界値、 $y,y_E,y_\pm$ の非臨界値候補。 $\phi=1/t$ の枝と添字を固定し、3 階までの導関数で座標を分離。 | II §§2–3, 7 A′（`BEDROCK_PhaseII_BANANA_report.md`）<br>比較表（`codex_phase2/README.md`） | Claude（`phase2/banana_verify.py`）<br>Codex（`codex_phase2/compare.py`）<br>臨界値（`codex_phase2/critical.py`） | 別計算あり。二経路は Taylor 実装の一部を共有 |
| 未解決 | 純粋部分から完全積分の拡大類、非臨界値、代数的独立性を得るには II の M0–M3 等が必要。特に共役二点での $y_\pm$ の式は数値段階。 | II §§5–7, 9（`BEDROCK_PhaseII_BANANA_report.md`） | 候補照合（`codex_phase2/compare.py`）のみ | 拡大の同定は未監査 |

<a id="coordinates"></a>

## 第三次・第四次　座標の同定と保型側の補題

第三次の A・B は $x$ 側、第四次以後の本命 A・B は $y$ 側。第一・二次の判定記号 A–E とも区別する。プライム付き基底では $\log(-z)$ を用いる。

| 区分 | 主張と依存する事実 | 原稿・出所 | 検算コード | 監査・留保 |
|---|---|---|---|---|
| 原稿 | レベル 34 の無限積の端点 $U(0^+)=\sqrt{17}-4$。二乗と逆二乗が共役二点を与える。 | 端点の導出（`x_research/endpoint.md`） | 関連する実軸求積（`x_research/quadrature.py`） | 未監査。端点だけでは座標を同定できない |
| 数値 | 反復 Eisenstein 積分による $x(-7),x_\pm,x_E(-7)$ と完全積分の再構成。物理的境界条件を固定し、探索後に候補係数を固定して再計算。 | 候補式・精度（`x_research/README.md`）<br>同時公式（`x_research/rational.md`） | 比較（`x_research/check.py`）<br>追加座標（`x_research/extra14.py`）<br>再構成（`x_research/reconstruct.py`） | $x(-7)$ は III で別計算。500 桁超の照合は区間保証なし |
| 条件 | III の A、 $x(-7)=X_{\rm CY}$。双線形形式に加え $L(tI)=-120$、原点漸近、 $b'_2=-b'_0/6$ が前提。 | 同次解からの導出（`x_research/primitive.md`）<br>III §2（`BEDROCK_PhaseIII_report.md`） | 記号計算（`phase3/p3_identity.py`）<br>物理計算（`phase3/p3_cy.py`） | Claude の条件付き判定。各前提に IV–V で原稿あり。III の結論の再監査記録なし |
| 有限 | $H_{14}$ の打切り 150、尾の上界と区間幅約 $6.96\times10^{-86}$。二重和を全次数でまとめて評価。 | III §3（`BEDROCK_PhaseIII_report.md`）<br>出力（`phase3/README.md`） | 区間計算（`phase3/p3_h14_interval.py`） | 未監査。 $X_{\rm CY}$ 側の区間ではない |
| 未解決 | III の B、 $X_{\rm CY}\overset?=-(1416+5H_{14})/42$ と $\Re W-630H_{14}\overset?=175437$。周期変換だけでは加法定数が残る。 | III §§3–4, 6（`BEDROCK_PhaseIII_report.md`） | 直接求積（`phase3/p3_modular.py`）<br>9 積分（`phase3/p3_vde.py`） | 70 桁の別計算。9 積分の評価器は共用 |
| 予想 | 純粋周期を $x,y$ に置く規則、比 $4:5$ や係数 $-5/42$ の説明。モジュラー記号と二重積分の対応が必要。 | III §§5–7（`BEDROCK_PhaseIII_report.md`） | 記号の求積（`phase3/p3_symbol.py`）<br>置換則（`phase3/p3_mechanism_test2.py`）<br>係数予測（`phase3/p3_predict_542.py`） | 数値のみ。一部で既存の $x,y$ を入力 |
| 原稿 | M1 の $D_1=-3Y_{14}/4-15120L(f_7,4)/\pi^5-1350\zeta(3)/(7\pi^3)$。 $Y_{14}=14112L(f_{14},4)/\pi^5$。準保型補正・レベル 14 の Sturm 境界 8 に依存。 | 一次モーメント（`y_research/D1.md`） | 係数（`y_research/check_d1.py`）<br>別実装（`phase4/p4_d1_audit.py`）<br>新形式（`phase4/p4_common.py`） | IV §1（`BEDROCK_PhaseIV_report.md`）で通読・再計算。新形式認証とカスプ収束を補足 |
| 原稿 | M1 の $\Im W=-6615Y_{14}$。経路両端の定数の相殺、 $\Gamma_0(196)$ への降下と Sturm 境界 112 に依存。 | 経路変換（`y_research/ImW.md`）<br>保型分解（`y_research/ImW_modular.md`） | 係数（`y_research/check_imw.py`）<br>別実装（`phase4/p4_imw_audit.py`） | IV §2（`BEDROCK_PhaseIV_report.md`）で通読、200 次まで再計算。物理座標の同定は含まない |
| 原稿 | Bessel 表示から AESZ 34 の $L(tI)=-120$ と $tI=-5\varpi'_4+80\zeta(3)\varpi'_1$。負の実軸で境界定数を固定。 | IV §3（`BEDROCK_PhaseIV_report.md`）<br>V 四歩 §3（`phase5/bessel/four_step.md`） | 作用素（`phase4/p4_ode_proof.py`）<br>物理的な導関数（`phase4/p4_physical.py`） | V 監査 §1（`BEDROCK_PhaseV_audit_Claude.md`）に別導出との照合、誤差評価の留保 |
| 条件 | IV の A、 $y_{\rm banana}-Y_{\rm CY}=(\lambda+1/5)\Im r'_3$。 $\lambda=b'_3/b'_1=-1/5$ なら同定できる。 | IV §§3.3–3.4（`BEDROCK_PhaseIV_report.md`） | 周期比を自由にした計算（`phase4/p4_physical.py`） | IV 時点の判定。第五次で条件を扱った |
| 有限 | $\lvert Y_{\rm CY}-Y_{14}\rvert<1.8\times10^{-98}$、 $\lvert\lambda+1/5\rvert<7\times10^{-117}$。Frobenius・Taylor 接続と $L$ 級数の尾の評価。 | IV §4.1（`BEDROCK_PhaseIV_report.md`）<br>区間（`phase4/rigorous_output.txt`） | 区間計算（`phase4/p4_rigorous.py`） | 未監査。両区間とも零を含む |
| 数値 | $\pi^4m(P)$ の候補係数 $126,140$。 $\Im r'_1,\Im r'_3$ と重さ 4・2 の $L$ 値から探索。 | IV §§4.2–4.3（`BEDROCK_PhaseIV_report.md`） | PSLQ（`phase4/p4_mahler.py`） | V の別計算と整合。二つの特殊値予想を含む |

<a id="measures"></a>

## 第五次・第六次　Mahler 測度と同じ閉路への移行

| 区分 | 主張と依存する事実 | 原稿・出所 | 検算コード | 監査・留保 |
|---|---|---|---|---|
| 原稿 | $z=-1/7$ で $\mu=-1/6,\lambda=-1/5$。固定直線上の反転と Hilbert 変換、別に四歩の式と対数モーメントから導出。IV の A がここで閉じる。 | V §3（`BEDROCK_PhaseV_report.md`）<br>反転（`phase5/involution/periods.md`）<br>別証明（`phase5/log_period.md`） | 反転の求積（`phase5/involution/check.py`）<br>監査用補題（`phase5_audit/p5_lemmas.py`）<br>対数（`phase5_audit/p5_logid.py`） | V 監査 §1（`BEDROCK_PhaseV_audit_Claude.md`）。円弧・境界極限の評価は一部骨子 |
| 原稿 | $m(Q)=m(P)-4J_{\ast}/\pi^2$ と $Y_{\rm CY}=16\mathcal M/\pi$。四歩の共通対数、三歩密度との微分方程式・定数の一致、Jensen 公式を使用。A から独立。 | 四歩（`phase5/bessel/four_step.md`）<br>三歩（`phase5/modular/three_step.md`）<br>V 式 (1)–(4)（`BEDROCK_PhaseV_report.md`） | 四歩（`phase5/bessel/check_four_step.py`）<br>三歩（`phase5/modular/check_three_step.py`）<br>別計算（`phase5_audit/p5_b.py`） | V 監査 §2（`BEDROCK_PhaseV_audit_Claude.md`）。三歩 §§2, 4–6 の再導出なし |
| 原稿 | $F_-(1)=m(Q)$、 $F_+(1)=2m(P)-m(Q)$。二階・四階の方程式と初期データから $7F_+-3F_-$ を復元。 | 分解（`phase5/split.md`） | 記号計算（`phase5/check_split.py`）<br>別検算（`phase5_audit/p5_split_fast.py`） | V 監査 §2.1（`BEDROCK_PhaseV_audit_Claude.md`）。 $L$ 値との等号は残る |
| 原稿 | $L'(f_{14},0)=147L(f_{14},4)/(2\pi^4)$ と上記の分解から B と $R_4=12$ は同値。 $14112=16\cdot12\cdot147/2$ のうち 12 が未知。 | V §1（`BEDROCK_PhaseV_report.md`）<br>規格化（`phase5/mahler_check.md`） | Fricke と値の照合（`phase5/check_mahler.py`） | V 監査 §2.1（`BEDROCK_PhaseV_audit_Claude.md`）で変形を確認 |
| 有限 | $\lvert R_4-12\rvert<10^{-200}$、 $\lvert m(Q)/[-L'(g,-1)]-8\rvert<10^{-200}$。五歩・三歩と四歩の整数区間、保型側の共通評価。 | 導出（`phase5/mahler_check.md`）<br>記録（`phase5/mahler_results.txt`） | 直接計算（`phase5/check_mahler.py`）<br>四歩（`phase5/bessel/check_four_step.py`） | VI で再実行（`phase6/checks/run_all.txt`）。V 監査（`BEDROCK_PhaseV_audit_Claude.md`）は区間実装を再検証していない |
| 有限 | 四歩表示の $Y_{\rm CY}$ と Fricke 変換による $Y_{14}$ から $\lvert Y_{\rm CY}-Y_{14}\rvert<10^{-200}$。 | 四歩 §4（`phase5/bessel/four_step.md`）<br>記録（`phase5/bessel/check.txt`） | 四歩の区間（`phase5/bessel/check_four_step.py`） | 区間実装は未監査。IV の別評価より狭い |
| 条件 | $R_4\in\mathbb Q$ かつ既約分母 $\le10^{200}$ なら上の区間と有理数の間隔から $R_4=12$。 | V §6（`BEDROCK_PhaseV_report.md`）<br>VI §4（`phase6/factor12.md`） | 区間部分（`phase5/check_mahler.py`）のみ | VII 監査 §2（`phase7_claude/phase6_audit.md`）。両前提は未解決 |
| 原稿 | $Q$ の実境界 $S_3=8$ の滑らかなモデルは $X_0(14)$。 $f_{14}=g^2(w+w^{-1}-4)$、閉測地線は向きを含め境界を一周する。 | 座標（`phase6/boundary.md`）<br>経路（`phase6/path_comparison.md`）<br>対数の枝（`phase6/periods/axis.md`） | 境界（`phase6/checks/check_boundary.py`）<br>経路（`phase6/checks/check_paths.py`）<br>軸（`phase6/checks/check_axis.py`） | VII 監査 §1（`phase7_claude/phase6_audit.md`）で一部の係数と枝を別計算 |
| 原稿 | $4\pi^2\rho_{S_3}(8)=6L(g,1)$。実境界から正の虚軸へ移し、置換で六区間に分割。重さ 4 の非臨界値には実対数と楕円積分の積による別表示もある。 | 経路 §§4–5（`phase6/path_comparison.md`）<br>虚軸の表示（`phase6/periods/elliptic.md`） | 経路（`phase6/checks/check_paths.py`）<br>楕円積分（`phase6/periods/check.py`） | 未監査。境界密度の等式だけでは $m(Q)$ は決まらない |
| 原稿 | $\int_{\mathcal C}Hf_{14}\,d\tau=-2L(f_{14},2)/\pi^2$。Fricke 符号、半周移動と Manin 記号に依存。 | Mellin 核（`phase6/modular_kernel.md`）<br>臨界周期（`phase6/periods/critical.md`） | 記号消去（`phase6/checks/check_critical.py`） | 未監査。物理側の $A(1)$ との一致は数値のみ（`phase6/checks/geodesic_results.txt`） |
| 原稿 | $\mathcal J=2J_w+J_u+(96/5)\log7=(192/5)L'(f_{14},0)$。対数の枝、カスプ補正、Fourier 交換、 $D_j$ の保型性、レベル 7 成分の消去に依存。 | 閉測地線 §§2–5（`phase6/geodesic.md`） | 射影（`phase6/checks/check_projection.py`）<br>直接求積（`phase6/checks/check_geodesic.py`）<br>監査用求積（`phase7_claude/checks/audit_geodesic_numeric.py`） | VII 監査（`phase7_claude/phase6_audit.md`）<br>VIII 再監査 §§3–4（`phase8_claude/reaudit.md`）。B への循環は見つからず。定数項と $D_j\in M_4(\Gamma_0(196))$ の独立再導出は未了 |
| 有限 | 上のレベル 196 の係数比較を $q^{280}$ まで延長。Sturm 境界 112 の使用には所属の証明が別途必要。 | 監査 §1.2（`phase7_claude/phase6_audit.md`） | 延長（`phase7_claude/checks/sturm_extension.py`）<br>別検算（`phase7_claude/checks/audit_exact.py`） | Claude による確認。係数一致だけで所属を認定しない |
| 原稿 | $\mathcal M,\mathcal J$ を同じ有向閉路上に置く。三歩の密度、残り二歩の条件付き平均、保型側の折り返しを使う。 | 共通測度と核（`phase6/weight_projection.md`） | 数値比較（`phase6/checks/check_geodesic.py`）<br>保型側の係数（`phase6/checks/check_boundary.py`） | VII 監査 §2（`phase7_claude/phase6_audit.md`）。同時密度の導出は未追試 |
| 原稿 | 固定直線での変形と $1-5p'(1)=(7+5)A(1)$。等質量置換対称性と斉次性による微分の式。 | 変形 §§1–2（`phase6/deformation.md`） | 変形（`phase6/checks/check_deformation.py`） | 未監査。ここでの $7+5$ は $R_4$ を決めない |
| 非存在 | 指定対数をレベル変更だけで保型単数にする案、元の核の点ごとの比例、正の実軸の単純反転、境界族全体の固定曲線化。分岐・端点特異性・ $j'(8)\ne0$ が障害。 | レベル 6（`phase5/modular/level6.md`）<br>核（`phase6/weight_projection.md`）<br>反転（`phase6/involution.md`）<br>変形 §3（`phase6/deformation.md`） | レベル 6（`phase5/modular/check_level6.py`）<br>反転（`phase6/checks/check_involution.py`）<br>変形（`phase6/checks/check_deformation.py`） | VII 監査 §2（`phase7_claude/phase6_audit.md`）は核と反転の一部。特定の定積分の一致は未排除 |

<a id="connection"></a>

## 第七次・第八次　解析側の接続問題

| 区分 | 主張と依存する事実 | 原稿・出所 | 検算コード | 監査・留保 |
|---|---|---|---|---|
| 原稿 | 位数 12 の群による向き付き射影は三辺の平均になる。特異部分を一価な全微分に移し、正則代表で物理核は減少、保型核は増加。 | 射影（`phase7/projection.md`）<br>端点（`phase7/singular.md`）<br>正則化（`phase7/regular.md`）<br>巡回商（`phase7/pf14/quotient.md`） | 対称性（`phase7/checks/symmetry.py`）<br>端点（`phase7/checks/ends.py`）<br>正則化（`phase7/checks/regular.py`）<br>三枝（`phase7/pf14/quotient.py`） | 未監査。端点漸近の照合は浮動小数点 |
| 原稿 | 射影後の $\Psi'(p)<-11$ と両端の異符号から零点は一つ。差商の評価と端点区間に依存。 | 射影後の差（`phase7/trace.md`）<br>端点区間（`phase7/reflection.md`） | 差商（`phase7/checks/trace.py`）<br>端点（`phase7/checks/reflection.py`） | 未監査。正負の面積が等しいかは未解決 |
| 非存在 | 上の代表では測度を保つ減少全単射と、逆正弦部分を保つ線形反射による点ごとの相殺はともに不可。端点和の二つの区間が零を除く。 | 二つの反射（`phase7/reflection.md`） | 整数端点（`phase7/checks/reflection.py`） | 未監査 |
| 原稿 | 種数 5 の被覆の自己同型群 $(C_2)^3$ と Prym 分解、三つの楕円因子の非同種性と種数 2 の因子の絶対単純性。分岐点と有限体の検査を使用。単純な引き戻しは相対倍率を変えない。 | 共通被覆（`phase7/cover.md`）<br>種数 2（`phase7/domb/genus2.md`） | 対合（`phase7/checks/symmetry.py`）<br>有限体（`phase7/domb/check_genus2.py`）<br>別計算（`phase7_claude/checks/cover_jacobian.py`） | 算術側の確認（`phase7_claude/phase6_audit.md`） §2 は分解等の一部 |
| 有限 | レベル 6 の対数被覆の商の $j=-7189057/16128$、導手 42 の候補モデルと 20 素数で跡が一致。分解する 11 素数では共通被覆の点数も照合。 | 算術側 §5（`phase7_claude/motivic_classes.md`）<br>出力（`phase7_claude/checks/cover_jacobian_output.txt`） | 曲線と点数（`phase7_claude/checks/cover_jacobian.py`） | 未監査。有限個の跡の比較だけから一般の同種性は結論しない |
| 原稿 | 反転円での物理核の Heun 解の積への変換、保型側の三階作用素と $\partial_s^3-\partial_s$ への変換。非定数モードを除去できる。 | 物理側（`phase7/domb/arc.md`）<br>保型側、特に (10)（`phase7/pf14/pf14.md`） | 反転円（`phase7/domb/check.py`）<br>記号計算（`phase7/pf14/symbolic.py`）<br>周期の区間（`phase7/pf14/check.py`） | 未監査。定数モードは残る |
| 原稿 | 両端の正則解を中点の値・一階・二階微分で照合すると $\delta(U)=0$ が可解条件。 $\int N\,d\mu=4$ と全微分の分解から $\mathcal M-c\mathcal J=4\delta(F_M-cF_J)/\delta(N)$。 | VII 接続 §§1–3（`phase7/connection.md`） | 局所級数（`phase7/checks/regular.py`）<br>余因子（`phase8/checks/verify.py`） | 未監査。 $\delta(N)\ne0$ は論証に含む |
| 原稿 | VIII の余因子輸送で $\delta(N)=\sqrt2\pi^2c_m$、 $c_m<0$。指定の端条件で $L^2(dx/\sqrt D)$ の随伴核は $\mathbb R t$、通常の $L^2(dx)$ では零。 | 随伴、特に (2)–(4)（`phase8/adjoint.md`） | 形式随伴・境界式（`phase8/checks/verify.py`） | 未監査。閉作用素の定義域は原稿で確認する |
| 原稿 | 同次接続・端点値はガンマ積等で規格化できる。三変数の定数項からも下側の枝で $T(r)=(2/7)\Im G(r-i0)$。 | 初期定数（`phase8/constants.md`）<br>CM（`phase8/modular/cm.md`）<br>定数項（`phase8/modular/ct.md`） | 保型側（`phase8/modular/check.py`） | 未監査。 $2/7$ は同次解の係数 |
| 原稿 | 左で解析的かつ右で有限となるように選んだ $\mathcal AP=U$ の解で、右端の $\sqrt{\lambda-x}$ 係数は $2\delta(U)/(c_m\lvert D'(\lambda)\rvert^{3/2}h(\lambda))$。定係数系の移送から導出。 | 初期定数 §2（`phase8/constants.md`） | 規格化の数値照合（`phase8/checks/normalization.py`） | 未監査。有限性だけでは右端の解析性は出ない |
| 原稿 | 反射で $H_8(8)=0$、 $8\le u\le9$ で $\Re H_8(u+i0)=0$。三歩の共通正測度とカスプ規格化から物理側の別表示を得る。 | 反射（`phase8/domb/reflection.md`）<br>Stieltjes 表示（`phase8/domb/stieltjes.md`）<br>カスプ（`phase8/domb/cusp.md`） | 恒等式・求積（`phase8/domb/check.py`） | 未監査。 $2H_{20}$ 全体の消去は含まない |
| 原稿 | $0<M<8$ の指定閉路で $\oint_{\Lambda_M}JW_M\,dz=-4i(\mathcal M(M)-2\log M)$。 $M=1$ で補正が消える。実区間の二反射の積による原始関数の増分は指定の順で $(2\pi\mathcal M,\pi\mathcal J)$。 | 閉路 (6)（`phase8/domb/cusp.md`）<br>二反射 §6（`phase8/extension.md`） | 開路と微分式（`phase8/domb/check.py`） | 未監査。二反射に対する $(8,-5)$ の相殺は未解決 |
| 数値 | 二つの行列式の商が $0.3125\ldots$。局所解の接続と双対モーメントを照合。 | 初期定数 §4（`phase8/constants.md`）<br>出力（`phase8/checks/run_all.txt`） | VII（`phase7/checks/regular.py`）<br>VIII（`phase8/checks/normalization.py`） | 未監査。局所漸化式を共有し、厳密な有理性は出ない |
| 原稿 | 指定密度の最小階数は物理 7、保型 9、両係数が非零なら 16。原始関数は順に 8, 10, 17。既約性、巡回性、加法モノドロミーが必要。 | 一次系（`phase8/system.md`）<br>拡大 §5（`phase8/extension.md`）<br>保型側（`phase8/geometry/modular_obstruction.md`） | 法 1009 の出力検査（`phase8/checks/verify.py`）<br>カスプ（`phase8/geometry/check.py`） | 未監査。有限体計算は出力の独立性を検査 |
| 原稿 | 物理的な枝で $z=1,8$ の交換子による増分は非零。保型側の続けた密度の線形結合 $60g$ の原始関数にはカスプの一周で $120\pi i$ が加わる。 | 実積分の下界（`phase8/domb/reflection.md`）<br>保型側 §3（`phase8/geometry/modular_obstruction.md`） | 反射（`phase8/domb/check.py`）<br>留数（`phase8/geometry/check.py`） | 未監査。後者の増分は元の閉測地線の周期値ではない |
| 非存在 | 指定の 7・9 次系の間に有限代数被覆上でも非零の代数的水平写像・共通部分商なし。原始関数追加後は共通因子が定数に限られ、全体系間の写像は両方向とも零。 | 一次系 §§3–4（`phase8/system.md`） | 対称二乗等（`phase8/checks/verify.py`）<br>留数（`phase8/geometry/check.py`） | 未監査。二因子のモノドロミー閉包と非分裂性に依存 |
| 非存在 | $A\ne0$ の $A\omega_M+B\omega_J$ の原始関数は指定生成体の代数拡大にない。 $z=1,8$ の交換子を使用。保型単独と反転円の有限変換については別の体・仮定を使う。 | 混合（`phase8/extension.md`）<br>保型単独（`phase8/geometry/modular_obstruction.md`）<br>反転円（`phase8/domb/monodromy.md`） | 交換子（`phase8/checks/verify.py`）<br>保型側（`phase8/geometry/check.py`）<br>反射（`phase8/domb/check.py`） | 未監査。実区間の二端は $z=1,0$ |
| 原稿 | $\mathscr R(q)=4\sqrt2c_mP_2(q)M_{\ast}(q)-5d(q)$、 $r_n\in\mathbb Q(\sqrt2)$、 $\mathscr R(1)=E$。Domb モーメント、 $M_{\ast}(1)=\mathcal M-6\log7$ と $K_{\ast}$ の端点漸化式を使用。 | 代数係数 §§1–3（`phase8/algebraic.md`） | 代数係数（`phase8/checks/algebraic.py`） | 未監査。 $16,-5$ は検査する係数として指定 |
| 有限 | $0<s_n<-5r_n$ は $5\le n\le79$ で成立、 $0\le n\le4$ で不成立。二次体の符号を厳密比較。 | VIII §4（`phase8/README.md`）<br>出力（`phase8/checks/run_all.txt`） | 係数比較（`phase8/checks/algebraic.py`） | 未監査。第九次で範囲拡大 |

<a id="arithmetic"></a>

## 重さ 2 と算術側の別課題

第七次算術側の記述は第八次の再監査（`phase8_claude/reaudit.md`）と併読する。 $m(Q)$ の特殊値予想は本命 B の前提に含まれない。

| 区分 | 主張と依存する事実 | 原稿・出所 | 検算コード | 監査・留保 |
|---|---|---|---|---|
| 原稿 | $Q$ の有理化した Milnor 記号の消滅、実境界の 11 項の表示、14 本の三重対数微分の除去と $W_2$ 商。実周回の向きと局所留数の計算に依存。 | V §6（`phase5/modular/three_step.md`）<br>VI 実周期（`phase6/regulator/real_period.md`）<br>VII 商（`phase7/regulator/Q.md`） | 三歩（`phase5/modular/check_three_step.py`）<br>外積（`phase6/regulator/check.py`）<br>商（`phase7/regulator/check_Q.py`） | VII 部分監査（`phase7_claude/phase6_audit.md`）で 11 項の手計算は未実施。商は未監査 |
| 条件 | $m(Q)\in\mathbb Q^\times L'(g,-1)$。Trieu の図式の適用と Beilinson 予想を仮定。 | 実周期 §7（`phase6/regulator/real_period.md`） | 周期のみ（`phase6/regulator/check.py`） | VII 監査 §2（`phase7_claude/phase6_audit.md`）で図式の適用条件は未確認 |
| 原稿 | $R=(1+x)(1+y)(x+y)+z$ に対し $m(R)=-3L'(g,-1)$。 $X_1(14)$ の交比と Brunault–Zudilin の定理 1 を使用。 | VII の独立した原稿（`phase7/regulator/R.md`） | 交比等（`phase7/regulator/check_R.py`） | 未監査。VIII 算術側 §3（`phase8_claude/mQ_conditions.md`）は別系統で予想扱い。VII の原稿を査読した記録なし |
| 未解決 | $m(Q)\overset?=-8L'(g,-1)$、上の原稿を使えば $3m(Q)\overset?=8m(R)$。 $E_8$ 上の CM 点の因子などで $R$ の計算を直用できない。 | VII の比較（`phase7/regulator/R.md`）<br>VIII の適用条件（`phase8_claude/mQ_conditions.md`） | ねじれ点（`phase8_claude/checks/torsion_cusps.py`）<br>数値比較（`phase8_claude/checks/sibling.py`）<br>区間（`phase5/check_mahler.py`） | 別計算あり。類・周期の比較が不足 |
| 原稿 | $f_{14}\equiv\theta g\pmod{14}$、 $\theta=q\,d/dq$。法 7 は Serre 微分と Sturm 境界 20、法 2 は奇数次部分と境界 16。指定の整 Hecke 多項式で作る射影には分母 14 の制約。 | 差し替え後の §3.1（`phase7_claude/hecke_projector.md`） | 合同（`phase7_claude/checks/hecke_congruence.py`）<br>訂正版（`phase8_claude/checks/rigor_checks.py`） | 自己再監査 §1（`phase8_claude/reaudit.md`）で $7\mid14$ の問題を修正。 $R_4$ の分母とは別 |
| 有限 | $p\le101$ の対象 24 素数で $\#V_P^\circ=p^3-5p^2+5p-19-a_p(f_{14})-5p\,b_p(g)$。うち 12 素数で $E_{-7},E_8$ の跡も一致。 | 点数と候補分解（`phase7_claude/motivic_classes.md`）<br>出力（`phase7_claude/checks/frobenius_threefold_output.txt`） | 点数（`phase7_claude/checks/frobenius_threefold.py`） | 再監査 §2（`phase8_claude/reaudit.md`）。全素数の公式、同種、モチーフ分解の証明は含まない |
| 条件 | 射影 $e_4=(T_p-pb_p)/(a_p-pb_p)$ は固有系等の仮定と分母非零が必要。 $p=53$ は不可。 $14e_4$ の格子保存には Xiao–Wu の比較と 3, 5 での良い還元を仮定。 | 射影 §3.2（`phase7_claude/hecke_projector.md`）<br>適用条件訂正 §5（`phase8_claude/reaudit.md`） | 固有値差（`phase7_claude/checks/hecke_congruence.py`） | 自己再監査。 $H^3$ 全体への適用条件に注意。モチーフ的類への作用は未構成 |
| 原稿 | $\xi_P$ は交代的で符号成分だけを検出する。HV 線織面由来の類は互換で固定され寄与しない。境界 30 因子のうち 10 に留数が残り、補正項は $7\zeta(3)/(2\pi^2)$。 | 符号と線織面 §1（`phase8_claude/pairing.md`）<br>境界（`phase8_claude/boundary.md`） | 表現・全留数の直接検査なし | 再監査 §§2, 6（`phase8_claude/reaudit.md`）。滑らかなモデルへの埋め込み、10 個の相対符号は未確認 |
| 原稿 | $\nu=\Im r'$ として $2\nu_1+\nu_3=-160m(Q)/\pi$、 $m(P)=\pi Y_{\rm CY}/112+5m(Q)/7$。IV §4.3 と V 式 (4)、座標の直交計算に依存。 | ペアリング §2（`phase8_claude/pairing.md`） | 座標の線形代数（`phase8_claude/checks/rigor_checks.py`） | 再監査 §7（`phase8_claude/reaudit.md`）で VII の見落としを訂正 |
| 条件 | 上式の $5m(Q)/7$ を有理 Hodge 分解での重さ 2 成分と読むには Frobenius 基底の有理性と交叉形式の同定が必要。 | 前提一覧 §§3–4（`phase8_claude/pairing.md`） | 座標の検査のみ（`phase8_claude/checks/rigor_checks.py`） | 前提の独立確認なし。異なる空間のモチーフ的類を等置する対応は未構成 |
| 数値 | $t=M-8$ で $E_{9-M}$ の寄与を引いた 115 ファイバーの二次モーメントが減少。二重被覆の分岐点の積が 64 となる代数計算と、跡の統計を区別する。 | 第五成分 §§4–5（`phase8_claude/fifth_component.md`） | 数え上げ（`phase8_claude/checks/hodge_divisor_counts.py`）<br>判別式（`phase8_claude/checks/rigor_checks.py`） | 未監査。分岐点交換の条件は $t=M-c$ で $c=\pm8$ |
| 予想 | Fricke 対応 $\Phi$ と線織面からの第五成分の実現、 $\sin^2\angle(a,c)=7/10$。対応の代数的構成と射影の同定が必要。 | 構成案 §5（`phase8_claude/fifth_component.md`）<br>角度 §5（`phase8_claude/pairing.md`） | 対応・角度の検査なし | 未監査。重複度 5 と係数 5 の関係も未確定 |
| 条件 | 底の Hecke 型同種対応を引き戻す形に限れば、対合不変なトレースは反不変な正則 3 形式に届かないという議論。 | 対応の型と仮定 §2（`phase8_claude/bridge.md`） | 直接検査なし | 原稿自身の判定 C。一般の対応は排除しない |
| 未解決 | $R_4$ の有理性、分母上界、物理側のレギュレーターの格子への先験的な所属。上記の射影の分母からは出ない。 | 格子（`phase7_claude/regulator_lattice.md`）<br>分母（`phase7_claude/denominator_bound.md`） | PSLQ の実演（`phase7_claude/checks/lattice_demo.py`）のみ | 有界係数を保証する補題なし |

<a id="phase9"></a>

## 第九次　全次数の尾と未知の定数

$G=\mathscr R/(1-q)$、 $s_n=[q^n]G$、 $a_n=-r_n$、 $s_{-1}=0$、 $\rho=4/5$、 $C_R=4\sqrt2c_m$。以下の周回は右端の作用素から適用する。8 本の実行記録（`phase9/checks/run_all.txt`）は記号計算・区間計算・浮動小数点照合を含む。

| 区分 | 主張と依存する事実 | 原稿・出所 | 検算コード | 監査・留保 |
|---|---|---|---|---|
| 原稿 | 積分内部の消去で物理側 16 成分、 $P_2 M_{\ast}$ に 48、 $q^3d$ に $54+54+72$。計 228 成分の有限幅漸化式に部分和を追加。 | 消去（`phase9/domb/telescoper.md`）<br>漸化式（`phase9/holonomic.md`） | 行列（`phase9/domb/telescoper.py`）<br>合成（`phase9/checks/system.py`） | 未監査。最小階数の主張は含まない |
| 原稿 | $d$ の全係数に $5000(n+3)^3\sqrt{2n+7}\,2^{-n}$ の絶対上界。 $n\ge96$ で $5\lvert[q^n]d\rvert\le10^{-6}\rho^n/n$。端点級数のノルム評価による。 | 行列式の上界（`phase9/modular/bound.md`） | 有理比較（`phase9/modular/check.py`） | 未監査 |
| 原稿 | 物理側の原点解では指数率 $1,73/80$ が消える。 $\mathscr R$ の収束半径は $5/4$。 $a_n$ の主項は $\rho^n\log^2n/n$ の定数倍、負端から交代補正。 | 両端漸近（`phase9/geometry/asymptotic.md`）<br>劣勢解 B1–B2（`phase9/minimal.md`） | 係数式と漸近（`phase9/geometry/check.py`） | 未監査。漸近式の数値比較は補助 |
| 原稿 | $n\ge5$ で $a_n>1000\rho^n/n$、 $5a_n/2<s_n-E<4a_n$。 $n\ge6$ で $5/7<a_{n+1}/a_n<4/5$。四歩の正負端の評価、上記の $d$ の上界、初期符号に依存。 | 全次数 §§1–2（`phase9/cone.md`） | 初期値・係数の比較（`phase9/checks/ratios.py`）<br>上界（`phase9/modular/check.py`） | 未監査。 $n=5$ の隣項比は例外。逆向きの不変区間は $(s_n-E)/a_n$ に対するもの |
| 原稿 | $E=0$ と「全 $n\ge5$ で $0<s_n<5a_n$」と「無限個の $n$ で同じ不等式」は同値。 $s_n-E=\sum_{j\ge1}a_{n+j}$ と $a_n\to0$ を使用。 | 劣勢解 B2–B3（`phase9/minimal.md`） | 初期条件の検査（`phase9/checks/ratios.py`）のみ | 未監査。固定した $r_n$ で劣勢解を選ぶ初期値は $-E$ |
| 有限 | $E\in[-4550,4551]\cdot10^{-1045}$。整数端点の外向き丸め、四歩 6000 次、端点 3500 項、 $w$ の 1500 項と各尾の上界を使用。 | 区間 §§1–3（`phase9/modular/enclosure.md`）<br>結果（`phase9/modular/enclosure.txt`） | 区間実装（`phase9/modular/enclosure.py`） | 未監査。導出と実装を前提とし、零を含む |
| 有限 | **範囲を $5\le n\le10000$ に限って** $0<s_n<5a_n$ を確定。上記の区間と全次数の下界から $\lvert E\rvert<10^{-20}a_n$、これを尾の両側評価に適用。 | 区間 §4（`phase9/modular/enclosure.md`）<br>尾 §2（`phase9/cone.md`） | 初期範囲（`phase9/checks/ratios.py`）<br>整数比較（`phase9/modular/enclosure.py`） | 未監査。直接の初期検査は 96 次まで。10000 次までの結論には解析評価が必要 |
| 原稿 | $(\gamma_2-1)(1+\gamma_0)(\gamma_4-1)G=1728 C_R\pi^3 i/(1-q)$。 $4$ で $P_2$ だけが分岐し、 $0$ で対称化、 $2$ で $M_{\ast}$ の増分を抽出。 | 極 §§1–2（`phase9/singularity.md`） | 分岐点・増分（`phase9/checks/obstruction.py`） | 未監査。周回差の極から元の枝の留数は決まらない |
| 原稿 | $\gamma=\gamma_{5/4}$ に対し $(\gamma-1)^3M_{\ast}=60\pi i$、 $(\gamma-1)^3G=60\pi i C_RP_2/(1-q)$。指定帰路で $j\ne0$ 周後に極と対数項が残り、 $\Re(\gamma^j\mathscr R)(1)>0$。 | 対数三次と帰路 (1), (7)–(10)（`phase9/geometry/monodromy.md`） | 根・差分・展開（`phase9/geometry/check.py`） | 未監査。カスプ表示と根の衝突を使用。 $j=0$ を除く |
| 原稿 | $5/4$ での二経路平均と $0$ での正負二周の差分で $\Pi=\mathfrak E\mathfrak D/72$ を構成。指定三次元空間上で $\Pi^2=\Pi$。 $q=1$ で $16\delta(F_M)$ と $-5\delta(F_J)$ を分離。 | Fricke 差分 §§1–6（`phase9/domb/fricke.md`） | 重み・射影（`phase9/domb/fricke.py`） | 未監査。 $b\mapsto64/b$ を二度使う。分離後の和の消滅は未証明 |
| 非存在 | $s_n$ が満たす斉次多項式係数漸化式の最小化では定数解を除去できない。全枝を $q=1$ で通常点に戻す線形系も、指定の有限被覆・有理型出力を許しても不可。 | 極 §§2–3（`phase9/singularity.md`）<br>対数分岐 §4（`phase9/geometry/monodromy.md`） | 定数抽出（`phase9/checks/obstruction.py`）<br>対数項（`phase9/geometry/check.py`） | 未監査。前二種の周回恒等式に依存 |
| 非存在 | 部分和追加前の指定補助列から $s_n$ を作る有理関数係数の線形証明書は固定した等差数列上でも不可。 $4$ の周回差と 1 の $h$ 乗根による射影を使用。 | 望遠鏡和 §§2–3（`phase9/certificate.md`） | 周回差の前提（`phase9/checks/obstruction.py`）のみ | 未監査。新しい多重和は未排除 |
| 非存在 | 同じ補助列と固定有限個の有理関数係数の面を使い、実際の列を含み $0\le s_n\le5a_n$ を保証する順方向不変領域は不可。前行と van der Waerden の定理に依存。 | 不変錐 §3（`phase9/cone.md`） | 逆向き区間等（`phase9/checks/obstruction.py`）のみ | 未監査。一般の帰納法には拡張しない |
| 未解決 | **元の実枝で $E=0$ か。** $G=E/(1-q)-\mathscr R'(1)+O(q-1)$ の通常の留数は $-E$。初期値 $s_{-1}=0$ からの比 $s_n/a_n$ の有界性、初期定数の等式 (4)、B と同じ問題。 | 初期定数 §3（`phase8/constants.md`）<br>実枝（`phase9/singularity.md`）<br>劣勢解（`phase9/minimal.md`） | 一括検算（`phase9/checks/run_all.py`）は等号を判定できない | 独立した解析的証明も反例も未収録。[第十次の候補](NEXT.ja.md) は仮説段階 |
