---
type: Method
title: "Diagonally implicit Runge–Kutta methods (DIRK, SDIRK, ESDIRK)"
description: "Runge–Kutta methods with lower-triangular Butcher matrix, so each step solves $s$ sequential stage systems of the problem's size; covers the SDIRK, EDIRK, ESDIRK and GEDIRK subclasses, their order and stage-order limits, the tableaux used in the sources, and their cost against fully implicit methods."
status: established
aliases: [DIRK, SDIRK, ESDIRK, EDIRK, GEDIRK, singly diagonally implicit Runge–Kutta]
tags: [runge-kutta, implicit, stiff, stage-order, linear-algebra]
timestamp: 2026-12-06T12:00:00Z
---

# Diagonally implicit Runge–Kutta methods (DIRK, SDIRK, ESDIRK)

A [Runge–Kutta method](/definitions/runge-kutta-method.md) $(A,b,c)$ is
**diagonally implicit** when $a_{ij}=0$ for $j>i$ and some $a_{ii}\neq0$. Its
stages are then computed one after another,

$$Y_i-h\,a_{ii}\,f(t_n+c_ih,Y_i)=y_n+h\sum_{j<i}a_{ij}f(t_n+c_jh,Y_j),\qquad i=1,\dots,s,$$

so a step costs $s$ nonlinear systems of the dimension $d$ of the problem instead
of one coupled system of dimension $sd$
([Farrell et al. 2021](/sources/farrell-2021.md), §2.1;
[Gardner et al. 2022](/sources/gardner-2022.md), §2.5;
[Biswas et al. 2023](/sources/biswas-2023.md), §2). This is the reason DIRK methods
are the default implicit Runge–Kutta family in practice, and their weakness is the
low [stage order](/definitions/stage-order.md) the triangular structure allows.

**Butcher's semi-explicit processes.** Studying implicit Runge–Kutta processes beside
the explicit ones of the earlier tradition, [Butcher (1964)](/sources/butcher-1964.md) (§1,
p. 50) names three classes: *implicit* (full $A$), *semi-explicit*, defined by $a_{ij}=0$ for $i<j$, and
*explicit*, with $a_{ij}=0$ also for $i=j$; he does not use the term "diagonally implicit".
A semi-explicit process has $\nu(\nu+3)/2$ free parameters against $\nu(\nu+1)/2$ for an
explicit and $\nu(\nu+1)$ for an implicit one ($\nu$ his stage number), and on this count
"in some cases semi-explicit processes do not give even" a gain of one power of $h$ over
explicit ones (§1, pp. 51–52, Table 1). His example has $c=(0,\frac12,1)$, rows $(0,0,0)$,
$(\frac14,\frac14,0)$, $(0,1,0)$ and $b=(\frac16,\frac23,\frac16)$, order 4, which "appears to
have been previously overlooked even though it is of comparable accuracy and more convenient
for practical use" than the implicit order-4 process on the same abscissae (§1, p. 51).

## Subclasses

Let $\gamma$ denote a common diagonal entry, page-local (as in the Rosenbrock
family). The sources use:

- **SDIRK** (singly diagonally implicit): all $a_{ii}=\gamma$, so every stage
  system has the same matrix $I-h\gamma J$ in a Newton iteration
  ([Biswas et al. 2024](/sources/biswas-2024.md), §2.1).
- **EDIRK**: $a_{11}=0$, an explicit first stage (Biswas et al. 2024, §2.1;
  Biswas et al. 2023, §8). **ESDIRK**: an EDIRK whose other diagonal entries are
  equal ([Southworth et al. 2022](/sources/southworth-2022.md), §2.1).
  [Kennedy & Carpenter (2003)](/sources/kennedy-2003.md) (§3) choose ESDIRKs for the
  implicit part of their additive pairs because they "offer the advantages of allowing
  L-stability, stiff accuracy, and a stage-order of two", and note that SDIRKs have zero
  internal amplification at infinity at every stage while ESDIRKs generally do not (§3.1.2,
  Eq. (30); see [internal stability](/definitions/internal-stability.md)).
  [Kennedy & Carpenter (2019)](/sources/kennedy-2019.md) (§1), citing their DIRK review, call
  ESDIRKs "best" and state the design rules they follow for stage order 2: all possible stages
  internally L-stable, only the simplifying assumption $C(2)$, $\gamma$ and the eigenvalues of
  the algebraic-stability matrix minimized. Small $\gamma$ is "critical to facilitate iterative
  convergence", since $h\gamma$ enters the Newton matrix; $\gamma s_I$, with $s_I$ the number of
  implicit stages, estimates the implicit work (§2.6, §3.2.4).
- **GEDIRK** (generalized EDIRK, introduced by Biswas et al. 2024, Def. 2.1): a
  DIRK in which the first stage with $c_\ell=0$ has $a_{\ell\ell}=0$. Explicit
  methods are GEDIRKs.
- Biswas et al. (2023, 2024) allow distinct diagonal entries; their
  [high-weak-stage-order schemes](/methods/dirk-high-weak-stage-order.md) need
  $a_{11}\neq a_{22}$ and so are not SDIRK.

## Order and stage-order limits

- **Stage order.** An irreducible DIRK has stage order at most 2, and at most 1
  if $A$ is nonsingular (Biswas et al. 2023, Thm. 2.2, recalled from Ketcheson et
  al. 2020). Southworth et al. (2022, §2.1) state the same as $q=1$ for DIRK and
  $q=2$ for ESDIRK with one explicit stage. Biswas et al. (2024, Ex. 7.3) recover
  both bounds from their Lemma 3.13 with $\dim\mathcal K_q=0$ (stage order $q$ makes
  every residual $\tau^{(k)}$, $k\le q$, vanish). Kennedy & Carpenter (2003, §3.1.1) show the
  ESDIRK case directly: with $a_{21}=a_{22}=\gamma$ the second stage leaves
  $\sum_ja_{2j}c_j^2-c_2^3/3=\frac43\gamma^3\neq0$, so stage order 3 is impossible. They also
  state, citing Spijker, that an ESDIRK with stage order 2 cannot be algebraically stable
  (§3).
