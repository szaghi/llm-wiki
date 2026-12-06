---
type: Source
title: "Kennedy & Carpenter (2019) — Higher-order additive Runge–Kutta schemes for ordinary differential equations"
description: "Designs fourth- and fifth-order IMEX additive Runge–Kutta pairs (an explicit method coupled to a stiffly accurate, stage-order-2 ESDIRK or SDIRK, shared weights and abscissae) from five to eight stages, compares twelve of them on Kaps' and Van der Pol's problems, and recommends ARK4(3)7L[2]SA1 (diagonal 0.1235, internally L-stable stages) and ARK5(4)8L[2]SA2 (Boscarino's DAE condition, fourth-order embedding)."
resource: "doi:10.1016/j.apnum.2018.10.007"
source_kind: paper
authors: [Kennedy C.A., Carpenter M.H.]
year: 2019
venue: "Appl. Numer. Math. 136:183-205"
local_file: "/home/stefano/papers/mosaic/ode-integration/2019_Crossref_Applied_Numerical_Mathematics_Kennedy_Higherorder_additive_RungeKutta_schemes_for_ordinary_differential.pdf"
tags: [imex, additive, diagonally-implicit, order-reduction, stiff]
timestamp: 2026-12-06T12:00:00Z
---

# Summary

The paper returns to the authors' 2003 class of IMEX additive Runge–Kutta pairs (an explicit
method for the nonstiff part, a diagonally implicit method for the stiff part, shared $b$ and
$c$, see [Kennedy & Carpenter (2003)](/sources/kennedy-2003.md)) at orders four and five, where
"relatively less work has been done" (§1). It asks which tableau properties matter most and
answers by building many variants and testing them. The design rules it adopts (§1–2):
an ESDIRK with stage order 2 obtained from $C(2)$ alone, all possible stages internally
L-stable, a small diagonal $\gamma$, small negative eigenvalues of the algebraic-stability
matrices, Boscarino's DAE order condition for the algebraic variable, and an explicit method
satisfying $C(2)$ on every stage but the second, compensated by $b_2=0$
([stage order](/definitions/stage-order.md),
[internal stability](/definitions/internal-stability.md),
[DIRK methods](/methods/diagonally-implicit-runge-kutta.md)).

