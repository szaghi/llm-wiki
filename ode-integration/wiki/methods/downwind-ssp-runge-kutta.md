---
type: Method
title: "Downwind-biased SSP Runge–Kutta methods"
description: "Explicit SSP Runge–Kutta methods whose negative Shu–Osher coefficients multiply a downwind operator, counted one evaluation per stage: no gain in the effective coefficient at orders 1–3, no four-stage fourth-order method, and the only explicit one-step SSP methods of order 5, SSP(7,5), SSP(8,5) and SSP(9,5), with their coefficients."
status: established
aliases: [downwinding, downwind SSP methods, SSPRK with downwind-biased discretizations, SSP(s,5)]
tags: [ssp, explicit, downwind, order-conditions]
timestamp: 2026-12-12T10:30:00Z
---

# Downwind-biased SSP Runge–Kutta methods

An explicit [SSP Runge–Kutta method](/methods/strong-stability-preserving-runge-kutta.md)
in Shu–Osher form with all $\alpha_{ij},\beta_{ij}\ge0$ has order at most 4
([Ruuth & Spiteri 2002](/sources/ruuth-2002.md), Thm. 4.1). A negative $\beta_{ij}$
multiplies a backward step in time, which is strongly stable only for an operator whose
*backward* Euler step is: the **downwind operator** $\tilde L$, the same derivative with
the upwind direction reversed ([Shu & Osher 1988](/sources/shu-1988.md), §II; see the SSP
page). Methods that use it are the only explicit Runge–Kutta methods of order 5 or more
with a positive SSP coefficient. [Ruuth & Spiteri (2004)](/sources/ruuth-2004.md) treat
the class systematically up to order 5.

## SSP with a downwind operator

In the registry's Shu–Osher form, $Y_1=y_n$,
$Y_i=\sum_{j<i}\bigl(\alpha_{ij}Y_j+h\beta_{ij}F_{ij}\bigr)$, $i=2,\dots,s+1$,
$y_{n+1}=Y_{s+1}$, $\alpha_{ij}\ge0$, $\sum_j\alpha_{ij}=1$, with $F_{ij}=f(Y_j)$ when
$\beta_{ij}\ge0$ and $F_{ij}=\tilde L(Y_j)$ when $\beta_{ij}<0$ (page-local $F_{ij}$).
**Theorem** (Ruuth & Spiteri 2004, Thm. 2.3, after Shu 1988 and Gottlieb–Shu–Tadmor). If
forward Euler with $f$ and backward Euler with $\tilde L$,
$\lVert y-h\tilde L(y)\rVert\le\lVert y\rVert$, are both strongly stable for
$h\le h_{\mathrm{FE}}$, the method is SSP for $h\le\mathcal Ch_{\mathrm{FE}}$ with

$$\mathcal C=\min_{i,j}\frac{\alpha_{ij}}{\lvert\beta_{ij}\rvert}.$$

The authors note that the two hypotheses together "restrict the theoretical advantages of
this result to nondissipative equations" such as hyperbolic conservation laws (§2). For a
conservation law $\tilde L$ is obtained by discretizing the equation evolved backwards in
time and negating; for Burgers with first-order upwinding, $-\tilde L_j=y_j(y_{j+1}-y_j)/\Delta x$
if $y_j>0$ and $y_j(y_j-y_{j-1})/\Delta x$ otherwise (§5.2, footnote 4). $\tilde L$ costs as
much as $f$ (footnote 1).

## One evaluation per stage