- **Fourth-order ESDIRKs with stage order 2.** A five-stage, stiffly accurate, L-stable
  ESDIRK of order 4 and stage order 2 needs $24\gamma^4-96\gamma^3+72\gamma^2-16\gamma+1=0$;
  the only L-stable root gives $c_2=2\gamma\approx1.1456$ and a minimum principal error norm
  of 0.03855, "approximately 15 times greater than SDIRK4". For six stages, I-stability
  requires $0.24799\le\gamma\le0.67604$ (Kennedy & Carpenter 2003, §5, Eqs. (50)–(51)).
  Kennedy & Carpenter (2019, §3.2.2, §3.3) give the same interval, to 25 digits
  ($0.2479946362\ldots\le\gamma\le0.6760423932\ldots$), as the condition for an L-stable
  stiffly accurate implicit part, and for seven-stage fifth-order ESDIRKs
  $0.1839146536\ldots\le\gamma\le0.3341423670\ldots$ (§4.2, Eq. (40)), matching the 2003
  interval $0.18391\le\gamma\le0.33414$. Internal L-stability of stage 3 forces
  $c_3=(2\pm\sqrt2)\gamma$, and internal I-stability of stage 4 bounds $c_4$ between
  $\gamma(3\pm\sqrt{3+2\sqrt3})$ (§3.2.4). A useful eight-stage fourth-order ESDIRK of an
  additive pair with $\gamma<0.1059$ was not found (§3.2.4).
- **Classical order.** $p\le s+1$ (Biswas et al. 2023, §4, recalling Hairer–Wanner
  Thm. IV.4.18), the $q_{\mathrm w}=0$ case of the DIRK
  [weak-stage-order barrier](/results/weak-stage-order-barriers.md); the bound
  comes from the real poles of the
  [stability function](/definitions/stability-function.md) (Nørsett–Wolfbrandt,
  $p\le\deg N+1$; Biswas et al. 2024, Thm. 3.7). Southworth et al. (2022, §2.1)
  put the practical maximum at $p=s$ or $s+1$ "with reasonable stability
  properties".
- **Weak stage order.** Unlike stage order, [weak stage order](/definitions/weak-stage-order.md)
  is not capped at 2: DIRK schemes with $q_{\mathrm w}=4$ and 5 exist
  ([DIRK schemes with high weak stage order](/methods/dirk-high-weak-stage-order.md)),
  within the DIRK barrier
  $\lfloor q_{\mathrm w}/2\rfloor+p\le s+1-\delta_{\mathrm{SA}}$ for non-GEDIRKs
  ($\delta_{\mathrm{SA}}=1$ for stiffly accurate methods with invertible $A$,
  page-local).
- **"Guaranteed" stage order.** [Kirby & MacLachlan (2025)](/sources/kirby-2025.md)
  (§4.2) write that DIRKs "are only guaranteed to have stage order one or two"; read as the
  upper bounds above (1 with invertible $A$, 2 with an explicit first stage) it agrees with
  Biswas et al. and Southworth et al.; nothing guarantees even these values, and weak stage
  order can exceed them (see [stage order](/definitions/stage-order.md)).
- **Symplecticity.** Southworth et al. (2022, §2.1) state that symplectic DIRK
  methods are limited to fourth order and that the known ones above second order
  have negative diagonal entries; see Qualifications.

Low stage order is what exposes DIRK methods to
[order reduction](/definitions/order-reduction.md) on stiff problems: Biswas et al.
(2023, §6) use the $q_{\mathrm w}=1$ schemes DIRK-(5,4,1) (Hairer–Wanner, Table
IV.6.5, A-stable, stiffly accurate) and DIRK-(5,5,1) (Kennedy–Carpenter 2016,
Table 24, A-stable, not stiffly accurate) as reference cases that lose order.

## Tableaux used in the sources