Section 2 restates the structure, the order and coupling conditions, the principal error
norm and embedded-quality measures, the additive linear stability function, the algebraic
and internal algebraic stability matrices, the PID step-size controller of 2003 and the
modified Newton iteration for the stages. Section 3 builds fourth-order pairs with five to
eight stages (ESDIRK-based) and six stages (SDIRK-based); Section 4 fifth-order pairs with
seven and eight stages. Twelve methods, among them the 2003 pairs, renamed
ARK4(3)6L[2]SA$_1$ and ARK5(4)8L[2]SA$_1$, and Calvo et al.'s LIRK4, are compared on
[Kaps' problem](/benchmarks/kaps-problem.md) and the
[Van der Pol oscillator](/benchmarks/van-der-pol-oscillator.md) (§5–6). Two survive:
[ARK4(3)7L[2]SA$_1$ and ARK5(4)8L[2]SA$_2$](/methods/kennedy-carpenter-ark-methods.md),
printed in Appendix A to 26 digits (§7).

# Version read

Version of record (Applied Numerical Mathematics 136 (2019) 183–205, © 2018 IMACS, published
by Elsevier), born-digital, 23 PDF pages, all read: text extraction for prose and the
reference list, page images for every equation, Tables 1–8 and Fig. 1. Title, authors,
volume, pages and DOI on page 1 match Crossref. Received 2 June 2018, revised 19 October
2018, accepted 22 October 2018, online 2 November 2018. The Table 8 coefficients were
transcribed from page images at 220 dpi and checked in exact rational arithmetic (below and on
[Kennedy–Carpenter ARK methods](/methods/kennedy-carpenter-ark-methods.md)).

# Key claims

1. The 2-additive pair with $b^{\mathrm E}=b^{\mathrm I}$, $c^{\mathrm E}=c^{\mathrm I}$ has no coupling conditions up to order 3 and $\{2,13,63,272\}$ at orders $\{4,5,6,7\}$, $\{2,15,78,350\}$ cumulatively (§2.2). **Stated**
2. Design convention for all methods: $C(2)$ on the implicit stages $2,\dots,s$ and on the explicit stages $3,\dots,s$; the explicit residual at stage 2 cannot vanish ($a^{\mathrm E}_{21}=c_2$), so $b_2=0$ is imposed to remove it from the order conditions (§2.2, Tables 2–4). **Stated**
3. Boscarino's condition $(\tilde b^\top\tilde A^{-2})_1=0$ on the implicit part, $\tilde A$ the lower-right $(s-1)\times(s-1)$ block of $A^{\mathrm I}$ and $\tilde b=(b_2,\dots,b_s)$, is adopted to improve the emergent algebraic variable on very stiff problems (Eq. (9), "$\tau_{\mathrm{DAE}}=0$"). **Stated**
4. The additive stability function is $R=1+(\sum_\nu z^{\{\nu\}}b^{\top})R_{\mathrm{int}}$ with $R_{\mathrm{int}}=(I-\sum_\nu z^{\{\nu\}}A^{\{\nu\}})^{-1}\mathbf 1$; for an ESDIRK with $\mathsf q_s=0$ its limit $z_{\mathrm I}\to-\infty$ vanishes when $\mathsf p_{s,0}=\mathsf p_{s-1,0}=\mathsf p_{s-1,1}=0$, and stiff accuracy gives $\mathsf p_{s,0}=0$ (Eqs. (14)–(17)). **Derived**
5. The imaginary-axis limit of an explicit stability region "was found to be very sensitive to numerical precision"; for these methods the axis limits and the finite-difference CFL numbers are related by $\max\Im z\approx1.99\lambda_{\mathrm{inv}}$, $\min\Re z\approx-1.99^2\lambda_{\mathrm{visc}}$ (§2.4). **Stated**
6. Small negative eigenvalues of the algebraic-stability matrices $\mathcal M^{\{\mathrm I,\mathrm I\}}$ and $\mathcal M^{\{\mathrm I,\mathrm E\}}$ (after Araújo et al.) and of Yue et al.'s internal algebraic-stability matrix are "desirable" and "prudent" (Eqs. (20)–(22)). **Stated**
7. Small $\gamma$ is "critical to facilitate iterative convergence", because $h\gamma$ enters the Newton matrix $I-h\gamma J$; $\gamma s_I$ ($s_I$ implicit stages) approximates the implicit work, 1.25 for ARK4(3)6L[2]SA$_1$ and 0.741 for ARK4(3)7L[2]SA$_1$ (§2.6, §3.2.4). **Stated**
8. Fourth-order pairs whose implicit part has some $a^{\mathrm I}_{ii}=0$, $i\ge2$ (Cooper–Sayfy, Sayfy–Aburub, Sayfy–Al-Refai, six Liu–Zou methods) "may be expected to behave poorly" under significant stiffness; Izzo–Jackiewicz's stage-order-1, A- or A($\alpha$)-stable implicit parts "may not work well on highly stiff problems" (§3.1). **Stated**
9. A five-stage ESDIRK-based 4(2) pair is fully determined: $\gamma=0.57281606248\ldots$, $\mathcal A^{(5)}=0.1814$, $c_3\approx-0.379$, stages 3 and 4 "substantially internally linearly unstable"; not recommended (§3.2.1, Eqs. (27)–(29)). **Derived**
10. Six-stage pairs: L-stability of the implicit part needs $0.2479946362\ldots\le\gamma\le0.6760423932\ldots$; with two free parameters in the ESDIRK at most two of small $\gamma$, $\tau_{\mathrm{DAE}}=0$ and $R^{(3,4,5)}_{\mathrm{int}}(-\infty)=0$ hold together; three new variants SA$_2$–SA$_4$ besides the 2003 pair, SA$_3$ with $\gamma\approx0.5124$ and $c_2\approx1.025$, $c_3\approx1.749$ (§3.2.2, Table 5). **Derived**
11. ARK4(3)7L[2]SA$_1$: $\gamma=\frac{1235}{10000}$, $c_3=(2+\sqrt2)\gamma$, $c_4=\frac{67}{200}$, $c_5=\frac3{40}$, $c_6=\frac7{10}$, tall-tree values $b^\top(A^{\mathrm E})^{3,4,5}c=\frac1{135},\frac1{990},\frac1{14200}$, internally L-stable stages 3–7, $\tau_{\mathrm{DAE}}=0$, $\mathcal A^{(5)}=0.00348$; "10.2% more accuracy efficient" than ARK4(3)6L[2]SA$_1$ and 0.6% and 36.9% more stability efficient on the imaginary and real axes (Shampine's measures) (§3.2.3, Eqs. (32)–(34), Table 5). **Derived**
12. "A competitive ARK4(3)8L[2]SA probably doesn't exist": an eight-stage ESDIRK with $\gamma<\frac67\cdot0.1235=0.1059$ was sought; no solution for $c_3=(2-\sqrt2)\gamma$, and for $c_3=(2+\sqrt2)\gamma$ solutions at $\gamma=2/19$ "do not lead to a useful method" (§3.2.4, Eq. (35)). **Derived**
13. Three SDIRK-based six-stage pairs ARK4(3)6L[1]SA$_{1,2,3}$, stage order 1 but $C(2)$ on explicit stages 3–6 and implicit stages 3–5, share one SDIRK with $\gamma=\frac14$ and the $b$, $c$ of ARK4(3)6L[2]SA$_2$; they are not internally I-stable at stage 4 but have $R^{(i)}_{\mathrm{int}}(-\infty)=0$ at every stage (§3.3, Eqs. (36)–(38), Table 6). **Derived**
14. Fifth order needs at least $4s+19$ conditions; with seven stages L-stability requires $0.1839146536\ldots\le\gamma\le0.3341423670\ldots$ and the remaining freedom does not give a generally useful method (ARK5(3)7L[2]SA$_1$, $\gamma=\frac{23}{125}$, coefficients not printed) (§4.2, Eqs. (39)–(44)). **Derived**
15. ARK5(4)8L[2]SA$_1$ (the 2003 pair) "has many shortcomings including stiffness leakage on problems with significant stiffness" (§4.1). **Stated**
16. ARK5(4)8L[2]SA$_2$: 57 conditions on 63 parameters, $\gamma=\frac29$, $c_6=\frac{18}{25}$, $c_7=\frac{191}{200}$, $R^{(3,\dots,7)}_{\mathrm{int}}(-\infty)=\tau_{\mathrm{DAE}}=0$; the fourth-order embedding comes free because two embedded conditions "vanish as a consequence of $\tau_{\mathrm{DAE}}$"; $\hat R(z_{\mathrm I}\to-\infty)=\frac14$ at $z_{\mathrm E}=0$ so that main and embedded methods do not collide; the explicit part is optimized for error, because a large explicit stability region would "ruin the overall method"; "at least on paper ... a vastly improved method over ARK5(4)8L[2]SA$_1$" (§4.3, Eqs. (45)–(52), Table 7). **Derived**
17. By Boscarino's Theorem 3.2 all twelve methods "may be anticipated" to have global errors $h^4+\varepsilon h^2$ in the differential and $h^3+\varepsilon h$ in the algebraic variable (§5.2). **Stated**
18. On Kaps' problem LIRK4's algebraic variable converges at rate 2 as $\varepsilon\to0$ and ARK4(3)6L[1]SA$_1$'s at rate 3; "an incomplete specification of row-simplifying assumption $C(2)$ to SDIRK methods ... is a good idea" (§6.1, Figs. 2–4). **Shown**
19. Boscarino's condition "may add more value than moving stages three, four and five from internally A-stable to internally L-stable", but the evidence on the algebraic variable is "rather inconclusive" (Fig. 7); ARK4(3)6L[2]SA$_4$'s embedded method has a very small imaginary-axis limit that "could compromise the error estimate" (§6.1, Figs. 5–7). **Shown**
20. ARK5(4)8L[2]SA$_2$ improves the algebraic-variable convergence rate over ARK5(4)8L[2]SA$_1$ on Kaps' problem and behaves better at $\varepsilon=10^{-3}$ (§6.1, Figs. 8–10). **Shown**
21. Van der Pol causes "the most aggressive order reduction" of the algebraic variables; iterative convergence problems make its plots most jagged; the fifth-order method converges faster at large $\varepsilon$ (§6.2, Figs. 11–12). **Shown**
22. ARK4(3)7L[2]SA$_1$ is "the best fourth-order method in this study"; ARK5(4)8L[2]SA$_2$ "may be the best choice" for mild stiffness and tight tolerances; "the fundamental obstacle to their improvement are the stage-order limitations of the ESDIRK and ERK methods" (§7). **Stated**

**Compiler checks** *(not in the source)*. With the Table 8 entries and the relations (A.1),
both pairs satisfy $A^{\mathrm E}\mathbf 1=A^{\mathrm I}\mathbf 1=c$ and all bicoloured order
conditions to orders 4 and 5 (embeddings to 3 and 4) to about $10^{-26}$; $C(2)$ holds on the
stated stages; $R^{(2)}_{\mathrm{int}}(-\infty)=-1$ and $R^{(i)}_{\mathrm{int}}(-\infty)=0$ for
$i\ge3$; $\mathsf p_{s,0}=\mathsf p_{s-1,0}=\mathsf p_{s-1,1}=0$; $\tau_{\mathrm{DAE}}=0$; the
explicit and implicit error norms, $D$ and $\hat R(z_{\mathrm E},-\infty)$ of Tables 5 and 7
are reproduced. For ARK4(3)7L[2]SA$_1$ the explicit stability limits $(4.695,6.762)$ and the
embedded $(4.768,4.825)$ are reproduced. Recomputed from the 2003 rationals (App. D of the TM),
the 2003 pairs give Table 5's and Table 7's explicit limits $(4.001,4.234)$ and
$(0.795,3.828)$, $\tau_{\mathrm{DAE}}=-1.286$ and $13.71$ and minimum eigenvalues $-0.492$ and
$-10.68$ of the ESDIRK algebraic-stability matrix, which also confirms the reading of Eq. (9).

# Printed slips and inconsistencies

- **ARK5(4)8L[2]SA$_2$: stability data not reproduced by Table 8.** With the Table 8
  coefficients the explicit tall-tree values are $b^\top(A^{\mathrm E})^{4,5,6}c\approx
  \frac1{2320.71},-\frac1{22904.6},-\frac1{484764}$, not Eq. (51)'s
  $\frac1{611.03},\frac1{1798.65},\frac1{3184.68}$; the embedded values differ from Eq. (52)
  likewise. The real-axis limit of the explicit main method is $3.855$, not Table 7's
  $2.877$, and $\lvert R(\mathrm iy)\rvert$ exceeds 1 by up to $7.7\times10^{-3}$ for
  $0<y<3.4$, so no tolerance gives Table 7's imaginary-axis limit $2.997$; Fig. 1 (right)
  shows the Table 7 limits. The error norms, $D$, $\hat R$, internal stability values and
  $\tau_{\mathrm{DAE}}$ of Table 7 are reproduced *(compiler check, not in the source)*. Which
  of the two printed data sets describes the intended explicit method is open.
- **ARK4(3)6L[2]SA$_1$, $c_4$.** §3.2.2 lists "$c_4=61/100$"; the 2003 tableau has
  $c_4=\frac{31}{50}$, which its printed rows sum to, and the Table 5 data of the method are
  those of the 2003 tableau *(compiler check)*. Recorded on
  [Kennedy–Carpenter ARK methods](/methods/kennedy-carpenter-ark-methods.md) (Contradictions).
- **ARK4(3)6L[2]SA$_1$, embedded damping.** Table 5 prints
  $\hat R(z_{\mathrm I}\to-\infty)=0.15-0.040z_{\mathrm E}$; the 2003 App. C prints
  $-0.150-0.040z_{\mathrm E}$, and the 2003 rationals give $-0.150-0.040z_{\mathrm E}$
  *(compiler check)*. Recorded on the same page.
- **Van der Pol limit.** §5.1 prints the $\varepsilon\to0$ relation as "$1=y_1^2y_2+y_1$";
  setting the bracket of Eq. (53) to zero gives $y_2=y_1^2y_2+y_1$. §5.1 also calls Van der
  Pol's circuit "linear"; the equation is nonlinear.
- **Prediction against data.** §5.2 anticipates $h^3+\varepsilon h$ for the algebraic variable
  of "all 12 methods", while Fig. 2 shows LIRK4 (stage order 1, Table 6) at rate 2 as
  $\varepsilon\to0$ and §6.1 reports this as expected.
- Fig. 1 (left) labels a curve "ARK436L[2]SA" where the caption names
  ARK4(3)6L[1]SA$_1$. Table 5 and Table 7 head the second stability column "Min$\Re(z)$" and
  print its magnitude.
- §5 describes the convergence rate as a least-squares fit "to the appropriate error versus
  time curve"; the plotted quantity is error against step size (Figs. 2, 5, 8).
- "Yue at al." (§2.4), "Boscarono" (§6.1); refs. [15] "J.-M. Qui", [49] "diffential",
  [58] "E.J. Huug", [62] a missing comma between the first two authors.

# Notation map

| Kennedy & Carpenter (2019) | Registry ([notation](/notation.md)) | Note |
|---|---|---|
| $U$, $U^{[n]}$, $U_i$ | $y$, $y_n$, $Y_i$ | |
| $\Delta t$ | $h$ | the paper also writes $h=\Delta t$ (§5.2) |
| $F^{[\mathrm{ns}]}$, $F^{[\mathrm s]}$, $F^{[\nu]}$, $N$ | $f^{\mathrm E}$, $f^{\mathrm I}$, $f^{\{\nu\}}$, — | $N$ additive terms (ARK$_N$) |
| $a^{[E]}_{ij}$, $a^{[I]}_{ij}$, $b$, $\hat b$, $c$ | $a^{\mathrm E}_{ij}$, $a^{\mathrm I}_{ij}$, $b$, $\hat b$, $c$ | $b$, $\hat b$, $c$ shared |
| $p$, $\hat p$, $q_{so}$ | $p$, $\hat p$, $q$ | unlike the 2003 paper, $p$ is the main order |
| $\mathbf e$, $\mathbf C^{[\nu]}$ | $\mathbf 1$, $\operatorname{diag}(c)$ | |
| $\mathbf q^{[\nu]\,(k)}=A^{[\nu]}c^{k-1}-c^k/k$ | $\tau^{(k)}$ of the tableau E or I | **collision**: the source's $\tau^{(k)}_j$ are truncation coefficients |
| $\tau^{(k)}_j$, $\Phi^{(\hat p)}_{i,k}$, $\sigma$, $\alpha$ | $(\Phi(\tau)-1/\gamma(\tau))/\sigma(\tau)$, $\Phi(\tau)$, $\sigma(\tau)$, — | $\alpha$ the number of labellings |
| $A^{(p+1)}$, ${}^{[E]}A$, ${}^{[I]}A$, ${}^{[C]}A$; $\hat A$, $B$, $C$, $D$, $E$ | $\mathcal A^{(p+1)}$; $\mathcal A_{\mathrm E}$, $\mathcal A_{\mathrm I}$, $\mathcal A_{\mathrm C}$ (page-local); $\hat{\mathcal A}$, $B$, $C$, $D$, $E$ | explicit, implicit and coupling parts of the norm |
| $\widehat{\mathbf A}^{[I]}$, $\mathrm a^{[I]}$, $\widehat{\mathbf b}$, $\widehat{\mathbf c}$, $\widehat\omega=(\widehat{\mathbf A}^{[I]})^{-1}$ (wide hat) | $\tilde A$, $\tilde a$, $\tilde b$, $\tilde c$, $\tilde A^{-1}$ (page-local) | partition of the ESDIRK; the hat is the registry's embedded method |
| $\tau_{\mathrm{DAE}}=(\widehat{\mathbf b}^\top\widehat\omega\widehat\omega)_1$ | $(\tilde b^\top\tilde A^{-2})_1$ | Boscarino's condition; the name $\tau_{\mathrm{DAE}}$ is kept as a label |
| $z^{[\nu]}=\lambda^{[\nu]}\Delta t$ | $z_{\mathrm E}$, $z_{\mathrm I}$; $z^{\{\nu\}}$ for $N$ parts | |
| $P$, $Q$, $p_{i,j}$, $q_i$; $\hat P$, $\hat p_{i,j}$ | same, $\mathsf p_{ij}$, $\mathsf q_i$ (page-local); $\hat P$, $\hat{\mathsf p}_{ij}$ | sans-serif: $p$ is the order, $q$ the stage order |
| $R_{\mathrm{int}}$, $R^{(i)}_{\mathrm{int}}$, "$R^{(3,4,5)}_{\mathrm{int}}=0$" | $R^{(i)}_{\mathrm{int}}$ | stages listed in the superscript |
| $(\mathrm{Max}\Im(z^{[E]}),\mathrm{Min}\Re(z^{[E]}))$ | $(\ell_{\mathrm{im}},\ell_{\mathrm{re}})$ (page-local) | imaginary- and real-axis limits; the second printed as a magnitude |
| $\lambda$, $\lambda_v$ | $\lambda_{\mathrm{inv}}$, $\lambda_{\mathrm{visc}}$ (page-local) | as on the 2003 Source page; **collide** with the eigenvalue $\lambda$ |
| $\mathbf M^{[\mu,\nu]}$, $\mathbf M^{(i)}_{\mathrm{int}}$ | $\mathcal M^{\{\mu,\nu\}}$, $\mathcal M^{(i)}_{\mathrm{int}}$ (page-local) | **$M$ is the registry's mass matrix** |
| $\mathbf J$, $\mathbf N=\mathbf I-\Delta t\gamma\mathbf J$, $\mathbf d_{i,k}$, $\mathbf r_{i,k}$, $X_i$ | $J$, Newton matrix, — | $N$ collides with the number of additive terms |
| $\bar\alpha,\bar\beta,\bar\gamma=0.49,0.34,0.10$; $\lVert\delta^{[n+1]}\rVert_\infty/\epsilon$; $\kappa$ | $\beta_1,-\beta_2,\beta_3$ with $k=\hat p$; $\mathrm{err}_n$; $\kappa$ | as in 2003; $\epsilon$ is a relative tolerance |
| $\gamma$ | $\gamma$ | ESDIRK/SDIRK diagonal (page-local, as on the DIRK page) |
| $\varepsilon$ | $\varepsilon$ | stiffness parameter of Kaps' and Van der Pol's problems |
| ARK$p(\hat p)s$S[$q_{so}$]X$_i$ | — | 2003 naming plus a counter $i$ for several methods of one name |

# Reference list

The paper prints 66 references in numbered style ([1]–[66]). The list is merged complete
into the [bibliography](/bibliography.md) with `citedby` this slug: 37 items were already
present (among them the 2003 paper, `kennedy-2003`, and the DIRK review, `kennedy-2016`),
29 are new. Same-key collisions are resolved by suffix (`chen-2000-b`, `hairer-1978-b`,
`higueras-2009-b`, `liu-2006-b`, `zhang-2012-g`); the NASA report of the 2003 paper, ref.
[42], is its own entry `kennedy-2001`; ref. [45] is folded into `kvaerno-2000`, whose
proceedings printing has the same pages; ref. [36] is kept with its printed volume and
year. No DOIs are printed; none was added. Printed author slips are listed above.

# Pages created or updated

Ordinary single-source ingestion (2026-12-06). Created:

* [Kaps' problem](/benchmarks/kaps-problem.md)

Updated:

* [A-, L-, A(α)- and algebraic stability](/properties/a-stability.md)
* [ARKODE](/software/arkode.md)
* [Diagonally implicit Runge–Kutta methods (DIRK, SDIRK, ESDIRK)](/methods/diagonally-implicit-runge-kutta.md)
* [Differential-algebraic equations and their Runge–Kutta treatment](/definitions/differential-algebraic-equation.md)
* [Embedded Runge–Kutta pairs and the FSAL property](/methods/embedded-runge-kutta-pair.md)
* [IMEX and additive Runge–Kutta methods](/methods/imex-runge-kutta.md)
* [Internal stability of explicit Runge–Kutta methods](/definitions/internal-stability.md)
* [Kennedy–Carpenter additive Runge–Kutta methods (ARK3, ARK4, ARK5)](/methods/kennedy-carpenter-ark-methods.md)
* [Notation registry](/notation.md)
* [Order reduction](/definitions/order-reduction.md)
* [Runge–Kutta order conditions and simplifying assumptions](/results/runge-kutta-order-conditions.md)
* [Solving the stage equations of implicit Runge–Kutta methods](/methods/implicit-stage-solvers.md)
* [Stability function, stability polynomial and stability region](/definitions/stability-function.md)
* [Step-size control: error-based controllers, PID filters and CFL control](/methods/step-size-control.md)
* [Stiff accuracy](/properties/stiff-accuracy.md)
* [Van der Pol oscillator](/benchmarks/van-der-pol-oscillator.md)