If a stage $Y_j$ enters later stages with coefficients of both signs, both $f(Y_j)$ and
$\tilde L(Y_j)$ are needed, and cost and storage of that stage double (an assumption Ruuth
& Spiteri attribute to Gottlieb–Shu, Gottlieb–Shu–Tadmor, Spiteri–Ruuth and Osher–Fedkiw,
footnote 1). Ruuth & Spiteri therefore require that **for each $j$, all $\beta_{ij}$, $i>j$,
have the same sign** (§2, Eq. (2.3)): each stage evaluates either $f$ or $\tilde L$, $s$
counts function evaluations, and a method with mixed signs at a level is rewritten with an
extra stage. The stage-value coefficients $a_{ij}$ ($a_{s+1,j}=b_j$) then have the sign of
the $\beta_{ij}$ of their level (§3.2, Eqs. (3.5)–(3.6)), so the method runs in Butcher
form,

$$K_j=\begin{cases}f\bigl(y_n+h\sum_{l<j}a_{jl}K_l\bigr)&b_j\ge0,\\\tilde L\bigl(y_n+h\sum_{l<j}a_{jl}K_l\bigr)&b_j<0,\end{cases}\qquad y_{n+1}=y_n+h\sum_jb_jK_j,$$

which can reduce storage for the fifth-order methods (§2). Differences $f(Y_j)-\tilde L(Y_j)$ never
appear; Ruuth & Spiteri note that such differences act as artificial dissipation
(proportional to the discrete Laplacian for first-order upwinding of linear advection) and
that excluding them gives "smaller errors and less smearing" (§2).

**Effective coefficient.** $\mathcal C_{\mathrm{eff}}=\mathcal C/s$ with $s$ the number of
evaluations of $f$ and $\tilde L$ per step (Def. 2.4), the registry's normalization once
stages and evaluations coincide. Maximizing $\mathcal C$ alone, or even $\mathcal C_{\mathrm{eff}}$
over all $s$, drives the stage count to infinity, so optima are sought at fixed $s$ and $p$
(§2). The convention SSP$(s,p)$ names the best known method with $s$ evaluations and order
$p$ (§2). Gottlieb–Shu–Tadmor's normalization for four-stage methods,
$\mathcal C\cdot\frac4{4+i}$ with $i$ extra $\tilde L$ evaluations, is a different measure
(see the SSP page).

## The optimization problem

At fixed $(s,p)$: maximize $z$ over $\alpha_{ij},\beta_{ij}$ subject to $\alpha_{ij}\ge0$, one
sign per level, $\sum_j\alpha_{ij}=1$, the order conditions of the
[Butcher form](/results/runge-kutta-order-conditions.md) to order $p$, and
$\alpha_{ij}-z\lvert\beta_{ij}\rvert\ge0$ (Ruuth & Spiteri 2004, §3.1, Eqs. (3.4a)–(3.4f)).
Matlab's local optimizer needed hard-to-find initial guesses; the deterministic
branch-and-bound global optimizer BARON was faster, gave better optima and met active
constraints to 15 digits; the order-5 methods with $s=7,8,9$ took under 90 minutes each on
a shared cluster of 96 dual 1.2 GHz processors (§3.1).

## What downwinding buys, by order

Ruuth & Spiteri (2004, §3.2–3.3) prove, in the one-evaluation-per-stage setting:

- **Lemma 3.3.** If the $\beta_{ij}$ are nonpositive at $\ell$ distinct levels, then
  $\mathcal C\le s-\ell$. (Consistency gives $\sum_jb_j=1$; the $\ell$ negative weights push
  the remaining ones to sum to at least 1, and $\mathcal C\ge m$ bounds every stage-value
  coefficient by $1/m$, Lemma 3.2.)
- **Orders 1 and 2.** The optimal $s$-stage methods have $\mathcal C_{\mathrm{eff}}=1$ and
  $(s-1)/s$, attained by the nonnegative SSP$(s,1)$ and SSP$(s,2)$ (Thms. 3.1, 3.4): any
  negative coefficient gives $\mathcal C\le s-1$ by Lemma 3.3.