| method | tableau | properties | source |
|---|---|---|---|
| SDIRK2 (Alexander) | $c=(\gamma,1)$, $A=\begin{pmatrix}\gamma&0\\1-\gamma&\gamma\end{pmatrix}$, $b=(1-\gamma,\gamma)$, $\hat b=(\tfrac35,\tfrac25)$, $\gamma=1-1/\sqrt2$ | order 2, L-stable, stiffly accurate | [Roberts et al. 2021](/sources/roberts-2021.md), Eq. (5.4); [Ascher et al. 1997](/sources/ascher-1997.md), §2.5 (same $A$, $b$, $\gamma=\frac{2-\sqrt2}2$, taken from Hairer–Wanner II, p. 106) |
| two-stage order-3 SDIRK (Nørsett) | $c=(\gamma,1-\gamma)$, $A=\begin{pmatrix}\gamma&0\\1-2\gamma&\gamma\end{pmatrix}$, $b=(\tfrac12,\tfrac12)$, $\gamma=(3+\sqrt3)/6$ | order 3, algebraically stable | Roberts et al. 2021, Eq. (5.8); Ascher et al. 1997, §2.4 (taken from Hairer–Nørsett–Wanner I, p. 207: "the two-stage, third-order DIRK scheme with the best damping properties", $R(-\infty)=1-\sqrt3\approx-0.7321$) |
| SDIRK3 (Alexander) | $c=(\gamma,\tfrac{1+\gamma}2,1)$, rows $(\gamma)$, $(\tfrac{1-\gamma}2,\gamma)$, $(-\tfrac{3\gamma^2}2+4\gamma-\tfrac14,\ \tfrac{3\gamma^2}2-5\gamma+\tfrac54,\ \gamma)$; $\gamma\approx0.436$, middle root of $6\gamma^3-18\gamma^2+9\gamma-1=0$ | order 3, stiffly accurate; A-stable, hence L-stable; stage order and weak stage order 1 | Roberts et al. 2021, App. A; [Puppo et al. 2024](/sources/puppo-2024.md), §4 ($\gamma=0.4358665215$); Kirby & MacLachlan 2025, §2.3, App. A (Eq. (A.5), $\gamma$ the root of $x^3-3x^2+\tfrac32x-\tfrac16$ in $(\tfrac16,\tfrac12)$); Ascher et al. 1997, §2.7 (same table, from Hairer–Wanner II, p. 106; $\gamma=0.4358665215$, the middle root) |
| five-stage SDIRK4 (new) | $\gamma=\tfrac14$, $c=(\tfrac14,1,\tfrac25,\tfrac7{11},1)$, $b$ = last row $(\tfrac{400}{459},-\tfrac{35}{216},-\tfrac{250}{351},\tfrac{1331}{1768},\tfrac14)$ | order 4, L-stable, stiffly accurate, embedded pair | Roberts et al. 2021, App. B |
| Qin–Zhang | $c=(\tfrac14,\tfrac34)$, $A=\begin{pmatrix}\tfrac14&0\\\tfrac12&\tfrac14\end{pmatrix}$, $b=(\tfrac12,\tfrac12)$ | order 2, A-stable, symplectic | Farrell et al. 2021, Eq. (37); [Sun et al. 2022](/sources/sun-2022.md), Ex. 4.3 |
| Kraaijevanger–Spijker | $c=(\tfrac12,\tfrac32)$, $A=\begin{pmatrix}\tfrac12&0\\-\tfrac12&2\end{pmatrix}$, $b=(-\tfrac12,\tfrac32)$ | $R(z)=\frac{1-\frac32z+\frac12z^2}{1-\frac52z+z^2}$; order 1, since $b^\top c=2\neq\tfrac12$ *(compiler check)* | Sun et al. 2022, Ex. 4.4 |
| trapezoidal ESDIRK | $c=(0,1)$, $A=\begin{pmatrix}0&0\\\tfrac12&\tfrac12\end{pmatrix}$, $b=(\tfrac12,\tfrac12)$ | order 2, stiffly accurate | [Gottlieb et al. 2022](/sources/gottlieb-2022.md), §2.4 (from Kennedy–Carpenter) |
| two-stage SDIRK of H-LDIRK2 | $c=(\gamma,1-\gamma)$, $A=\begin{pmatrix}\gamma&0\\1-2\gamma&\gamma\end{pmatrix}$, $b=(\tfrac12,\tfrac12)$, $\gamma=1-1/\sqrt2$ | order 2, L-stable; the Nørsett structure with a different $\gamma$ | [Southworth et al. 2024](/sources/southworth-2024.md), §5.1 |
| DIRK of SA SSP(3,3,2) | $c=(\tfrac14,\tfrac14,1)$, rows $(\tfrac14)$, $(0,\tfrac14)$, $(\tfrac13,\tfrac13,\tfrac13)$ | order 2, stiffly accurate; diagonal $(\tfrac14,\tfrac14,\tfrac13)$, so not singly diagonal | [Boscheri & Pareschi 2021](/sources/boscheri-2021.md), Eq. (79); Southworth et al. 2024, §5.1 |
| four-stage SDIRK of the type-I third-order IMEX pairs | $c=(\gamma,\gamma,\tfrac{1+\gamma}2,1)$, rows $(\gamma)$, $(0,\gamma)$, $(0,\tfrac{1-\gamma}2,\gamma)$, $(0,b_2,b_3,\gamma)$, $\gamma\approx0.4358665215$ (the SDIRK3 value) | order 3, stiffly accurate, invertible $A$ | Boscheri & Pareschi 2021, Eq. (80); [Orlando et al. 2025b](/sources/orlando-2025-b.md), Table 20; Southworth et al. 2024, §5.1 |
| ESDIRK of Kennedy–Carpenter's third-order additive pair (ARK3(2)4L[2]SA) | $c=(0,2\gamma,\tfrac35,1)$, $\gamma=\tfrac{1767732205903}{4055673282236}\approx0.4358665215$, rows $(\gamma,\gamma)$, $(\tfrac{2746238789719}{10658868560708},-\tfrac{640167445237}{6845629431997},\gamma)$, last row $b$ | order 3, stiffly accurate, $R(\infty)=0$; L-stable, stage order 2 (Kennedy & Carpenter) | [Orlando & Bonaventura 2025](/sources/orlando-2025.md), Table 1; Orlando et al. 2025b, Table 21; [Kennedy & Carpenter 2003](/sources/kennedy-2003.md), §4, App. D |
| ESDIRK of ARK4(3)6L[2]SA | six stages, $\gamma=\tfrac14$, $c=(0,\tfrac12,\tfrac{83}{250},\tfrac{31}{50},\tfrac{17}{20},1)$, $b_2=0$ | order 4, L-stable, stiffly accurate, stage order 2 | Kennedy & Carpenter 2003, §5, App. D |
| ESDIRK of ARK5(4)8L[2]SA | eight stages, $\gamma=\tfrac{41}{200}$, $c_2=\tfrac{41}{100}$, $a_{i2}=0$ for $i\ge4$, $b_2=b_3=0$; $C(3)$ holds from stage 3 on | order 5, L-stable, stiffly accurate, stage order 2; ARKODE's default fifth-order DIRK ([Reynolds et al. 2023](/sources/reynolds-2023.md), §2.2) | Kennedy & Carpenter 2003, §6, App. D |
| ESDIRK of ARK4(3)7L[2]SA$_1$ | seven stages, $\gamma=\tfrac{1235}{10000}$, $c=(0,2\gamma,(2+\sqrt2)\gamma,\tfrac{67}{200},\tfrac3{40},\tfrac7{10},1)$, $a_{i1}=a_{i2}$, $b_1=b_2=0$ | order 4, L-stable, stiffly accurate, stage order 2, $R^{(i)}_{\mathrm{int}}(-\infty)=0$ for $i\ge3$, Boscarino's DAE condition | [Kennedy & Carpenter 2019](/sources/kennedy-2019.md), §3.2.3, Table 8 |
| ESDIRK of ARK5(4)8L[2]SA$_2$ | eight stages, $\gamma=\tfrac29$, $c_2=2\gamma$, $c_3=(2+\sqrt2)\gamma$, $c_6=\tfrac{18}{25}$, $c_7=\tfrac{191}{200}$, $a_{i1}=a_{i2}$, $b_1=b_2=0$ | order 5, L-stable, stiffly accurate, stage order 2, $R^{(i)}_{\mathrm{int}}(-\infty)=0$ for $i\ge3$, Boscarino's DAE condition | Kennedy & Carpenter 2019, §4.3, Table 8 |
| zero-padded SDIRK of ARK4(3)6L[1]SA$_{1,2,3}$ | six stages, $a_{i1}=0$, $\gamma=\tfrac14$, $c=(0,\tfrac14,\tfrac{2+\sqrt2}4,\tfrac{13-8\sqrt2}{41},\tfrac{41-9\sqrt2}{49},1)$, $b=(0,0,\tfrac{-4(-74+273\sqrt2)}{5253},\tfrac{19187-5031\sqrt2}{55284},\tfrac{116092+100113\sqrt2}{334956},\tfrac14)$ | order 4, L-stable, stiffly accurate, $C(2)$ on stages 3–5 (stage order 1), $R^{(i)}_{\mathrm{int}}(-\infty)=0$ at every stage, not I-stable at stage 4 | Kennedy & Carpenter 2019, §3.3, Eq. (38), Table 6 |
| four-stage SDIRK of ARS(4,4,3) | $\gamma=\tfrac12$, $c=(\tfrac12,\tfrac23,\tfrac12,1)$, rows $(\tfrac12)$, $(\tfrac16,\tfrac12)$, $(-\tfrac12,\tfrac12,\tfrac12)$, $(\tfrac32,-\tfrac32,\tfrac12,\tfrac12)$, $b$ = last row | order 3, L-stable, stiffly accurate | Ascher et al. 1997, §2.8 |
| SDIRK21 (Kennedy–Carpenter) | $\gamma=1-\tfrac1{\sqrt2}$, $c=(\gamma,1)$, $A=\begin{pmatrix}\gamma&0\\\tfrac1{\sqrt2}&\gamma\end{pmatrix}$, $b=(\tfrac1{\sqrt2},\gamma)$, $\hat b=(\tfrac23,\tfrac13)$ | order 2(1), L-stable, stiffly accurate; all coefficients nonnegative | [Nurkhametova et al. 2026](/sources/nurkhametova-2026.md), §4.2.1 |
| SDIRK32 (Kennedy–Carpenter) | $\gamma=\tfrac9{40}$, $c=(\tfrac9{40},\tfrac7{13},\tfrac{11}{15},1)$, $b$ = last row $(\tfrac{4032}{9943},\tfrac{6929}{15485},-\tfrac{723}{9272},\tfrac9{40})$, $a_{31}<0$ | order 3(2), L-stable, stiffly accurate | Nurkhametova et al. 2026, §4.2.2 |
| SDIRK43 (Kennedy–Carpenter) | $\gamma=\tfrac14$, $c=(\tfrac14,\tfrac9{10},\tfrac23,\tfrac35,1)$, $b$ = last row $(\tfrac{944}{1365},-\tfrac{400}{819},\tfrac{99}{35},-\tfrac{575}{252},\tfrac14)$ | order 4(3), L-stable, stiffly accurate | Nurkhametova et al. 2026, §4.2.3 |
| ESDIRK2(3), ESDIRK3(4), ESDIRK4(5) (Kværnø) | explicit first stage, diagonal $0.2928932188$, $0.43586652150846$, $0.27$; the main method is row $S$ and the embedded one row $S+1$ of one tableau, $S=3,4,6$ | orders 2, 3, 4 with embedded orders 3, 4, 5; main and embedded both stiffly accurate; $c_3\approx1.278$ in ESDIRK4(5) (row sum, compiler check) | [Pan et al. 2022](/sources/pan-2022.md), App. A (Tables A1–A4) |
| fifth-order SDIRK (Kennedy–Carpenter 2016, §7.2.2) | five stages, $\gamma=\tfrac{4024571134387}{14474071345096}\approx0.278054$, $c_2\approx1.0229$, $c_4=\tfrac3{20}$, rational entries | order 5, not stiffly accurate; the source states no stability property (A-stability, $R(\infty)\approx0$ and stage order 1 are compiler checks, below) | [Quezada de Luna & Ketcheson 2022](/sources/quezadadeluna-2022.md), Eq. (34) |
| five-stage SDIRK4 with explicit first stage | $\gamma=\tfrac14$ on stages 2–6, $c=(0,\tfrac14,\tfrac34,\tfrac{11}{20},\tfrac12,1)$ | order 4, stiffly accurate, L-stable | Orlando & Bonaventura 2025, Table 2 (implicit part of the Calvo–de Frutos–Novo pair) |

