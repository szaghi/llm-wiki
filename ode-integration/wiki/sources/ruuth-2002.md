---
type: Source
title: "Ruuth & Spiteri (2002) — Two barriers on strong-stability-preserving time discretization methods"
description: "Proves two barriers for explicit SSP Runge–Kutta methods with nonnegative Shu–Osher coefficients: on linear constant-coefficient problems an s-stage method of order p has SSP coefficient at most s − p + 1, and on general nonlinear problems no such method has order above 4, because its Butcher weights are all positive while an order-5 condition forces one to be nonpositive."
resource: "doi:10.1023/A:1015156832269"
source_kind: paper
authors: [Ruuth S.J., Spiteri R.J.]
year: 2002
venue: "J. Sci. Comput. 17(1-4):211-220"
local_file: "/home/stefano/papers/mosaic/ode-integration/2002_Crossref_Journal_of_Scientific_Computing_Ruuth_Two_Barriers_on_Strong-Stability-Preserving_Time_Discretizat.pdf"
tags: [ssp, explicit, order-conditions, barrier]
timestamp: 2026-12-12T09:40:00Z
---

# Summary

A short paper with two theorems on explicit
[SSP Runge–Kutta methods](/methods/strong-stability-preserving-runge-kutta.md) written in
Shu–Osher form with all $\alpha_{ij},\beta_{ij}\ge0$ (§2, Eq. (3)). The first (§3,
Thm. 3.1) bounds the SSP coefficient on linear constant-coefficient problems by
$s-p+1$ for $s$ stages and order $p$, which contains the known optima $s$ (order 1) and
$s-1$ (order 2) and the bound 1 for $s=p$. The second (§4, Thm. 4.1) is the order
barrier: no such method has order $p>4$ on general nonlinear problems. The proof pairs a
known consequence of the [order conditions](/results/runge-kutta-order-conditions.md)
(every method of order $p>4$ has some $b_j\le0$, from the order-5 condition
$b^\top(\tau^{(2)})^2=0$ and the [stage-order](/definitions/stage-order.md) residual
$\tau^{(2)}$, which no explicit method can make vanish) with a new lemma: nonnegative Shu–Osher
coefficients force every Butcher weight $b_j>0$ (Lemma 4.2). The paper concludes that
SSP methods of order 5 and higher must use negative coefficients, i.e. the
[downwind operator](/methods/downwind-ssp-runge-kutta.md) $\tilde L$; the
authors construct such methods in [Ruuth & Spiteri (2004)](/sources/ruuth-2004.md).

# Version read

Version of record (Journal of Scientific Computing 17, Nos. 1–4, December 2002, pp. 211–220,
© 2002 Plenum Publishing Corporation), born-digital, 10 PDF pages, all read: text extraction
for prose and the reference list, page images of pp. 214–218 for every equation (the text
layer drops the $\frac12$ in $\gamma_2$ and renders $\Sigma$, $\le$, $\ge$, $\ne$,
$\Rightarrow$ as other glyphs). Received 10 September 2001, accepted in revised form 23
October 2001. Title, authors, volume, pages and year on page 1 match Crossref; the DOI is
not printed on the paper and was verified with Crossref.

# Key claims