- **Order 3.** SSP(3,3) ($\mathcal C_{\mathrm{eff}}=\frac13$) and SSP(4,3)
  ($\mathcal C_{\mathrm{eff}}=\frac12$, $\mathcal C=2$) stay optimal (Thms. 3.5–3.6; Thm. 3.6
  prints $\mathcal C_{\mathrm{eff}}=\frac23$, see Qualifications). For SSP(3,3) the condition
  $b^\top Ac=\frac16$ makes the product of the subdiagonal coefficients positive, so a
  downwinded method has negative coefficients at exactly two levels and $\mathcal C\le1$.
- **Order 4, four stages: impossible.** No four-stage explicit method of order 4 has
  $\mathcal C>0$ with four evaluations of any kind (Thm. 3.9). The proof writes the
  four-stage fourth-order family in two parameters $u$, $v$ (after Ralston), with three
  special cases, and shows in each region that the stage-value coefficients cannot keep one
  sign per level (Lemmas 3.7–3.8). It strengthens Gottlieb–Shu's result for nonnegative
  coefficients; Gottlieb–Shu's own four-stage fourth-order method needs two extra $\tilde L$
  evaluations (Ruuth & Spiteri 2002, §1), six in all, $\mathcal C_{\mathrm{eff}}=0.936/6=0.156$
  in this count *(compiler check, not in the sources)*.
- Optimality is proved only for orders 1–3; for orders 4 and 5 the methods are numerical
  optima (§3, §4), and the authors conclude that up to order 4 they find "in a variety of
  cases" no advantage in downwinding (§6).

## The fifth-order methods

Explicit order 5 with $\mathcal C>0$ needs $\tilde L$ (Ruuth & Spiteri 2002). Ruuth &
Spiteri (2004, §4, Tables 1–3) give "the first known explicit fifth-order SSPRK schemes",
without proof of optimality:

| Method | Evaluations $s$ | $\mathcal C$ (printed) | $\mathcal C_{\mathrm{eff}}$ | Downwind stage |
|---|---|---|---|---|
| SSP(7,5) | 7 | 1.178508348471858 | 0.168 | 3 |
| SSP(8,5) | 8 | 1.875684961641323 | 0.234 | 5 |
| SSP(9,5) | 9 | 2.695788289294857 | 0.300 | 5 |

Each method evaluates $\tilde L$ at exactly one stage, the one with $b_j<0$; the rest of its
column is negative or zero. For comparison, the most efficient explicit fifth-order SSP
*multistep* method they find in the literature, the six-step scheme of Shu (1988, SIAM J.
Sci. Statist. Comput.),

$$\begin{aligned}y_{n+1}={}&\tfrac7{20}y_n+\tfrac3{10}y_{n-1}+\tfrac4{15}y_{n-2}+\tfrac7{120}y_{n-4}+\tfrac1{40}y_{n-5}\\&+h\Bigl(\tfrac{291201}{108000}f(y_n)-\tfrac{198401}{86400}\tilde L(y_{n-1})+\tfrac{88063}{43200}f(y_{n-2})-\tfrac{17969}{43200}\tilde L(y_{n-4})+\tfrac{73061}{432000}f(y_{n-5})\Bigr),\end{aligned}$$

has $\mathcal C_{\mathrm{eff}}=0.065$, and the Runge–Kutta methods improve on it by up to
325% (§1, Eq. (1.3)).

The coefficients as printed (15 digits; zero entries listed as printed, empty entries
are zero):