For the Kværnø tableaux as printed by Pan et al., the main rows satisfy every order
condition up to orders 2, 3, 4 and the embedded rows up to 3, 4, 5, to round-off, and
neither reaches the next order; the ESDIRK2 diagonal is $1-1/\sqrt2$ truncated to ten
digits *(compiler check of Tables A2–A4, not in the source)*. For the fifth-order SDIRK in
the printed rationals, all 17 order conditions up to order 5 hold to about $10^{-26}$ and
the row sums equal the printed $c$; $\lvert R(\mathrm iy)\rvert\le1$ on the imaginary axis,
the poles $1/\gamma$ lie in the right half-plane, and $R(\infty)\approx-3\times10^{-25}$,
consistent with an L-stable design given to rational precision *(compiler check in exact
rational arithmetic and on a sampled imaginary axis; the source states no stability
property)*. Quezada de Luna & Ketcheson (2022) use it as the high-order flux of
maximum-principle-preserving space–time flux limiting with a backward-Euler low-order
scheme (§4); see [bound-preserving flux limiting](/methods/bound-preserving-flux-limiting.md).
Kirby & MacLachlan (2025, App. A, Eq. (A.6)) print the four-stage
[high-weak-stage-order DIRK](/methods/dirk-high-weak-stage-order.md) WSODIRK433 to eight
digits: stiffly accurate, non-constant diagonal, $c_3\approx2.33$.

