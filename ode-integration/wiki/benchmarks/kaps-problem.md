---
type: Benchmark
title: "Kaps' problem"
description: "The singularly perturbed two-component system y1' = -(1/eps + 2) y1 + y2^2/eps, y2' = y1 - y2 - y2^2, whose exact solution y2 = exp(-t), y1 = y2^2 does not depend on eps and whose limit eps -> 0 is an index-1 DAE; the sources use it to measure order reduction of IMEX additive Runge–Kutta pairs in the differential and algebraic variables and to test multirate step-size controllers."
status: established
aliases: [Kaps problem, Kaps's problem, Dekker–Verwer experiment 7.5.2]
tags: [stiff, verification, order-reduction, imex, dae]
timestamp: 2026-12-06T12:00:00Z
---

# Kaps' problem

**Kaps' problem** is the system

$$y_1'=-\bigl(\varepsilon^{-1}+2\bigr)y_1+\varepsilon^{-1}y_2^2,\qquad y_2'=y_1-y_2-y_2^2,\qquad 0\le t\le1,$$

with $y_1(0)=y_2(0)=1$ and the exact solution $y_2=e^{-t}$, $y_1=y_2^2$ for every
$\varepsilon>0$ ([Kennedy & Carpenter (2019)](/sources/kennedy-2019.md), §5.2, Eq. (56)).
Because the exact solution is independent of $\varepsilon$, the error of a method can be
measured exactly over the whole stiffness range. As $\varepsilon\to0$ the first equation
becomes the constraint $y_1=y_2^2$ and the system the index-1
[differential-algebraic equation](/definitions/differential-algebraic-equation.md)
$y_1=y_2^2$, $y_2'=y_1-y_2-y_2^2$ (Eq. (57)); $y_1$ is the (emergent) algebraic variable,
$y_2$ the differential one. The initial values lie on the limit manifold ("equilibrium
(unperturbed) initial conditions"). Kennedy & Carpenter (2019) take it from Dekker and Verwer
(experiment 7.5.2), who give it "originally ... in a more general form by Kaps" (§5.2);
[Kennedy & Carpenter (2003)](/sources/kennedy-2003.md) (§7.1, Eq. (60)) write it as
$\varepsilon y_1'=-(1+2\varepsilon)y_1+y_2^2$, the same system.

**Splitting.** In the IMEX use the terms multiplied by $\varepsilon^{-1}$ are implicit and
the rest explicit (Kennedy & Carpenter 2019, §5.2; 2003, §7.1).

## Forms and parameters in the sources

| source | form | $\varepsilon$ | use |
|---|---|---|---|
| [Kennedy & Carpenter (2003)](/sources/kennedy-2003.md), §7.1, Eq. (60) | $\varepsilon y_1'=-(1+2\varepsilon)y_1+y_2^2$ | varied | order reduction of IMEX additive Runge–Kutta pairs against IMEX-BDF |
| [Kennedy & Carpenter (2019)](/sources/kennedy-2019.md), §5.2, Eqs. (56)–(57) | as above | varied, $\varepsilon\to0$ | convergence rate against $\varepsilon$ and error against work for twelve fourth- and fifth-order pairs |
| [Ern & Guermond (2023)](/sources/ern-2023.md), Part II §5.1 | $y_1'=-2y_1+\varepsilon^{-1}(y_2^2-y_1)$ | $1$, $10^{-6}$ | design order of invariant-domain-preserving IMEX pairs |
| [Fish & Reynolds (2023)](/sources/fish-2023.md), §4.1.3 | with $\mu=1/\varepsilon=100$ (page-local $\mu$) | $10^{-2}$ | estimators and controllers of multirate adaptivity |

Ern & Guermond's form is the same system: $-2y_1+\varepsilon^{-1}(y_2^2-y_1)=-(\varepsilon^{-1}+2)y_1+\varepsilon^{-1}y_2^2$
*(compiler check, not in the sources; recorded on
[invariant-domain preserving time stepping](/methods/invariant-domain-preserving-time-stepping.md),
where Part II takes it from Kennedy–Carpenter without naming it)*.

## Results

**Order reduction of IMEX additive pairs.** Kennedy & Carpenter (2003, §8.3a, Figs. 8–12,
Table 15) find that every IMEX additive Runge–Kutta pair of classical order above 2 loses order
at intermediate stiffness $\varepsilon\approx h$, more in the algebraic than in the differential
variable, while the IMEX-BDF schemes do not; see
[Kennedy–Carpenter ARK methods](/methods/kennedy-carpenter-ark-methods.md) and
[order reduction](/definitions/order-reduction.md). Kennedy & Carpenter (2019, §5.2) anticipate,
from Boscarino's Theorem 3.2, global errors $h^4+\varepsilon h^2$ in the differential and
$h^3+\varepsilon h$ in the algebraic variable for their fourth- and fifth-order pairs, and
present the rates on this problem as a "worst-case" for practical use (§5). Measured on it
(§6.1–6.2):

- the stage-order-1 LIRK4 of Calvo et al. converges at rate 2 in the algebraic variable as
  $\varepsilon\to0$, the SDIRK-based ARK4(3)6L[1]SA$_1$, with $C(2)$ imposed on its later
  stages, at rate 3; ARK4(3)6L[1]SA$_1$ also has the more accurate differential variable
  (Figs. 2–4);
- among four six-stage ESDIRK-based pairs the differences are "relatively subtle";
  those satisfying Boscarino's DAE condition gain a little in the algebraic variable
  (Figs. 5–7);
- ARK5(4)8L[2]SA$_2$, which satisfies that condition, converges faster in the algebraic
  variable than the 2003 pair ARK5(4)8L[2]SA$_1$ and behaves better at $\varepsilon=10^{-3}$
  (Figs. 8–10);
- in the final comparison of four pairs (Fig. 12), ARK4(3)6L[1]SA$_1$ is "uncompetitive".

Kennedy & Carpenter (2019, §6) call Kaps' problem the less demanding of their two tests; on
the [Van der Pol oscillator](/benchmarks/van-der-pol-oscillator.md) the algebraic variable
suffers "the most aggressive order reduction" (§6.2).

**Invariant-domain-preserving IMEX pairs.** Ern & Guermond (2023, Part II §5.1, Figs. 1–3)
observe design order for all their pairs at $\varepsilon=1$; at $\varepsilon=10^{-6}$ the
error of $y_1$ falls to second order for the third- and fourth-order pairs, which they place in
the pre-asymptotic range $\varepsilon<h$ (see
[IMEX Runge–Kutta methods](/methods/imex-runge-kutta.md)).

**Multirate adaptivity.** Fish & Reynolds (2023) include the problem among seven tests of
their multirate error estimators and controllers ([step-size control](/methods/step-size-control.md)).

## Qualifications

- The two Kennedy–Carpenter studies agree on the problem and on the qualitative finding (order
  loss at intermediate $\varepsilon$, worse in the algebraic variable). The 2019 paper adds a
  theoretical expectation that the 2003 paper did not attempt ("no attempt is made to
  theoretically predict the form of the global error", 2003, §8.3a). The 2019 prediction of
  $h^3+\varepsilon h$ for the algebraic variable of "all 12 methods" does not fit its own LIRK4
  result (rate 2), recorded on the [Source page](/sources/kennedy-2019.md).
- Ern & Guermond (2023, §5.1) print "$y_1(t)=e^{-t}$" for the second component (recorded on
  their Source page).

# Citations

- [Kennedy & Carpenter (2019)](/sources/kennedy-2019.md) — §5 (test philosophy, work measure), §5.2 (Eqs. (56)–(57), Boscarino prediction), §6.1 (Figs. 2–10), §6.2 (Fig. 12).
- [Kennedy & Carpenter (2003)](/sources/kennedy-2003.md) — NASA/TM-2001-211038: §7.1 (Eq. (60)), §8.3a (Figs. 8–12, Table 15).
- [Ern & Guermond (2023)](/sources/ern-2023.md) — HAL draft: Part II §5.1 (Figs. 1–3).
- [Fish & Reynolds (2023)](/sources/fish-2023.md) — arXiv v2: §4.1.3.