1. A sequence $\{y_n\}$ is *strongly stable* in a norm if $\lVert y_{n+1}\rVert\le\lVert y_n\rVert$ for all $n\ge0$; the total-variation and maximum norms are the natural choices for conservation laws (Def. 2.1). **Stated**
2. The canonical SSP method is the explicit Shu–Osher form $Y^{(i)}=\sum_{k<i}\bigl(\alpha_{ik}Y^{(k)}+h\beta_{ik}L(Y^{(k)})\bigr)$, $\alpha_{ik},\beta_{ik}\ge0$, $\alpha_{ik}=0$ only if $\beta_{ik}=0$, $\sum_k\alpha_{ik}=1$; it maps to a unique Butcher array, but a Butcher array has many such forms (§2, Eq. (3)). **Stated**
3. If forward Euler is strongly stable for $h\le h_{\mathrm{FE}}$, the form with $\beta_{ik}\ge0$ is SSP for $h\le\mathcal Ch_{\mathrm{FE}}$, $\mathcal C=\min_{i,k}\alpha_{ik}/\beta_{ik}$; with $\lvert\beta_{ik}\rvert$ in the minimum the same holds when $L$ is replaced by $\tilde L$ for each $\beta_{ik}<0$, $\tilde L$ strongly stable for Euler's method "solved backwards in time" (Thm. 2.2, recalled from Shu & Osher and Gottlieb–Shu–Tadmor). **Stated**
4. **Linear barrier.** An $s$-stage, order-$p$ method of form (3) with $\alpha_{ik},\beta_{ik}\ge0$, applied to $y'=Ly$ with $L$ linear and constant, has $\mathcal C\le s-p+1$ (Thm. 3.1). The proof writes $y_{n+1}=\sum_{q=0}^sA_q(\alpha,\beta)\,(hL)^qy_n$ through polynomials $P^{k_1,\dots,k_\ell}_r(\alpha,\beta)$ of the coefficients, uses $A_q=1/q!$ for $q\le p$, and shows that $\beta_{ij}<\alpha_{ij}/(s-p+1)$ would give $A_p<\frac1pA_{p-1}=\frac1{p!}$ (pp. 214–216, Eqs. (4)–(5)). **Derived**
5. Only the tall-tree conditions $b^\top c^k=\frac1{k+1}$ ($k=0,1$) and $b^\top A^kc=\frac1{(k+2)!}$ ($k=1,\dots,p-2$) are relevant for linear constant-coefficient problems (Eqs. (6a)–(6b)). **Stated**
6. Thm. 3.1 generalizes the bound 1 of Gottlieb–Shu–Tadmor for $s=p$ on linear problems; Gottlieb & Gottlieb (to appear) give "a similar result with a different method of proof" and representations of schemes that attain the bound (§1, §3). **Stated**
7. Many-stage methods pay off: the optimal four-stage third-order method costs 33% more per step than SSPRK(3,3) for a 100% larger coefficient; the optimal methods of orders 1 and 2 and these third-order methods of Spiteri & Ruuth are optimal for nonlinear problems as well, "the optimality bounds for linear, constant-coefficient problems coincide with those for general nonlinear problems in these special cases" (§3, p. 217). **Stated**
8. **Order barrier.** There is no $s$-stage method of form (3) with $\beta_{ik}\ge0$ and order $p>4$ (Thm. 4.1). **Derived**
9. Every Runge–Kutta method of order $p>4$ has $b_j\le0$ for some $j$: with $\gamma_2=\frac12c^2-Ac$ (componentwise square; registry $-\tau^{(2)}$), one of the fifth-order conditions reads $b^\top\gamma_2^2=0$ (Eq. (9)); $\gamma_2=0$ is stage order 2, which the first stage after $Y^{(0)}$ of an explicit method cannot have, so some component of $\gamma_2$ is nonzero (p. 218, a "known result", the notation after Albrecht). **Stated**
10. With the Butcher-like coefficients $\kappa_{ik}$ of $Y^{(i)}=Y^{(0)}+h\sum_{k<i}\kappa_{ik}L(Y^{(k)})$, $\kappa_{ik}=\beta_{ik}+\sum_{j=k+1}^{i-1}\alpha_{ij}\kappa_{jk}$, and $a_{ik}=\kappa_{i-1,k-1}$, $b_k=\kappa_{s,k-1}$ (Eqs. (7)–(8)). **Stated**
11. A method of form (3) with $\alpha_{ik},\beta_{ik}\ge0$ and truly $s$ stages has $b_j>0$ for every $j$ (Lemma 4.2), proved by downward induction on $\kappa_{sl}$: assuming $\kappa_{sl}=0$ forces $\beta_{il}=0$ for all $i>l$, so stage $l$ would not enter the method (pp. 218–220, Eqs. (10)–(16)). **Derived**
12. Previous barriers recalled: the maximal coefficient of an $s$-stage first-order method is $s$ (Shu 1988, SIAM J. Sci. Statist. Comput.) and of a second-order one $s-1$ (Spiteri & Ruuth); no four-stage fourth-order method with nonnegative coefficients exists (Gottlieb & Shu 1998), whose fourth-order method needs "two additional evaluations" of $\tilde L$, which "typically leads to sub-optimal efficiency both in terms of the effective CFL coefficient and memory usage"; Spiteri & Ruuth give a five-stage fourth-order method with positive coefficients and results up to eight stages (§1). **Stated**
13. The order barrier "forces research into high-order SSPRK methods to focus on including negative coefficients" (§4). **Stated**