The Qin–Zhang tableau is two implicit-midpoint steps of size $h/2$
*(compiler check, not in the sources)*. Its stability function is
$R(z)=(1+\tfrac z2+\tfrac{z^2}{16})/(1-\tfrac z2+\tfrac{z^2}{16})$, a symmetric
rational function different from the (2,2) Padé approximant, and Sun et al. (2022,
Ex. 4.3) derive the discrete energy law
$\lVert y_{n+1}\rVert^2-\lVert y_n\rVert^2=-h\,[\![w_n]\!]^2-\tfrac1{16}h^3[\![Lw_n]\!]^2$
for $y'=Ly$ with $L$ seminegative ($[\![\cdot]\!]$ the dissipation seminorm and
$w_n=(I-\tfrac h2L+\tfrac{h^2}{16}L^2)^{-1}y_n$, both page-local). For the
Kraaijevanger–Spijker method they obtain an identity with all terms
non-positive, hence unconditional strong stability (Ex. 4.4); see
[strong stability](/properties/strong-stability.md). Farrell et al. (2021, Table 1)
find the Qin–Zhang method conserves the energy of the linear wave equation exactly,
like Gauss–Legendre.

Further DIRK tableaux appear as building blocks: the implicit table of the IMEX
pair ARS(3,4,3), an SDIRK with explicit first stage and $\gamma\approx0.4359$
([Chinomona and Reynolds 2021](/sources/chinomona-2021.md), §4.1; see
[IMEX Runge–Kutta methods](/methods/imex-runge-kutta.md)); fast-scale DIRKs of
Conde et al. and Cash in multirate methods (Chinomona and Reynolds 2021, §5.2);
and SDIRK bases of [multirate GARK methods](/methods/multirate-gark.md) (Roberts et
al. 2021, §5).

In the four-stage SDIRK row, $b_2\approx1.2084966492$ and $b_3\approx-0.6443631707$ are the
weights of ARS(3,4,3); the last two rows are the implicit parts of IMEX pairs, with an
explicit first stage padding the five-stage SDIRK4 in the last row, whose implicit rows
coincide with the five-stage L-stable SDIRK4 of Hairer and Wanner, which
[Ern & Guermond (2023)](/sources/ern-2023.md) (§4.4.2) name as the implicit part of the
Calvo–de Frutos–Novo pair. Boscheri & Pareschi (2021,
Eq. (80)) print the four-stage SDIRK with a slip in $a_{44}$, and Orlando et al. (2025b,
Table 20) pair it with an explicit companion that fails a third-order condition; see
[semi-implicit IMEX Runge–Kutta](/methods/semi-implicit-imex-runge-kutta.md).
Puppo et al. (2024, Eq. (26)) print the corrector stage of Quinpi as
$U^{(k)}+\frac{a_{kk}h}{\Delta x}\Delta\hat F^{(k)}-U^{(k-1)}=0$, the composite backward Euler
form; consistency with their DIRK (15a) requires $-y_n$ plus the earlier stage fluxes in place
of $-U^{(k-1)}$ *(compiler check of Eqs. (15a) and (26))*.

## DIRK parts of IMEX pairs

In an [IMEX pair](/methods/imex-runge-kutta.md) the implicit tableau is a DIRK, and its
structure decides the asymptotic behaviour on stiff relaxation:

- **Explicit first stage or not.** An EDIRK/ESDIRK implicit part makes the pair "type II"
  (type CK); with $a_{i1}=0$ and $b_1=0$ it is "type ARS", effectively an $(s-1)$-stage DIRK;
  an implicit first stage makes it "type I" ([Orlando & Bonaventura 2025](/sources/orlando-2025.md),
  Def. 3.1; [Hu & Shu 2025](/sources/hu-2025.md), Eq. (2.9)). For type II, stiff accuracy
  plus A-stability does not give L-stability; the extra condition is on
  [stiff accuracy](/properties/stiff-accuracy.md). Southworth et al. (2024, §5.1) choose only
  pairs whose DIRK has no explicit stage, for asymptotic-preservation reasons whose stated
  form is disputed on [asymptotic-preserving scheme](/definitions/asymptotic-preserving-scheme.md).