| Entry | SSP(7,5) | SSP(8,5) | SSP(9,5) |
|---|---|---|---|
| $a_{21}$ | 0.392382208054010 | 0.276409720937984 | 0.234806766829933 |
| $a_{31}$ | 0.310348765296963 | 0.149896412080489 | 0.110753442788106 |
| $a_{32}$ | 0.523846724909595 | 0.289119929124728 | 0.174968893063956 |
| $a_{41}$ | 0.114817342432177 | 0.057048148321026 | 0.050146926953296 |
| $a_{42}$ | 0.248293597111781 | 0.110034365535150 | 0.079222388746543 |
| $a_{43}$ | 0 | 0.202903911101136 | 0.167958236726863 |
| $a_{51}$ | 0.136041285050893 | 0.169059298369086 | 0.143763164125647 |
| $a_{52}$ | 0.163250087363657 | 0.326081269617717 | 0.227117830897242 |
| $a_{53}$ | 0 | 0.450795162456598 | 0.240798769812556 |
| $a_{54}$ | 0.557898557725281 | 0 | 0 |
| $a_{61}$ | 0.135252145083336 | 0.061792381825461 | 0.045536733856107 |
| $a_{62}$ | 0.207274083097540 | 0.119185034557281 | 0.071939180543530 |
| $a_{63}$ | −0.180995372278096 | 0.199236908877949 | 0.143881583463234 |
| $a_{64}$ | 0.326486467604174 | 0.521072746262762 | 0.298694357327376 |
| $a_{65}$ | 0.348595427190109 | −0.001094028365068 | −0.013308014505658 |
| $a_{71}$ | 0.082675687408986 | 0.111048724765050 | 0.058996301344129 |
| $a_{72}$ | 0.146472328858960 | 0.214190579933444 | 0.093202678681501 |
| $a_{73}$ | −0.160507707995237 | 0.116299126401843 | 0.109350748582257 |
| $a_{74}$ | 0.161924299217425 | 0.223170535417453 | 0.227009258480886 |
| $a_{75}$ | 0.028864227879979 | −0.037093067908355 | −0.010114159945349 |
| $a_{76}$ | 0.070259587451358 | 0.228338214162494 | 0.281923169534861 |
| $a_{81}$ | | 0.071096701602448 | 0.114111232336224 |
| $a_{82}$ | | 0.137131189752988 | 0.180273547308430 |
| $a_{83}$ | | 0.154859800527808 | 0.132484700103381 |
| $a_{84}$ | | 0.043090968302309 | 0.107410821979346 |
| $a_{85}$ | | −0.163751550364691 | −0.129172321959971 |
| $a_{86}$ | | 0.044088771531945 | 0.133393675559324 |
| $a_{87}$ | | 0.102941265156393 | 0.175516798122502 |
| $a_{91}$ | | | 0.096188287148324 |
| $a_{92}$ | | | 0.151958780732981 |
| $a_{93}$ | | | 0.111675915818310 |
| $a_{94}$ | | | 0.090540280530361 |
| $a_{95}$ | | | −0.108883798219725 |
| $a_{96}$ | | | 0.112442122530629 |
| $a_{97}$ | | | 0.147949153045843 |
| $a_{98}$ | | | 0.312685695043563 |
| $b_1$ | 0.110184169931401 | 0.107263534301213 | 0.088934582057735 |
| $b_2$ | 0.122082833871843 | 0.148908166410810 | 0.102812792947845 |
| $b_3$ | −0.117309105328437 | 0.105268730914375 | 0.111137942621198 |
| $b_4$ | 0.169714358772186 | 0.124847526215373 | 0.158704526123705 |
| $b_5$ | 0.143346980044187 | −0.068303238298102 | −0.060510182639384 |
| $b_6$ | 0.348926696469455 | 0.127738462988848 | 0.197095410661808 |
| $b_7$ | 0.223054066239366 | 0.298251879839231 | 0.071489672566698 |
| $b_8$ | | 0.156024937628252 | 0.151091084299943 |
| $b_9$ | | | 0.179244171360452 |

