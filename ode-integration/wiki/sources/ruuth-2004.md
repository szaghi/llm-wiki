---
type: Source
title: "Ruuth & Spiteri (2004) — High-order strong-stability-preserving Runge–Kutta methods with downwind-biased spatial discretizations"
description: "Treats explicit SSP Runge–Kutta methods with downwind operators, one evaluation of the upwind or downwind operator per stage, and the effective coefficient C/s: proves that downwinding gains nothing at orders 1–3 and that no four-stage fourth-order method exists even with it, and gives the first explicit fifth-order SSP methods, SSP(7,5), SSP(8,5), SSP(9,5), found by global optimization and tested against a multistep method and Fehlberg's scheme."
resource: "doi:10.1137/S0036142902419284"
source_kind: paper
authors: [Ruuth S.J., Spiteri R.J.]
year: 2004
venue: "SIAM J. Numer. Anal. 42(3):974-996"
local_file: "/home/stefano/papers/mosaic/ode-integration/2004_Crossref_SIAM_Journal_on_Numerical_Analysis_Ruuth_High-Order_Strong-Stability-Preserving_Runge--Kutta_Methods.pdf"
tags: [ssp, explicit, downwind, order-conditions]
timestamp: 2026-12-12T10:30:00Z
---

# Summary

After [Ruuth & Spiteri (2002)](/sources/ruuth-2002.md) showed that explicit
[SSP Runge–Kutta methods](/methods/strong-stability-preserving-runge-kutta.md) with
nonnegative coefficients stop at order 4, this paper treats explicit SSP methods whose
negative coefficients multiply the downwind operator $\tilde L$ (§2). Its modelling
choice is that every stage evaluates either $f$ or $\tilde L$, never both, so that the
stage count is the number of function evaluations, the effective coefficient
$\mathcal C/s$ compares methods fairly, the method runs in Butcher form, and dissipative
differences $f-\tilde L$ never arise (§2, Def. 2.4). In this setting it proves that
downwinding does not raise the effective coefficient of the optimal methods of orders 1,
2 and 3 (§3.2) and that no four-stage fourth-order method has a positive coefficient
(§3.3), and it gives SSP(7,5), SSP(8,5) and SSP(9,5), the first explicit fifth-order SSP
methods, found with the global optimizer BARON (§3.1, §4, Tables 1–3). On Laney's
advection and Burgers tests they beat the best fifth-order SSP multistep method and, on
discontinuous data, Fehlberg's method (§5). The page
[downwind-biased SSP methods](/methods/downwind-ssp-runge-kutta.md) collects the results
and prints the coefficients.

# Version read

Version of record (SIAM J. Numer. Anal. 42(3), pp. 974–996, © 2004 SIAM), born-digital, 23
PDF pages, all read: text extraction for prose and the reference list, page images for
every equation, the Shu–Osher tableau (2.4), the proof of Thm. 3.9 and Tables 1–3 (pp.
974–975, 980–981, 985, 988–990). Received 10 December 2002, accepted in revised form 2
October 2003, published electronically 14 July 2004. Title, authors, volume, pages and the
DOI printed on page 1 match Crossref. The text layer misreads some relations (it renders
$\kappa_{ik}\ne0$ of Lemma 3.7 as "$=0$"); the page images were followed.

# Key claims