- **Padding.** Ascher et al. (1997, §2) pad an $s$-stage DIRK with a zero first row and
  column so that it shares the abscissae of an $(s+1)$-stage explicit method; with the
  Jacobian frozen at $t_n$ the stage matrix $I-ha_{ii}J$ is the same for every stage iff the
  diagonal is constant, and all their recommended pairs use SDIRKs. They do not expect such
  pairs to compete with SBDF on very stiff, dominant implicit terms because "the effective
  order of DIRK schemes drops to 1 for very stiff ODEs" (§1, citing Hairer–Wanner).
- **ESDIRK with shared weights.** In the Kennedy–Carpenter pairs the ESDIRK and the explicit
  method share $b$ and $c$, the ESDIRK has $a_{21}=a_{22}=\gamma$ and $c_2=2\gamma$, and its
  last row equals $b$ (Kennedy & Carpenter 2003, §3); see
  [Kennedy–Carpenter ARK methods](/methods/kennedy-carpenter-ark-methods.md).
- **Positive diagonal.** The uniform-accuracy proof of Hu & Shu (2025, Lemma 4.6) bounds
  $(I+\frac h\varepsilon A^{\mathrm I})^{-1}$ through the diagonal $1+\frac h\varepsilon a_{ii}$,
  which needs $a_{ii}>0$ on the implicit stages (a hypothesis left implicit there).
- **Linear stages.** In semi-implicit low-Mach and MHD schemes each DIRK stage is a linear
  elliptic solve, e.g. one pressure equation or two decoupled systems per stage
  ([Boscheri & Thomann 2024](/sources/boscheri-2024.md), §3.3–3.5, with the two-stage SDIRK2,
  $\gamma=1-1/\sqrt2$, of the first table row as implicit part).

## DIRKs as bases of structure-preserving and parallel schemes

- **Positivity post-processing.** The Patankar predictor–corrector of Nurkhametova et al.
  (2026, §3.3–3.4) takes a stiffly accurate SDIRK step as predictor and replaces the result by
  one linear M-matrix solve built from the clipped stages; its positivity proof needs $b\ge0$,
  and the stage variant also $a_{ij}\ge0$. In the tableaux above only SDIRK21 meets these
  conditions: SDIRK32 has a negative weight and SDIRK43 two *(compiler check of the printed
  tableaux; not discussed in the source)*. Because DIRKs have stage order $q=1$, the proven
  order of the corrected method is $\min(p,q+1)=2$ (Prop. 3.23), although slopes near 3 and 4
  are observed (Tables 4–5). See [modified Patankar methods](/methods/modified-patankar-methods.md).
- **SDC sweeps as DIRKs.** One sweep of spectral deferred correction with a lower-triangular
  preconditioner $Q_\Delta$ costs as much as a DIRK with $s=\mathsf M$ stages, and setting
  $Q_\Delta=Q=A$ for a DIRK Butcher matrix makes the sweep reproduce that DIRK, so a generic SDC
  code runs any DIRK ([Čaklović et al. 2025](/sources/caklovic-2025.md), §2, Remark 2.2). Their
  parallel SDC variants beat ESDIRK4(3)6L[2]SA of Kennedy–Carpenter on the Lorenz system and
  on Allen–Cahn under their cost model (§4.2, §4.4); see
  [deferred correction](/methods/deferred-correction.md).

## Composite backward Euler as a DIRK; DIRKs in flux form

A sequence of backward Euler sub-steps through the abscissae of a DIRK is itself a DIRK.
With sub-steps $\theta_k=c_k-c_{k-1}$ ($c_0=0$, abscissae increasing; page-local
$\theta_k$), the composite backward Euler method has the same $c$, row $k$ of $A$ equal to
$(\theta_1,\dots,\theta_k,0,\dots,0)$ and $b=(\theta_1,\dots,\theta_s)$
([Puppo et al. 2024](/sources/puppo-2024.md), §3.1, Eqs. (19), (22)). For Alexander's
SDIRK3 this gives $\theta=(\gamma,\tfrac{1-\gamma}2,\tfrac{1-\gamma}2)$ (§4). The tableau is
first order and stiffly accurate by construction, since $b$ is its last row *(compiler
remark, not in the sources)*. Puppo et al. run it as a first-order predictor
alongside SDIRK3 so that both share stage times; its stage values fix the nonlinear
reconstruction weights of the third-order stages (see
[Quinpi](/methods/quinpi.md) and [implicit stage solvers](/methods/implicit-stage-solvers.md)).
On a finite-volume semi-discretization they write the DIRK in flux form, each stage value
being $y_n$ minus $h/\Delta x$ times the $a_{ki}$-weighted sum of earlier and current
interface-flux differences (Eqs. (15a)–(15b)). Equal diagonal entries simplify the
Jacobian (§2.2), and the step is set by accuracy on the slow wave of a stiff hyperbolic
system, at Courant numbers of about 7 to 670 in their tests (§4). They note that strictly
increasing abscissae are "not necessary for our construction" (§4).

## Solving the stage systems

Because $A$ is lower triangular, the coupled stage system
$(I\otimes M-hA\otimes J)$ of a linear problem is block lower triangular; Farrell
et al. (2021, §2.3, §4.3) solve it with a multiplicative field-split
preconditioner, which is block forward substitution and exact in one iteration
when each diagonal block is solved exactly, so their software
[Irksome](/software/irksome.md) needs no special code for DIRK methods. ARKODE
poses each stage as the root-finding problem
$Y_i-h\,a_{ii}f^{\mathrm I}(t_n+c_ih,Y_i)-a_i=0$ with known data $a_i$ and solves
it with a modified or inexact Newton iteration (Gardner et al. 2022, §2.5, §6); see
[implicit stage solvers](/methods/implicit-stage-solvers.md). For SDIRK methods one
Jacobian factorization serves all stages; Roberts et al. (2021, §4) exploit this
per micro- and macro-step in multirate settings.