**Compiler checks** *(not in the source)*. With the printed values: all 17 order conditions
to order 5 hold to $1.5\cdot10^{-15}$ and order 6 fails ($\sim10^{-3}$); each column has one
sign; and the largest $r$ for which a Shu–Osher form with $\alpha_{ij}\ge0$, the column signs
and $\alpha_{ij}\ge r\lvert\beta_{ij}\rvert$ exists (linear programming in $\alpha$ at fixed
$r$, $\beta=$ stage-value row minus $\alpha$ times earlier rows, bisection on $r$) is
1.178508348542, 1.875684961874 and 2.695788283375, the printed $\mathcal C$ to $7\cdot10^{-11}$,
$2\cdot10^{-10}$ and $6\cdot10^{-9}$ (the LP tolerance). The multistep scheme above is exact on
polynomials of degree 5, not 6, and $\min\alpha/\lvert\beta\rvert=0.1298$; with two
evaluations per step ($f$ and $\tilde L$ of the new level) this is the printed 0.065.

## Numerical behaviour

Ruuth & Spiteri (2004, §5) compare the three methods with the six-step scheme and
Fehlberg's fifth-order method (which has no positive $\mathcal C$ with $f$ alone; tests
with Dormand–Prince were "very similar" to Fehlberg's) on three of Laney's problems,
periodic on $[-1,1]$, with fifth-order finite-difference ENO in space and local Lax–Friedrichs
flux splitting, plotting $\ell_1$ errors against the effective CFL number
$\frac1s\frac h{\Delta x}$: a sinusoid and a square wave under
[linear advection](/benchmarks/linear-advection-equation.md), and a square wave under
[Burgers' equation](/benchmarks/burgers-equation.md). On the smooth problem Fehlberg and the
SSP methods all beat the multistep scheme by more than 350%; on the two discontinuous
problems the SSP methods beat it by 200–575% and outperform Fehlberg, SSP(9,5) by 40% (square
wave) and by more than 150% (Burgers); SSP(9,5) gives the largest gains in all three. In the "marginally resolved" cases larger $\mathcal C_{\mathrm{eff}}$
and more stages gave larger steps; in the well-resolved case SSP and classical methods
performed alike (§6).

## Qualifications

- **"First" fifth-order SSP method.** Shu & Osher (1988, Eq. (2.23)) print a six-stage
  scheme as fifth order; Ruuth & Spiteri (2004, §2) state that it was meant as the member
  $\sigma=\frac1{64}$, $\gamma=\frac12$ (Lawson's parameters, page-local; not the tree density) of Lawson's fifth-order family (Eq. (2.4), via
  Lambert's book), that it differs from that member in $a_{31}$, $a_{32}$, and that it is only
  second order ($b^\top Ac\ne\frac16$). The Lawson member has $a_{31}=\frac3{16}$,
  $a_{32}=\frac1{16}$, the printed scheme $\frac18$, $\frac18$, and its $b^\top Ac$ is
  $\frac8{45}$ *(compiler check, not in the source)*; see the
  [SSP page](/methods/strong-stability-preserving-runge-kutta.md).
- **Thm. 3.6's value.** The theorem prints $\mathcal C_{\mathrm{eff}}=\frac23$ for the
  optimal four-stage third-order method; with Def. 2.4 and $\mathcal C=2$ the value is
  $\frac12$, which §2 of the same paper gives.
- **Optimality.** SSP$(s,p)$ is the best *known* method (§2); "no formal proofs of
  optimality are given" for order 5 (§4).

# Citations

- [Ruuth & Spiteri (2004)](/sources/ruuth-2004.md) — §1 (Eq. (1.3)), §2 (Thm. 2.3, Eq. (2.3), Def. 2.4, footnote 1, Eq. (2.4)), §3.1 (Eqs. (3.1)–(3.4)), §3.2 (Lemmas 3.2–3.3, Thms. 3.1, 3.4–3.6), §3.3 (Lemmas 3.7–3.8, Thm. 3.9), §4 (Tables 1–3), §5 (Figs. 1–3, footnote 4), §6.
- [Ruuth & Spiteri (2002)](/sources/ruuth-2002.md) — §1 (Gottlieb–Shu's two extra $\tilde L$ evaluations), Thm. 4.1.
- [Shu & Osher (1988)](/sources/shu-1988.md) — §II (the downwind operator, Eq. (2.23)).