**Compiler check** *(not in the source)*. Eq. (9) follows from three order-5 conditions:
$b^\top\gamma_2^2=\frac14b^\top c^4-b^\top\bigl(c^2\cdot Ac\bigr)+b^\top(Ac)^2
=\frac14\cdot\frac15-\frac1{10}+\frac1{20}=0$.

# Printed slips and inconsistencies

- **Effective coefficient.** §3 (p. 217) gives "$C_{\mathrm{eff}}=3/2$ for SSPRK(4,3) versus
  $C_{\mathrm{eff}}=1$ for SSPRK(3,3)" without defining the normalization; with
  $\mathcal C/s$ (the registry's, and the authors' own Def. 2.4 in
  [Ruuth & Spiteri 2004](/sources/ruuth-2004.md)) the values are $\frac12$ and $\frac13$.
  The ratio, 1.5, is the same.
- The abstract and §1 speak of "positive coefficients"; Thms. 3.1, 4.1 and Lemma 4.2 assume
  $\alpha_{ik},\beta_{ik}\ge0$.
- p. 218: the stage-order statement counts "the $i=1$ stage" from $Y^{(0)}$, i.e. the
  second Butcher stage; the condition "$s\ge4$" attached to $\gamma_2$ is printed without
  explanation.
- Refs. [8], [9] are unpublished manuscripts; the 2004 paper of the same authors cites them
  as published (SIAM J. Numer. Anal. 40 (2002), with "time discretization methods" in the
  title, and Math. Comput. Simulation 62 (2003)).

# Notation map

| Ruuth & Spiteri (2002) | Registry ([notation](/notation.md)) | Note |
|---|---|---|
| $U$, $U^n$, $U^{(i)}$, $\dot U=L(U)$ | $y$, $y_n$, $Y^{(i)}$ (Shu–Osher stage), $y'=f(y)$ | the paper's $L$ is the (nonlinear) semi-discrete operator; the registry's $L$ is the linear operator of $y'=Ly$ (Thm. 3.1), so the claims keep $L$ |
| $\Delta t$, $\Delta t_{FE}$ | $h$, $h_{\mathrm{FE}}$ | |
| $\alpha_{ik}$, $\beta_{ik}$ | $\alpha_{ij}$, $\beta_{ij}$ | Shu–Osher form |
| $C$ "CFL coefficient" | $\mathcal C$ SSP coefficient | |
| $\tilde L$ | $\tilde L$ | downwind operator |
| $\kappa_{ik}$ | $\kappa_{ik}$ (page-local) | Butcher-like coefficients of the stage increments |
| $a_{ik}$, $b_k$, $c$, $c^0$ | $a_{ij}$, $b_j$, $c$, $\mathbf 1$ | |
| $\gamma_2=\frac12c^2-Ac$ | $-\tau^{(2)}$ | sign only; $\gamma$ is the registry's tree density |
| $P_r^{k_1,\dots,k_\ell}(\alpha,\beta)$, $A_q(\alpha,\beta)$, $E_{k_q}$ | page-local | coefficients of $(hL)^q$ in the linear case; $A_q$ is not the Butcher matrix |
| $s$, $p$ | $s$, $p$ | stages, order |

# Reference list

The paper prints 9 references in numbered style ([1]–[9]). All are merged into the
[bibliography](/bibliography.md) with `citedby` this slug: six were already present
(`albrecht-1996`, `gottlieb-1998`, `gottlieb-2001`, `hairer-1987`, `shu-1988-b`, and
`shu-1988`, the Shu–Osher paper, matched by venue as in earlier ingestions); three are new:
Gottlieb & Gottlieb "to appear" (`gottlieb-2001-c`) and the two Spiteri & Ruuth manuscripts
under review (`spiteri-2001`, `spiteri-2001-b`), kept distinct from their published forms.
No DOIs are printed; none was added.

# Pages created or updated

Ordinary single-source ingestion (2026-12-12). Updated:

* [Strong-stability-preserving (SSP) Runge–Kutta methods](/methods/strong-stability-preserving-runge-kutta.md)
* [Runge–Kutta order conditions and simplifying assumptions](/results/runge-kutta-order-conditions.md)