Kirby & MacLachlan (2025, §2.3) give [Irksome](/software/irksome.md) a dedicated DIRK path
that builds one single-stage variational problem and updates it between stages, so a
nonlinear problem becomes a sequence of decoupled nonlinear solves; for linear problems the
block-triangular system can also be solved matrix-free with one solve per diagonal block
through PETSc options. Pan et al. (2022, §2.1.4) solve each ESDIRK stage of a DG
compressible-flow solver by Jacobian-free Newton–Krylov with a Newton tolerance tied to the
embedded error estimate, and Quezada de Luna & Ketcheson (2022, App. A) precondition Newton
for WENO stages by the Jacobian of the first-order scheme scaled by $a_{mm}h$ ($m$ the stage
index); see [implicit stage solvers](/methods/implicit-stage-solvers.md).

## Cost against other implicit families

- **Against fully implicit methods.** Southworth et al. (2022, Tables 3, 5–7) count
  preconditioner applications per step for SDIRK of orders 1–4 against
  [Gauss, Radau IIA and Lobatto IIIC](/methods/fully-implicit-runge-kutta.md) with
  their block preconditioner. Fourth-order Gauss needs 36 vs 59 (Euler vortex), 244
  vs 481 (NACA0012), 161 vs 365 and 75 vs 177 (double shear layer, two Reynolds
  numbers) applications of SDIRK4; tenth-order Gauss costs slightly less than SDIRK4
  on the double shear layer. Farrell et al. (2021, §1) recall Pazner and Persson's
  finding that preconditioned Radau IIA beats DIRK methods of comparable order for
  compressible Navier–Stokes.
- **Against Radau IIA at equal stage count.** Kirby & MacLachlan (2025, §4) find DIRK run
  times very close to those of Radau IIA with the same number of stages when the fully
  implicit system is preconditioned by a Rana-type lower-triangular approximation (heat
  equation) or by stage-coupled monolithic multigrid (flow past a cylinder), and slightly
  below them on Cahn–Hilliard (monolithic multigrid), with Radau IIA
  more accurate: three- and four-stage Radau IIA lead in accuracy per run time on drag, lift
  and free energy, and WSODIRK744 is accurate but "far more expensive" (Figs. 5, 9–11, 14–15).
- **Against fully implicit–explicit methods.** On a DG advection–diffusion–reaction problem
  L-stable DIRKs with simplified Newton (LDIRK2, LDIRK3, ADIRK3, ADIRK4 of MFEM) lose in
  accuracy per wall-clock time to IMEX pairs and to the FIMEX-Radau methods, which keep the
  reaction explicit ([Buvoli & Southworth 2023](/sources/buvoli-2023.md), §6.3.2, Fig. 9;
  see [polynomial time integrators](/methods/polynomial-time-integrators.md)).
- **Implicit solves in IMEX pairs.** An SDIRK padded to $s$ stages needs one solve per
  implicit stage; the accelerated IMEX schemes of
  [Vermeire & Hedayati Nasab (2021)](/sources/vermeire-2021.md) keep the two-stage SDIRK of
  ARS(2,3,2) unchanged for any $s$ by extrapolating the inserted stages with the second
  stage derivative (§1, §3.1); see [IMEX Runge–Kutta methods](/methods/imex-runge-kutta.md).
- **Against BDF.** On a $4096^2$ heat equation with default tolerances, CVODE's
  variable-order BDF needs 84 steps and 8.8 s, ARKODE's default third-order DIRK
  148 steps and 67.3 s (Gardner et al. 2022, Table 5); the authors attribute this to
  one nonlinear solve per BDF step and order adaptivity, and the comparison is
  specific to that problem (see [CVODE](/software/cvode.md), [ARKODE](/software/arkode.md)).
- **Positivity.** On $y'=-10y^2$, $y(0)=10$, the second- and third-order
  Kennedy–Carpenter DIRK methods lose positivity for $h>1/50$ and $h>1/75$, while
  the implicit multiderivative SSP methods of Gottlieb et al. (2022, §2.4, Fig. 1)
  stay positive for all tested $h$.

## Qualifications

- Southworth et al.'s bound "symplectic DIRK methods are limited to at most 4th
  order" (2022, §2.1, citing a technical report) needs extra hypotheses. A
  composition of implicit-midpoint steps of sizes $\gamma_jh$ is a DIRK method, it
  is symplectic, and the triple-jump recursion reaches any even order
  *(compiler check, not in the sources)*; [Blanes et al. (2024)](/sources/blanes-2024.md),
  §2.1, give that recursion for any time-symmetric second-order basic method, of
  which implicit midpoint is one. Such compositions have negative step fractions
  for order $\ge3$, consistent with the negative diagonal entries Southworth et al.
  mention; see [composition methods](/methods/composition-methods.md).
- **Printed slip in Nurkhametova et al. (2026).** The printed embedded weights of SDIRK32,
  $\hat b=(\tfrac{20}{51},-\tfrac{410011317313}{22571052756900},-\tfrac{2075562131}{281561189810},\tfrac{29595333}{2429345900})$,
  sum to about 0.379, so they are mistranscribed; the main weights satisfy the order-3
  conditions *(compiler check of the printed tableau, PDF p. 28)*.
