# Project BEDROCK manuscript catalogue

[Project overview](../README.md) · [Research guide](README.md) · [Claim status](STATUS.md) · [Notation](NOTATION.md) · [Obstructions](OBSTRUCTIONS.md) · [Phase X](NEXT.md)

All 100 Markdown files are available in the [full English translation](../zip/BEDROCK-PhaseIX.5-English.zip) and the [Japanese original](../zip/BEDROCK-PhaseIX.5-Handoff.zip). Extract either ZIP into `handoff/`. Each entry below uses the same path in both editions. The top-level file `handoff/README.md` introduces the conjecture, the research history, and the shortest verification procedure. **All 99 paths below are relative to `handoff/bedrock/`.**

**The factor 12 remains conjectural.** The project derives the period ratios in Phase V. Its Phase IX interval for the discrepancy contains zero, so it leaves the proposed identity open. The archive includes research questions, derivations, internal reviews, and computational evidence. See [Claim status](STATUS.md) for the assumptions and level of support behind each result.

[Guides](#guides) · [I](#phase1) · [II](#phase2) · [III](#phase3) · [IV](#phase4) · [V](#phase5) · [VI](#phase6) · [VII](#phase7) · [VIII](#phase8) · [IX](#phase9)

<a id="guides"></a>

## Guides to the archive

| File | Topic |
|---|---|
| `README.md` | Research handoff, chronology, and reproduction instructions |
| `STATUS.md` | Claims, dependencies, and internal review history |
| `NOTATION.md` | Symbols, paths, branches, and normalization conventions |
| `OBSTRUCTIONS.md` | Methods ruled out and the limits of each exclusion |
| `NEXT.md` | Proposed Phase X tests for vanishing on the original real branch |

<a id="phase1"></a>

## Phase I · The two-loop sunrise integral

| File | Topic |
|---|---|
| `BEDROCK_Claude_report.md` | Monodromy, elliptic periods, and the limits of algebraic independence results |

<a id="phase2"></a>

## Phase II · The four-loop banana integral

| File | Topic |
|---|---|
| `BEDROCK_PhaseII_BANANA_report.md` | Attractor points, the maximal cut, and the full physical integral |
| `codex_phase2/README.md` | Independent numerical checks of analytic continuation and candidate identities |

<a id="phase3"></a>

## Phase III · The coordinate $x(-7)$

| File | Topic |
|---|---|
| `x_research/README.md` | Numerical conjectures for the real coordinate at three points |
| `x_research/primitive.md` | Recovering the coordinate from one integration of the homogeneous periods |
| `x_research/endpoint.md` | A level-34 infinite product and the two conjugate attractor points |
| `x_research/formulas.md` | Transformations and numerical checks of modular integrals at levels 34 and 14 |
| `x_research/rational.md` | Comparing two pairs of coordinates along one path at $t=-7$ |
| `BEDROCK_PhaseIII_Claude.md` | Research brief on a proposed identity with level-14 iterated integrals |
| `BEDROCK_PhaseIII_report.md` | Review of the physical coordinate and tests of the proposed modular identity |
| `phase3/README.md` | Verification scripts, saved results, and precision limits |

<a id="phase4"></a>

## Phase IV · The coordinate $y(-7)$

| File | Topic |
|---|---|
| `y_research/README.md` | The two modular identities in Lemma M1 and their role in the formula for $x$ |
| `y_research/D1.md` | Evaluating the modular moment $D_1$ by Mellin integration |
| `y_research/ImW.md` | Calculating $\Im W$ at level 14 |
| `y_research/ImW_modular.md` | Decomposing the weight-4 form in $\Im W$ at level 196 |
| `BEDROCK_PhaseIV_Claude.md` | Research brief on Lemma M1 and the proposed special value for $y(-7)$ |
| `BEDROCK_PhaseIV_report.md` | Review of the modular lemma, the physical coordinate, and the open identity |
| `phase4/README.md` | Independent checks of newforms, moments, and physical integrals |

<a id="phase5"></a>

## Phase V · Period ratios and Mahler measures

| File | Topic |
|---|---|
| `BEDROCK_PhaseV_report.md` | Period ratios at $t=-7$ and the reduction to two Mahler measures |
| `phase5/README.md` | Guide to the derivations and reproduction scripts |
| `phase5/bessel/four_step.md` | Four-step Bessel transforms and the even period ratio |
| `phase5/involution/periods.md` | Deriving both period ratios by inversion of the four-step walk |
| `phase5/log_period.md` | Deriving the odd period ratio $-1/5$ from logarithmic moments |
| `phase5/split.md` | Two differential equations along the mass deformation and their initial values |
| `phase5/modular/level6.md` | Expressing the two integrals at level 6 |
| `phase5/modular/three_step.md` | Exact reduction of the elliptic component from four steps to three |
| `phase5/mahler_check.md` | Independent interval estimates for the candidate factors 12 and 8 |
| `BEDROCK_PhaseV_audit_Claude.md` | Internal review of the period ratios and the unresolved modular comparison |

<a id="phase6"></a>

## Phase VI · A shared cycle on $X_0(14)$

| File | Topic |
|---|---|
| `phase6/README.md` | Comparing both Mahler measures with a noncritical modular value |
| `phase6/boundary.md` | Boundary coordinates for the weight-4 newform |
| `phase6/modular_kernel.md` | The boundary differential and the weight-4 Mellin kernel |
| `phase6/path_comparison.md` | Comparing the torus boundary, closed geodesic, and Mellin path |
| `phase6/periods/axis.md` | The real boundary cycle, the Pell equation, and logarithm branches |
| `phase6/periods/critical.md` | Critical periods around the cycle and their Manin symbols |
| `phase6/geodesic.md` | Evaluating the weight-4 modular period along the boundary of $m(Q)$ |
| `phase6/periods/elliptic.md` | Representing the noncritical value using real logarithms and elliptic integrals |
| `phase6/regulator/real_period.md` | The three-step Mahler measure as a real period |
| `phase6/weight_projection.md` | Projecting the combined Mahler measure and the modular kernel onto one interval |
| `phase6/involution.md` | Four-step inversion on two modular curves and the mismatch of the folded kernels |
| `phase6/deformation.md` | Elimination and reconstruction along the mass line, with derivatives at equal masses |
| `phase6/factor12.md` | What determines the candidate factor 12 and which integral identity remains open |

<a id="phase7"></a>

## Phase VII · The connection coefficient

### Analysis and geometry

| File | Topic |
|---|---|
| `phase7/README.md` | Overview of the oriented projection and the remaining coefficient |
| `phase7/connection.md` | Splitting the difference into an exact differential and one connection coefficient |
| `phase7/singular.md` | Local expansions at singularities and the correction around the full cycle |
| `phase7/regular.md` | Endpoint regularization and the single sign change of the difference |
| `phase7/projection.md` | What the oriented projection removes and which singularities remain |
| `phase7/pf14/pf14.md` | A third-order operator preserving the cycle integral and a seven-term recurrence |
| `phase7/pf14/quotient.md` | Logarithmic cancellation under cyclic permutation of the three steps |
| `phase7/trace.md` | The single sign change after projection onto the shorter interval |
| `phase7/reflection.md` | Why two proposed reflections fail to give pointwise cancellation |
| `phase7/cover.md` | Decomposition of the genus-5 cover and periods on lifted paths |
| `phase7/domb/genus2.md` | Absolute simplicity of the Jacobian of the genus-2 factor |
| `phase7/domb/arc.md` | A second-order equation for the inversion arc and the three-step walk |
| `phase7/regulator/Q.md` | Reduction of the regulator for $Q$ to the quotient by $W_2$ |
| `phase7/regulator/R.md` | Comparing two three-step boundaries of conductor 14 on one curve |

### Arithmetic and internal review

| File | Topic |
|---|---|
| `phase7_claude/README.md` | Rationality, regulator lattices, and the missing denominator bound |
| `phase7_claude/phase6_audit.md` | Review of the Phase VI modular period and related calculations |
| `phase7_claude/literature.md` | Literature survey on modular regulators, Mahler measures, and attractor points |
| `phase7_claude/motivic_classes.md` | Motivic interpretations of the two Mahler measures and a proposed comparison |
| `phase7_claude/hecke_projector.md` | Hecke and Frobenius projectors and the limits of their denominator information |
| `phase7_claude/regulator_lattice.md` | Assumptions needed to infer rationality from a regulator lattice |
| `phase7_claude/denominator_bound.md` | Assessing a proposed denominator bound as a way to identify the integer 12 |

<a id="phase8"></a>

## Phase VIII · Endpoint data and auxiliary series

### Analysis and differential systems

| File | Topic |
|---|---|
| `phase8/README.md` | Overview of the connection determinant and the proposed coefficient criterion |
| `phase8/system.md` | The physical and modular differential systems and obstructions to maps between them |
| `phase8/adjoint.md` | Transport of cofactors, formal adjoints, and operator domains |
| `phase8/constants.md` | Initial constants and the remaining row of the inhomogeneous connection matrix |
| `phase8/modular/cm.md` | Gamma products for the endpoint data of the modular kernel |
| `phase8/modular/ct.md` | Reconstructing a geodesic solution from a three-variable constant term |
| `phase8/domb/cusp.md` | Four-step initial values at a cusp and a closed-cycle formula |
| `phase8/domb/reflection.md` | Reflection at $u=8$ and its effect on the physical branch |
| `phase8/domb/stieltjes.md` | Two functions from one positive measure associated with the three-step walk |
| `phase8/domb/monodromy.md` | Obstruction to constructing a primitive from finitely many modular transforms |
| `phase8/geometry/modular_obstruction.md` | Rank of the modular integral and additive monodromy at a cusp |
| `phase8/extension.md` | A commutator obstruction to mixed primitives in the specified function field |
| `phase8/algebraic.md` | A series with algebraic coefficients that requires no input periods |

### Arithmetic and internal review

| File | Topic |
|---|---|
| `phase8_claude/README.md` | Overview of the regulator pairing, the fifth component, and boundary terms |
| `phase8_claude/reaudit.md` | Reassessment of Phase VII claims on congruences, projectors, and corrections |
| `phase8_claude/fifth_component.md` | Multiplicity five and the proposed geometric realization of the fifth component |
| `phase8_claude/pairing.md` | How the regulator acts on the five elliptic components under the stated assumptions |
| `phase8_claude/boundary.md` | Boundary maps, tame symbols, and correction classes |
| `phase8_claude/mQ_conditions.md` | Obstacles to extending a conductor-15 proof to the conjecture for $m(Q)$ |
| `phase8_claude/bridge.md` | The missing comparison of weight-4 classes and data from the deformation family |

<a id="phase9"></a>

## Phase IX · The constant in the partial sums

| File | Topic |
|---|---|
| `phase9/README.md` | Overview of the unknown constant, coefficient bounds, and verification scripts |
| `phase9/holonomic.md` | Deriving the coupled polynomial recurrences before integration |
| `phase9/domb/telescoper.md` | A 16-component differential system for the physical series from four-step averages |
| `phase9/modular/bound.md` | Bounds for every coefficient of the modular connection determinant |
| `phase9/geometry/asymptotic.md` | Endpoint contributions to the decaying and alternating terms of the partial sums |
| `phase9/cone.md` | Bounds on coefficient ratios and tails, and the obstruction to forward polyhedral cones |
| `phase9/modular/enclosure.md` | An outward-rounded enclosure for $E$ that still contains zero |
| `phase9/minimal.md` | Exponential rates 1 and $4/5$ and what a counterexample would require |
| `phase9/certificate.md` | Limits of rational telescoping certificates and adjoint recurrences |
| `phase9/singularity.md` | Poles at $q=1$ on different branches and the limits of regularization |
| `phase9/geometry/monodromy.md` | Third differences around $q=5/4$ and the effect of the return path |
| `phase9/domb/fricke.md` | Monodromy separates the two determinants but leaves cancellation open |