1. Strong stability is $\lVert y_{n+1}\rVert\le\lVert y_n\rVert$ in a seminorm (Def. 2.1); many optimal SSP methods of Spiteri–Ruuth agree with Kraaijevanger's optimal contractive methods, and Ferracina & Spijker show that for positive coefficients the SSP coefficient equals the contractivity radius $R(A,b)$ (§2). **Stated**
2. If forward Euler with $f$ and backward Euler with $\tilde L$ are strongly stable for $h\le h_{\mathrm{FE}}$, the Shu–Osher form is SSP for $h\le\mathcal Ch_{\mathrm{FE}}$, $\mathcal C=\min\alpha_{ik}/\lvert\beta_{ik}\rvert$, with $\tilde L$ wherever $\beta_{ik}<0$ (Thm. 2.3); the hypotheses restrict the advantage to nondissipative equations (§2). **Stated**
3. One new evaluation per stage holds iff, for each level $k$, all nonzero $\beta_{ik}$ have one sign (Eq. (2.3)); mixed levels are rewritten with extra stages, so the number of $f$ and $\tilde L$ evaluations equals the stage count "without loss of generality" (§2). **Stated**
4. $\tilde L$ costs as much as $f$; earlier studies assume that needing both at one stage doubles its cost and storage (footnote 1). **Stated**
5. Under this restriction the method runs in Butcher form with $K_i=f(\cdot)$ if $b_i\ge0$ and $\tilde L(\cdot)$ otherwise, which reduces storage for fifth-order methods; differences $f(Y)-\tilde L(Y)$, proportional to the discrete Laplacian for first-order upwinding of linear advection, "contribute to artificial dissipation and smearing" and do not arise, "leading to schemes with smaller errors and less smearing" (§2). **Stated**
6. $\mathcal C_{\mathrm{eff}}=\mathcal C/s$, $s$ the number of evaluations of $f$ and $\tilde L$ (Def. 2.4); maximizing $\mathcal C$ (or $\mathcal C_{\mathrm{eff}}$) over all $s$ sends $s\to\infty$, so optima are sought at fixed $s$ and $p$; SSP$(s,p)$ names the best known method (§2). **Stated**
7. The optimal $s$-stage second-order method of Spiteri–Ruuth has $\mathcal C=s-1$; SSP(4,3) has $\mathcal C=2$ and is optimal by the linear bound of Ruuth & Spiteri (2002); SSP(5,3), $\mathcal C\approx2.65$, is optimal because its $\mathcal C$ equals $R(A,b)$ for linear constant-coefficient problems, an argument that also covers SSP(3,3), SSP(4,3), the first- and second-order optima and SSP$(s,3)$ for $s\le9$, but "does not seem to be useful" above order 3; SSP(4,3) costs 33% more than SSP(3,3) for twice the coefficient, $\mathcal C_{\mathrm{eff}}=\frac12$ against $\frac13$ (§2). **Stated**
8. Gottlieb & Shu proved that no four-stage fourth-order method with nonnegative coefficients exists (a contractivity version appeared earlier, Kraaijevanger 1991, footnote 2); Spiteri–Ruuth's five-stage fourth-order method coincides with Kraaijevanger's optimal five-stage fourth-order contractive method; nonnegative methods stop at order 4 (Ruuth & Spiteri 2002), as do contractive ones (Kraaijevanger), so order 5 needs $\tilde L$ (§2). **Stated**
9. Shu & Osher's fifth-order SSP method was meant as the member $\sigma=\frac1{64}$, $\gamma=\frac12$ of Lawson's fifth-order family (2.4) (via p. 143 of Lambert's book) but differs from it in $a_{31}$ and $a_{32}$ and is only second order, failing $b^\top Ac=\frac16$ (§2). **Stated**
10. The design problem: maximize $z$ subject to $\alpha_{ik}\ge0$, one sign per level, $\sum_k\alpha_{ik}=1$, the order conditions on the Butcher form, $\alpha_{ik}-z\lvert\beta_{ik}\rvert\ge0$ (Eqs. (3.1)–(3.4)); Matlab's Optimization Toolbox needed hard-to-find initial guesses; BARON was faster, gave improved optima and satisfied active constraints to 15 digits; each order-5 case $s=7,8,9$ took under 90 minutes on a shared cluster of 96 dual 1.2 GHz Athlon processors (§3.1). **Shown**
11. With $\kappa_{ik}$ the stage-increment coefficients, $\kappa_{ik}=\beta_{ik}+\sum_{j=k+1}^{i-1}\alpha_{ij}\kappa_{jk}$ (Eq. (3.6)), $\operatorname{sgn}\kappa_{ik}=\operatorname{sgn}\beta_{ik}$; $\mathcal C\ge m>0$ implies $\lvert\kappa_{ik}\rvert\le1/m$ (Lemma 3.2); $\beta\le0$ at $\ell$ distinct levels implies $\mathcal C\le s-\ell$ (Lemma 3.3). **Derived**
12. The optimal $s$-stage methods of orders 1 and 2 have $\mathcal C_{\mathrm{eff}}=1$ and $\frac{s-1}s$ and are SSP$(s,1)$ and SSP$(s,2)$; downwinding cannot improve them (Thms. 3.1, 3.4). **Derived**
13. SSP(3,3) is optimal among three-stage third-order methods with $\mathcal C_{\mathrm{eff}}=\frac13$ (Thm. 3.5), and SSP(4,3) among four-stage ones (Thm. 3.6, printed with $\mathcal C_{\mathrm{eff}}=\frac23$), downwinding allowed. **Derived**
14. No four-stage explicit method of order 4 has a positive coefficient, downwinding allowed (Thm. 3.9), by Ralston's two-parameter family of four-stage fourth-order methods (general case in five regions of $(u,v)$, three special cases) and Lemmas 3.7–3.8 ($s=p$ and one sign per level make every $\kappa_{ik}$ nonzero and of that sign). Lemma 3.7 is relevant only for $s=p\le4$; $s=p>4$ is possible for linear constant-coefficient problems (footnote 3). **Derived**
15. SSP(7,5), SSP(8,5), SSP(9,5): coefficients in Butcher form to 15 digits, $\mathcal C=1.178508348471858$, $1.875684961641323$, $2.695788289294857$, "the results of extensive numerical testing", no proofs of optimality (§4, Tables 1–3). **Shown**
16. The most efficient explicit fifth-order SSP multistep method in the literature, a six-step scheme of Shu (1988) with $\tilde L$ at two levels, has $\mathcal C_{\mathrm{eff}}=0.065$; the new methods improve on it by up to 325% (§1, Eq. (1.3)). **Stated**
17. On three of Laney's problems (sinusoid and square wave under linear advection, a square wave under Burgers), periodic on $[-1,1]$, fifth-order finite-difference ENO with local Lax–Friedrichs flux splitting, $\ell_1$ errors against the effective CFL number: all SSP methods and Fehlberg's beat the multistep method by more than 350% on the smooth problem (SSP(9,5) more than 400%); on the square wave the SSP methods beat it by 200% or more (SSP(9,5) 340%) and SSP(9,5) beats Fehlberg by 40%; on Burgers by more than 350% (SSP(9,5) 575%) and SSP(9,5) beats Fehlberg by more than 150%; Dormand–Prince behaved like Fehlberg (§5, Figs. 1–3). **Shown**
18. In marginally resolved cases larger $\mathcal C_{\mathrm{eff}}$ and more stages gave larger steps; in the well-resolved case SSP and classical methods performed alike; up to order 4 downwinding gives no advantage "in a variety of cases" (§6). **Stated**

**Compiler checks** *(not in the source)*, on
[downwind-biased SSP methods](/methods/downwind-ssp-runge-kutta.md): Tables 1–3 satisfy the
order-5 conditions to $1.5\cdot10^{-15}$, each has one negative column (its $\tilde L$ stage), and
linear programming with bisection recovers the printed $\mathcal C$ to $6\cdot10^{-9}$ or better;
the Lawson family (2.4) is exactly fifth order for two parameter pairs; the printed Shu–Osher
matrix has $b^\top Ac=\frac8{45}$; Ralston's $\kappa$ family satisfies the order-4 conditions
exactly at three parameter pairs; Eq. (1.3) is exact to degree 5 and its
$\min\alpha/\lvert\beta\rvert=0.1298$ gives the printed 0.065 with two evaluations per step.

# Printed slips and inconsistencies

- **Thm. 3.6** prints $\mathcal C_{\mathrm{eff}}=\frac23$ for the optimal four-stage
  third-order method; with Def. 2.4 and $\mathcal C=2$ it is $\frac12$, the value §2 gives.
- Lemma 3.3's statement writes "$\beta_{ik}\le0$ at $\ell$ distinct stages"; the proof counts
  levels $k$ (columns), as Thm. 3.5 and 3.6 use it.
- Ref. [2] (Ferracina & Spijker) is printed "to appear"; ref. [19] is a 2003 manuscript.

# Notation map

| Ruuth & Spiteri (2004) | Registry ([notation](/notation.md)) | Note |
|---|---|---|
| $U$, $U^n$, $U^{(i)}$, $i=0..s$ | $y$, $y_n$, $Y_{i+1}$ | 0-based stages, registry 1-based |
| $F(U)$, $\tilde F(U)$ | $f(y)$, $\tilde L(y)$ | upwind- and downwind-biased semi-discretizations |
| $\Delta t$, $\Delta t_{FE}$, $\Delta x$ | $h$, $h_{\mathrm{FE}}$, $\Delta x$ | |
| $\alpha_{ik}$, $\beta_{ik}$ | $\alpha_{ij}$, $\beta_{ij}$ | indices shifted by one |
| $\kappa_{ik}$ | $a_{i+1,k+1}$ (stage-value form, $a_{s+1,j}=b_j$); $\kappa$ page-local | |
| $C$ "CFL coefficient", $C_{\mathrm{eff}}$ | $\mathcal C$, $\mathcal C_{\mathrm{eff}}$ | |
| $a(i,j)$, $b(j)$ | $a_{ij}$, $b_j$ | Tables 1–3 |
| $\gamma$, $\sigma$ (2.4) | page-local | Lawson parameters; $\gamma$ is not the tree density |
| $u$, $v$, $w$ (Thm. 3.9) | page-local | Ralston's parameters |
| $R(A,b)$ | Kraaijevanger's threshold, on the SSP page | |
| SSP$(s,p)$ | SSP$(s,p)$ | $s$ evaluations of $f$ and $\tilde L$ |
| $\alpha^n_{i+1/2}$ | page-local | flux-splitting speed, §5.2 |

# Reference list

The paper prints 26 references in numbered style ([1]–[26]). All are merged into the
[bibliography](/bibliography.md) with `citedby` this slug: 17 were already present (among them
the ingested `gottlieb-2001`, `ruuth-2002`, `shu-1988`; Lambert's book, printed with 1973,
is folded into `lambert-1972` as in earlier ingestions); 9 are new: the to-appear form of
Ferracina & Spijker (`ferracina-2004-b`, distinct from the published `ferracina-2004`),
Kraaijevanger 1986, Laney's software, Lenferink 1989, Osher & Fedkiw 2002, Ralston's 1965
book (distinct from the Ralston–Rabinowitz `ralston-2001`), Ruuth's 2003 manuscript
(`ruuth-2003`, distinct from `ruuth-2006`), Spiteri & Ruuth 2003 (`spiteri-2003`, the published
form of `spiteri-2001-b`) and Tawarmalani & Sahinidis 2002. No DOIs are printed in the list;
none was added.

# Pages created or updated

Ordinary single-source ingestion (2026-12-12). Created:

* [Downwind-biased SSP Runge–Kutta methods](/methods/downwind-ssp-runge-kutta.md)

Updated:

* [Strong-stability-preserving (SSP) Runge–Kutta methods](/methods/strong-stability-preserving-runge-kutta.md)
* [Linear advection equation](/benchmarks/linear-advection-equation.md)
* [Burgers equation](/benchmarks/burgers-equation.md)
* [Shu & Osher (1988)](/sources/shu-1988.md) (Printed slips: the fifth-order scheme)
* [Ruuth & Spiteri (2002)](/sources/ruuth-2002.md) (links to this page)