- Kirby & MacLachlan (2025, App. A) print Alexander's last coefficient as
  "$\frac32x^{-}5x+\frac54$"; $\frac32\gamma^2-5\gamma+\frac54$ is intended, as the row sum
  $-\frac32\gamma^2+4\gamma-\frac14+\frac32\gamma^2-5\gamma+\frac54+\gamma=1$ confirms *(compiler
  check)*. Quezada de Luna & Ketcheson (2022) observe rates of about 4 with their fifth-order
  SDIRK because time and space (WENO5) are refined together at $h=0.5\Delta x$; the temporal
  order is not isolated (Tables 1–2, arXiv v1 read).
- **Attributions of named tableaux.** The first three rows of the table carry the names
  Alexander and Nørsett as given by the sources cited there; Ascher et al. (1997, §2.4–2.5,
  §2.7) print the same tableaux citing only Hairer–Nørsett–Wanner (p. 207) and Hairer–Wanner
  (p. 106).
- "Maximum order $s$ or $s+1$ with reasonable stability" (Southworth et al. 2022)
  is a qualified practical statement, not a theorem; the theorem is $p\le s+1$.

# Citations

- [Biswas et al. (2023)](/sources/biswas-2023.md) — §2 Thm. 2.2; §4; §6 reference schemes; §8.
- [Biswas et al. (2024)](/sources/biswas-2024.md) — §2.1, Def. 2.1; Thms. 3.2, 3.7; Ex. 7.3.
- [Farrell et al. (2021)](/sources/farrell-2021.md) — §1; §2.1, §2.3 Eq. (33); §4.3 Eq. (37), Table 1, Listing 3.
- [Southworth et al. (2022)](/sources/southworth-2022.md) — §2.1; Tables 3, 5–7.
- [Roberts et al. (2021)](/sources/roberts-2021.md) — §4; §5 Eqs. (5.4), (5.8); Apps. A–B.
- [Gardner et al. (2022)](/sources/gardner-2022.md) — §2.3, §2.5; §5.1 Table 5; §6.
- [Gottlieb et al. (2022)](/sources/gottlieb-2022.md) — §2.4, Fig. 1.
- [Sun et al. (2022)](/sources/sun-2022.md) — Exs. 4.3–4.4.
- [Chinomona and Reynolds (2021)](/sources/chinomona-2021.md) — §4.1; §5.2.
- [Blanes et al. (2024)](/sources/blanes-2024.md) — §2.1.
- [Boscheri & Pareschi (2021)](/sources/boscheri-2021.md) — §3.4.1 (Eqs. (79)–(80)); arXiv v1.
- [Boscheri & Thomann (2024)](/sources/boscheri-2024.md) — §3.3–3.5 (Eq. (39)); arXiv v1.
- [Hu & Shu (2025)](/sources/hu-2025.md) — Eq. (2.9), Lemma 4.6; arXiv v1.
- [Southworth et al. (2024)](/sources/southworth-2024.md) — §5.1.
- [Orlando & Bonaventura (2025)](/sources/orlando-2025.md) — Def. 3.1, Tables 1–2; HAL v2.
- [Orlando et al. (2025b)](/sources/orlando-2025-b.md) — Tables 20–21; arXiv v5.
- [Puppo et al. (2024)](/sources/puppo-2024.md) — §2.2 (Eqs. (14)–(16)), §3.1 (Eqs. (19)–(24)), Eq. (26), §4 (Alexander SDIRK3).
- [Nurkhametova et al. (2026)](/sources/nurkhametova-2026.md) — §3.3–3.4, Prop. 3.23, §4.2 (SDIRK21, SDIRK32, SDIRK43 tableaux), Tables 4–5.
- [Čaklović et al. (2025)](/sources/caklovic-2025.md) — §2 (Remark 2.2), §3, §4.2, §4.4; arXiv v2.
- [Kirby & MacLachlan (2025)](/sources/kirby-2025.md) — §2.3, §4.1–4.3 (Figs. 5, 9–11, 14–15), App. A (Eqs. (A.5)–(A.6)).
- [Quezada de Luna & Ketcheson (2022)](/sources/quezadadeluna-2022.md) — arXiv v1: §4 (Eqs. (19)–(21)), Eq. (34), Tables 1–2, App. A.
- [Pan et al. (2022)](/sources/pan-2022.md) — §2.1.2, §2.1.4, App. A (Tables A1–A4).
- [Vermeire & Hedayati Nasab (2021)](/sources/vermeire-2021.md) — §1, §3.1 (Eq. (21)).
- [Buvoli & Southworth (2023)](/sources/buvoli-2023.md) — arXiv v2: §6.3.2 (Fig. 9).
- [Ern & Guermond (2023)](/sources/ern-2023.md) — HAL draft: §4.4.2 (Hairer–Wanner SDIRK as implicit part of the Calvo–de Frutos–Novo pair).
- [Butcher (1964)](/sources/butcher-1964.md) — §1 (pp. 50–52, classes, Table 1, semi-explicit example).
- [Ascher et al. (1997)](/sources/ascher-1997.md) — §1, §2 (padding, SDIRK stage operator), §2.4–2.5, §2.7–2.8.
- [Kennedy & Carpenter (2003)](/sources/kennedy-2003.md) — NASA/TM-2001-211038: §3, §3.1.1, §3.1.2 (Eq. (30)), §4–6 (Eqs. (50)–(51)), App. D.
- [Kennedy & Carpenter (2019)](/sources/kennedy-2019.md) — §1, §2.6, §3.2.2–3.2.4 (Eqs. (30), (35)), §3.3 (Eq. (38), Table 6), §4.2 (Eq. (40)), §4.3, App. A (Table 8).
- [Reynolds et al. (2023)](/sources/reynolds-2023.md) — §2.2.
