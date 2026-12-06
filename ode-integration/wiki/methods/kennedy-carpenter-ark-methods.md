---
type: Method
title: "Kennedy–Carpenter additive Runge–Kutta methods (ARK3, ARK4, ARK5)"
description: "The IMEX additive Runge–Kutta pairs of Kennedy and Carpenter: an explicit method coupled to an L-stable, stiffly accurate, stage-order-2 ESDIRK with shared weights and abscissae; the 2003 pairs of orders 3, 4, 5 and the 2019 fourth- and fifth-order variants, among them ARK4(3)7L[2]SA1 and ARK5(4)8L[2]SA2; design conditions, printed coefficients, stability data, stiffness leakage and order-reduction tests."
status: established
aliases: ["ARK3(2)4L[2]SA", "ARK4(3)6L[2]SA", "ARK5(4)8L[2]SA", "ARK4(3)6L[2]SA1", "ARK5(4)8L[2]SA1", "ARK4(3)7L[2]SA1", "ARK5(4)8L[2]SA2", "ARK4(3)6L[1]SA", "Kennedy–Carpenter ARK"]
tags: [imex, runge-kutta, stiff, implicit, explicit, step-size-control]
timestamp: 2026-12-06T12:00:00Z
---

# Kennedy–Carpenter additive Runge–Kutta methods (ARK3, ARK4, ARK5)

[Kennedy & Carpenter (2003)](/sources/kennedy-2003.md) construct three
[IMEX additive Runge–Kutta](/methods/imex-runge-kutta.md) pairs for
$y'=f^{\mathrm E}(y)+f^{\mathrm I}(y)$, written for method-of-lines
convection–diffusion–reaction systems with convection and diffusion in the nonstiff
$f^{\mathrm E}$ and the chemistry in the stiff $f^{\mathrm I}$ (§1, §3). Each pair couples an
explicit Runge–Kutta method (ERK) with an
[ESDIRK](/methods/diagonally-implicit-runge-kutta.md), a diagonally implicit method with an
explicit first stage and constant diagonal $\gamma=a^{\mathrm I}_{ii}$, $i\ge2$. The two
tableaux share weights, embedded weights and abscissae:
$b^{\mathrm E}=b^{\mathrm I}=b$, $\hat b^{\mathrm E}=\hat b^{\mathrm I}=\hat b$,
$c^{\mathrm E}=c^{\mathrm I}=c$. The implicit part is L-stable,
[stiffly accurate](/properties/stiff-accuracy.md) and has
[stage order](/definitions/stage-order.md) 2, and the pairs couple without coupling error
up to their full order 3, 4 and 5 (§4–6, App. B). Every pair carries an
[embedded method](/methods/embedded-runge-kutta-pair.md) one order lower and a
[dense output](/methods/dense-output.md). The version read is the NASA Technical Memorandum
NASA/TM-2001-211038; section, equation, table and appendix numbers below are those of the TM.
The three pairs are the IMEX defaults of [ARKODE](/software/arkode.md)
([Reynolds et al. 2023](/sources/reynolds-2023.md), §2.2).
[Kennedy & Carpenter (2019)](/sources/kennedy-2019.md) rename the 2003 fourth- and fifth-order
pairs ARK4(3)6L[2]SA$_1$ and ARK5(4)8L[2]SA$_1$, build further fourth- and fifth-order pairs of
the same class and recommend two of them, ARK4(3)7L[2]SA$_1$ and ARK5(4)8L[2]SA$_2$ (section
"The 2019 pairs" below).

## Structure and naming

With step $h$ and stage values $Y_i$, the scheme is the additive Runge–Kutta step of
[IMEX Runge–Kutta](/methods/imex-runge-kutta.md) with shared $b$ and $c$ (Kennedy & Carpenter
2003, Eqs. (3)–(4), (24)). The two tableaux have the form (§3, p. 12)

$$\begin{array}{c|ccccc}
0&0&&&&\\
2\gamma&2\gamma&0&&&\\
c_3&a^{\mathrm E}_{31}&a^{\mathrm E}_{32}&0&&\\
\vdots&\vdots&&&\ddots&\\
1&a^{\mathrm E}_{s1}&\cdots&&a^{\mathrm E}_{s,s-1}&0\\\hline
&b_1&\cdots&&b_{s-1}&b_s
\end{array}\qquad
\begin{array}{c|ccccc}
0&0&&&&\\
2\gamma&\gamma&\gamma&&&\\
c_3&a^{\mathrm I}_{31}&a^{\mathrm I}_{32}&\gamma&&\\
\vdots&\vdots&&&\ddots&\\
1&b_1&\cdots&&b_{s-1}&\gamma\\\hline
&b_1&\cdots&&b_{s-1}&\gamma
\end{array}$$

so the first stage is $Y_1=y_n$, every later stage needs one solve with the matrix
$I-h\gamma J^{\mathrm I}$ ($J^{\mathrm I}$ the Jacobian of $f^{\mathrm I}$, page-local), and the
last implicit row equals $b$ (stiff accuracy). Counting coefficients, the ERK has $s(s+1)/2$
and the ESDIRK $(s^2+s+2)/2$; sharing $b$ and $c$ removes $2s-1$, and stiff accuracy leaves
$s^2-2s+2$ free parameters (§3).

The name **ARK$p(\hat p)s$S[$q$]X** follows the Dormand–Prince convention: main order $p$,
embedded order $\hat p$, $s$ stages, stability label S ("L": the additive method is
L-stable), stage order $q$ of the implicit part in brackets, and other properties X ("SA":
stiffly accurate) (§3; the paper writes $q$ for the main and $p$ for the embedded order).
Kennedy & Carpenter (2019, §2.1) keep the convention, write $p$ and $\hat p$ for the orders, and
number several methods of one name with a subscript $i$ (ARK$p(\hat p)s$S[$q$]X$_i$); the label
L[1] marks the SDIRK-based pairs of stage order 1.

## Design conditions

- **Coupling.** With $b^{\mathrm E}=b^{\mathrm I}$ and $c^{\mathrm E}=c^{\mathrm I}$, a
  2-additive method has 0, 0, 0, 2, 13, 63, 272 coupling conditions at orders 1–7
  (Table 4); without either simplification the coupling is error-free only to first order
  (§2.1.2). The two coupling conditions at order 4 are those listed on
  [IMEX Runge–Kutta](/methods/imex-runge-kutta.md).
- **Simplifying assumptions.** Imposing the column assumption $D(1)$ on both tableaux
  forces $b_s\gamma=b_s(1-c_s)$ and $0=b_s(1-c_s)$ at $j=s$, so $D(1)$ can hold for one
  method only, and with stiff accuracy ($c_s=1$) only for the ERK (Eq. (25)). Stage order 3
  is impossible for the ESDIRK: the second stage leaves the residual
  $\sum_ja^{\mathrm I}_{2j}c_j^2-c_2^3/3=\tfrac43\gamma^3\neq0$ (§3.1.1).
- **L-stability of the pair.** On $y'=\lambda_{\mathrm E}y+\lambda_{\mathrm I}y$ with
  $z_{\mathrm E}=h\lambda_{\mathrm E}$, $z_{\mathrm I}=h\lambda_{\mathrm I}$ (page-local) the
  step multiplies $y_n$ by
  $$R(z_{\mathrm E},z_{\mathrm I})=\frac{\det\bigl(I-z_{\mathrm E}A^{\mathrm E}-z_{\mathrm I}A^{\mathrm I}+(z_{\mathrm E}+z_{\mathrm I})\mathbf 1b^\top\bigr)}{\det\bigl(I-z_{\mathrm I}A^{\mathrm I}\bigr)},\qquad \det\bigl(I-z_{\mathrm I}A^{\mathrm I}\bigr)=(1-\gamma z_{\mathrm I})^{s-1}$$
  (Eqs. (26)–(28)). Write $\mathsf p_{ij}$ (page-local) for the coefficient of
  $z_{\mathrm I}^{\,i}z_{\mathrm E}^{\,j}$ in the numerator. The limit
  $z_{\mathrm I}\to-\infty$ vanishes for every $z_{\mathrm E}$ only if
  $\mathsf p_{s,0}=\mathsf p_{s-1,0}=\mathsf p_{s-1,1}=0$ (Eq. (31)). Stiff accuracy gives
  $\mathsf p_{s,0}=0$, the explicit first stage gives $\mathsf p_{s-1,0}=0$, and
  $\mathsf p_{s-1,1}=0$ is an extra coupling condition. Kennedy & Carpenter state that
  "several of the methods given by Ascher et al. and Griepentrog do not account for this"
  (§3.1.2); see the stability comparison below.
- **I-stability** of the ESDIRK is checked with the E-polynomial
  $E(y)=Q(iy)Q(-iy)-P(iy)P(-iy)\ge0$, $R=P/Q$ its stability function (Eq. (29)).
- **Free parameters** are spent on the principal error norm $\mathcal A^{(p+1)}$, the 2-norm of
  the order-$(p+1)$ truncation-error coefficients over all bicoloured trees (Eq. (10)), on
  the embedded-quality ratios $B$, $C$, $E$ and the largest coefficient $D$ ("usually kept
  less than 20") (§2.1.3), and on the explicit stability limits $\lambda_{\mathrm{inv}}$
  (imaginary axis) and $\lambda_{\mathrm{visc}}$ (negative real axis), which set the convective
  step $h\approx\lambda_{\mathrm{inv}}\Delta x/(u+a)$ and the diffusive step
  $h\approx\lambda_{\mathrm{visc}}\Delta x^2/\mu$ (§3.2.3, Eq. (45)); $\lambda_{\mathrm{inv}}$,
  $\lambda_{\mathrm{visc}}$, flow speed $u$, sound speed $a$ and viscosity $\mu$ are page-local
  (the paper writes $\lambda$, $\lambda_v$ and $\nu$, which the registry reserves for the
  eigenvalue and the Courant number).

## The three pairs

**ARK3(2)4L[2]SA** (§4, Eqs. (47)–(49); App. D). Four stages; $\gamma$ is the root
$\approx0.43586652150845899941601$ of $6\gamma^3-18\gamma^2+9\gamma-1=0$, the only one that
gives an I-stable ESDIRK; $c_3=\frac35$ and the fourth-order ERK elementary weight of the
chain tree are the optimization parameters. The same cubic and root fix the diagonal of the
implicit part of ARS(3,4,3) in [Ascher et al. (1997)](/sources/ascher-1997.md) (§2.7),
who call it the middle root. Coefficients as printed:

- $c=\bigl(0,\ \frac{1767732205903}{2027836641118},\ \frac35,\ 1\bigr)$, $\gamma=\frac{1767732205903}{4055673282236}$;
- $A^{\mathrm E}$: $a_{21}=\frac{1767732205903}{2027836641118}$;
  $a_{31}=\frac{5535828885825}{10492691773637}$, $a_{32}=\frac{788022342437}{10882634858940}$;
  $a_{41}=\frac{6485989280629}{16251701735622}$, $a_{42}=-\frac{4246266847089}{9704473918619}$,
  $a_{43}=\frac{10755448449292}{10357097424841}$;
- $A^{\mathrm I}$: row 2 $(\gamma,\gamma)$; row 3
  $\bigl(\frac{2746238789719}{10658868560708},\ -\frac{640167445237}{6845629431997},\ \gamma\bigr)$;
  row 4 $=b$;
- $b=\bigl(\frac{1471266399579}{7840856788654},\ -\frac{4482444167858}{7529755066697},\ \frac{11266239266428}{11593286722821},\ \gamma\bigr)$;
- $\hat b=\bigl(\frac{2756255671327}{12835298489170},\ -\frac{10771552573575}{22201958757719},\ \frac{9247589265047}{10645013368117},\ \frac{2193209047091}{5459859503100}\bigr)$.

**ARK4(3)6L[2]SA** (§5, Eqs. (52)–(55); App. D). Six stages, $\gamma=\frac14$,
$c=\bigl(0,\frac12,\frac{83}{250},\frac{31}{50},\frac{17}{20},1\bigr)$, $b_2=\hat b_2=0$:

- $A^{\mathrm E}$: $a_{21}=\frac12$; $a_{31}=\frac{13861}{62500}$, $a_{32}=\frac{6889}{62500}$;
  $a_{41}=-\frac{116923316275}{2393684061468}$, $a_{42}=-\frac{2731218467317}{15368042101831}$,
  $a_{43}=\frac{9408046702089}{11113171139209}$;
  $a_{51}=-\frac{451086348788}{2902428689909}$, $a_{52}=-\frac{2682348792572}{7519795681897}$,
  $a_{53}=\frac{12662868775082}{11960479115383}$, $a_{54}=\frac{3355817975965}{11060851509271}$;
  $a_{61}=\frac{647845179188}{3216320057751}$, $a_{62}=\frac{73281519250}{8382639484533}$,
  $a_{63}=\frac{552539513391}{3454668386233}$, $a_{64}=\frac{3354512671639}{8306763924573}$,
  $a_{65}=\frac{4040}{17871}$;
- $A^{\mathrm I}$ (diagonal $\frac14$ from row 2): row 2 $(\frac14,\frac14)$; row 3
  $(\frac{8611}{62500},-\frac{1743}{31250},\frac14)$; row 4
  $(\frac{5012029}{34652500},-\frac{654441}{2922500},\frac{174375}{388108},\frac14)$; row 5
  $(\frac{15267082809}{155376265600},-\frac{71443401}{120774400},\frac{730878875}{902184768},\frac{2285395}{8070912},\frac14)$;
  row 6 $=b$;
- $b=\bigl(\frac{82889}{524892},\ 0,\ \frac{15625}{83664},\ \frac{69875}{102672},\ -\frac{2260}{8211},\ \frac14\bigr)$;
- $\hat b=\bigl(\frac{4586570599}{29645900160},\ 0,\ \frac{178811875}{945068544},\ \frac{814220225}{1159782912},\ -\frac{3700637}{11593932},\ \frac{61727}{225920}\bigr)$.

Before it, Kennedy & Carpenter show that a five-stage, stage-order-2, stiffly accurate,
L-stable ESDIRK of order 4 needs $24\gamma^4-96\gamma^3+72\gamma^2-16\gamma+1=0$, whose only
L-stable root gives $c_2=2\gamma\approx1.1456$ and a minimum principal error
$\mathcal A^{(5)}=0.03855$, "approximately 15 times greater than SDIRK4"; a five-stage 4(2)
pair built anyway has $\mathcal A^{(5)}=0.07664$. For six stages, I-stability requires
$0.24799\le\gamma\le0.67604$ (§5, Eqs. (50)–(51)).

**ARK5(4)8L[2]SA** (§6, Eqs. (58)–(59); App. D). Eight stages, $\gamma=\frac{41}{200}$, with
$C(3)$ on the ESDIRK from stage 3 on, $C(2)$ on both tableaux, $D(1)$ on the ERK, zero
second-column entries below row 3 in both tableaux, and $b_2=b_3=\hat b_2=\hat b_3=0$:

- $c=\bigl(0,\ \frac{41}{100},\ \frac{2935347310677}{11292855782101},\ \frac{1426016391358}{7196633302097},\ \frac{92}{100},\ \frac{24}{100},\ \frac35,\ 1\bigr)$;
- $A^{\mathrm E}$: $a_{21}=\frac{41}{100}$;
  $a_{31}=\frac{367902744464}{2072280473677}$, $a_{32}=\frac{677623207551}{8224143866563}$;
  $a_{41}=\frac{1268023523408}{10340822734521}$, $a_{43}=\frac{1029933939417}{13636558850479}$;
  $a_{51}=\frac{14463281900351}{6315353703477}$, $a_{53}=\frac{66114435211212}{5879490589093}$,
  $a_{54}=-\frac{54053170152839}{4284798021562}$;
  $a_{61}=\frac{14090043504691}{34967701212078}$, $a_{63}=\frac{15191511035443}{11219624916014}$,
  $a_{64}=-\frac{18461159152457}{12425892160975}$, $a_{65}=-\frac{281667163811}{9011619295870}$;
  $a_{71}=\frac{19230459214898}{13134317526959}$, $a_{73}=\frac{21275331358303}{2942455364971}$,
  $a_{74}=-\frac{38145345988419}{4862620318723}$, $a_{75}=a_{76}=-\frac18$;
  $a_{81}=-\frac{19977161125411}{11928030595625}$, $a_{83}=-\frac{40795976796054}{6384907823539}$,
  $a_{84}=\frac{177454434618887}{12078138498510}$, $a_{85}=\frac{782672205425}{8267701900261}$,
  $a_{86}=-\frac{69563011059811}{9646580694205}$, $a_{87}=\frac{7356628210526}{4942186776405}$;
  $a_{i2}=0$ for $i\ge4$;
- $A^{\mathrm I}$ (diagonal $\frac{41}{200}$ from row 2, $a^{\mathrm I}_{i2}=0$ for $i\ge4$):
  row 2 $(\frac{41}{200},\frac{41}{200})$;
  row 3 $(\frac{41}{400},-\frac{567603406766}{11931857230679},\frac{41}{200})$;
  row 4 $(\frac{683785636431}{9252920307686},0,-\frac{110385047103}{1367015193373},\frac{41}{200})$;
  row 5 $(\frac{3016520224154}{10081342136671},0,\frac{30586259806659}{12414158314087},-\frac{22760509404356}{11113319521817},\frac{41}{200})$;
  row 6 $(\frac{218866479029}{1489978393911},0,\frac{638256894668}{5436446318841},-\frac{1179710474555}{5321154724896},-\frac{60928119172}{8023461067671},\frac{41}{200})$;
  row 7 $(\frac{1020004230633}{5715676835656},0,\frac{25762820946817}{25263940353407},-\frac{2161375909145}{9755907335909},-\frac{211217309593}{5846859502534},-\frac{4269925059573}{7827059040749},\frac{41}{200})$;
  row 8 $=b$;
- $b=\bigl(-\frac{872700587467}{9133579230613},\ 0,\ 0,\ \frac{22348218063261}{9555858737531},\ -\frac{1143369518992}{8141816002931},\ -\frac{39379526789629}{19018526304540},\ \frac{32727382324388}{42900044865799},\ \frac{41}{200}\bigr)$;
- $\hat b=\bigl(-\frac{975461918565}{9796059967033},\ 0,\ 0,\ \frac{78070527104295}{32432590147079},\ -\frac{548382580838}{3424219808633},\ -\frac{33438840321285}{15594753105479},\ \frac{3629800801594}{4656183773603},\ \frac{4035322873751}{18575991585200}\bigr)$.

A seven-stage fifth-order pair needs $0.18391\le\gamma\le0.33414$ for L-stability, and the
authors "have been unable to find any promising solutions" (§6, Eqs. (56)–(57)); "better
5(4) pairs probably require nine-stages" (§6). The printed rationals of all three pairs
satisfy the row sums $A^{\mathrm E}\mathbf 1=A^{\mathrm I}\mathbf 1=c$ and the bicoloured order
conditions to the stated orders *(compiler check, not in the sources: exact rational
arithmetic on the App. D entries)*.

Dense output: second order for ARK3(2)4L[2]SA, second and third order for ARK4(3)6L[2]SA,
third order for ARK5(4)8L[2]SA; a fourth-order dense output for the last is not possible
(§5–6, App. D). The second-order output is chosen for extrapolation (stability of the
extrapolant), the third-order one for interpolation (§5, Tables 5–7).

## Properties

From Kennedy & Carpenter (2003, App. B–C; Table 14, $s_I$ the number of implicit stages):

| pair | $(s,s_I)$ | $\mathcal A^{(p+1)}$ | $(\lambda_{\mathrm{inv}},\lambda_{\mathrm{visc}})$ | $\mathrm{CFL}/s_I$ inviscid / viscous | $D$ | embedded $\hat R(z_{\mathrm E},-\infty)$ |
|---|---|---|---|---|---|---|
| ARK3(2)4L[2]SA | (4,3) | 0.07217 | (1.24, 0.92) | 0.413 / 0.307 | 1.038 | $-0.075-0.087z_{\mathrm E}$ |
| ARK4(3)6L[2]SA | (6,5) | 0.01224 | (2.01, 1.06) | 0.402 / 0.212 | 1.059 | $-0.150-0.040z_{\mathrm E}$ |
| ARK5(4)8L[2]SA | (8,7) | 0.006988 | (0.43, 0.67) | 0.061 / 0.096 | 14.69 | $+0.200+0.286z_{\mathrm E}$ |

All three main methods are A-stable with $R(z_{\mathrm E},-\infty)=0$ and stiffly accurate;
the embedded methods are A-stable but not stiffly accurate (App. C). The §6 text gives
$(0.43,0.96)$ for ARK5(4)8L[2]SA; see Qualifications. For comparison, App. B lists
Ascher (2,3,3) with $\mathcal A^{(4)}=0.2064$ and $R(z_{\mathrm E},-\infty)=-0.732(1+z_{\mathrm E})$,
Ascher (3,4,3) with $R(z_{\mathrm E},-\infty)=0.106z_{\mathrm E}$, and Calvo's LIRK4 with
$\mathcal A^{(5)}=0.03919$ and $D=14.17$. [Ascher et al. (1997)](/sources/ascher-1997.md)
(§2.5–2.8) call the implicit parts of their (2,3,2), (2,2,2), (3,4,3) and (4,4,3) pairs
L-stable and rate the pairs on an advection–diffusion test equation
([IMEX Runge–Kutta](/methods/imex-runge-kutta.md)).

**Quadratic invariants.** An additive method conserves linear invariants only with
$b^{\mathrm E}=b^{\mathrm I}$, and certain quadratic ones only if in addition
$\mathcal M_{ij}=b_ia^{\mathrm I}_{ij}+b_ja^{\mathrm E}_{ji}-b_ib_j=0$
(page-local matrix; the paper writes $M^{[E,I]}$, and the registry reserves $M$ for the mass matrix) (§2.1.6, §3.1.3, Eqs. (20), (32)). None of the
three pairs makes it vanish; its printed norm is 1.203, 0.6684, 13.443 (App. B).

**Internal stability.** The ESDIRK stage values have
$R^{(i)}_{\mathrm{int}}(-\infty)=+1,-1,-0.806$ (stages 1–3 of ARK3(2)4L[2]SA),
$+1,-1,-0.774,-0.083,-0.157$ (ARK4(3)6L[2]SA) and
$+1,-1,-0.732,-0.649,+0.856,-0.967,-0.353$ (ARK5(4)8L[2]SA), all of modulus at most 1,
against $-2.464$ and $-4.909$ at the last internal stage of Griepentrog's three- and
four-stage methods (Tables 10, 12); see [internal stability](/definitions/internal-stability.md).

## Tests

Kennedy & Carpenter test on Kaps' problem, the [Van der Pol oscillator](/benchmarks/van-der-pol-oscillator.md),
Pareschi and Russo's problem and a one-dimensional Mach-5 hydrogen–oxygen reacting shock
(§7), comparing 37 existing and new IMEX additive pairs and the IMEX-BDF schemes SBDF2–4 (§8).

- **Stiffness leakage.** Kennedy & Carpenter define it as stiffness that "would leak out of
  the stiff terms and stiffen the nonstiff terms", seen as a maximum stable Courant number
  that falls as the reaction stiffness $\varepsilon^{-1}$ grows; it is "catastrophic" when the
  step falls in direct proportion to the stiffness (§8.1). With equilibrium initial data the
  new pairs show little leakage, while Zhong's ASIRK-3A, Yoh's SIRK-3A, LSSIRK-3A and
  LSSIRK-4A and Shen's ASIRK-3A fall from 0.36–0.57 to 0.0 as the stiffness grows by $10^6$
  (Table 8, whose columns are headed $\varepsilon=10^0,10^2,10^4,10^6$, while Tables 9, 11 and 13
  head theirs $\varepsilon=10^0$ and negative powers of ten). With nonequilibrium initial data and exothermic chemistry
  all additive pairs leak at fixed step (ARK3(2)4L[2]SA 0.57 at $\varepsilon=1$ to 0.001 at
  $10^{-7}$; ARK4(3)6L[2]SA 0.67 to 0.001), while SBDF2/3/4 show insignificant leakage
  (Tables 11, 13); with step-size control the three new pairs pass the transient (§8.1).
- **Accuracy and efficiency.** On the reacting-shock problem ARK3(2)4L[2]SA and Ascher et
  al.'s (2,3,3) are the most efficient third-order pairs (Fig. 2), and "ARK4(3)6L[2]SA would
  appear to be the most efficient high-order IMEX additive Runge-Kutta method of which we are
  aware for this problem" (§8.2, Fig. 3). The fifth-order result is called "disappointing"
  (§9). SBDF3 and SBDF4 are slightly more efficient but have no error estimate or step-size
  control (§8.2, §9); see [IMEX linear multistep methods](/methods/imex-linear-multistep-methods.md).
- **Order reduction.** On Kaps', Van der Pol and Pareschi–Russo problems every additive
  pair of classical order above 2 loses order at intermediate stiffness $\varepsilon\approx h$,
  while the SBDF schemes do not (§8.3a, Figs. 8–12). Empirical error forms for
  $\varepsilon\le\mathrm{const}\cdot h$ (Table 15):

  | pair | ESDIRK alone, differential / algebraic | IMEX, differential / algebraic |
  |---|---|---|
  | ARK3(2)4L[2]SA | $h^3+\varepsilon h^3$ / $h^3+\varepsilon h^2$ | $h^3+\varepsilon h^2$ / $h^2+\varepsilon h$ |
  | ARK4(3)6L[2]SA | $h^4+\varepsilon h^3$ / $h^4+\varepsilon h^2$ | $h^4+\varepsilon h^2$ / $h^3+\varepsilon h$ |
  | ARK5(4)8L[2]SA | $h^4+\varepsilon h^3$ / $h^4+\varepsilon h^2$ | $h^4+\varepsilon h^2$ / $h^3+\varepsilon h$ |

  Stage order 2 "does not translate into higher order-of-accuracy for the differential
  variables for any of the IMEX schemes"; ARK5(4)8L[2]SA behaves like a fourth-order scheme
  under stiffness, which the authors leave unexplained, and "no attempt is made to
  theoretically predict the form of the global error of IMEX ARK$_2$ methods" (§8.3a). See
  [order reduction](/definitions/order-reduction.md).
- **Step-size control.** Among I, PI, PID and predictive (PC) controllers, PC is ineffective,
  I marginal, and PI and PID guide the integration through the Van der Pol boundary layers
  and the chemical equilibration, PID best (§8.4). The chosen gains $k_I=0.25$, $k_P=0.14$,
  $k_D=0.10$ give exponents $0.49/\hat p$, $0.34/\hat p$, $0.10/\hat p$ on the three most recent
  error estimates (§3.2.3, Eqs. (41)–(43)); see [step-size control](/methods/step-size-control.md).
- **Stage predictors.** Extrapolating the previous step's dense output to the new stage
  times as Newton starting values gives a uniform speedup for $\varepsilon=1$ to $10^{-6}$
  (§3.2.2, §8.5, Table 16); see [implicit stage solvers](/methods/implicit-stage-solvers.md).

## The 2019 pairs

[Kennedy & Carpenter (2019)](/sources/kennedy-2019.md) revisit the class at orders 4 and 5 with
the same structure (shared $b$, $\hat b$, $c$; stiffly accurate implicit part; explicit part
not stiffly accurate, which "is so expensive in terms of design flexibility", §2.1) and new
design rules (§1–2):

- **Row simplifying assumption only.** $C(2)$ on implicit stages $2,\dots,s$ and on explicit
  stages $3,\dots,s$; the explicit second stage cannot satisfy it ($a^{\mathrm E}_{21}=c_2$),
  so $b_2=0$ removes its residual from the order conditions (§2.2, Tables 2–4). With shared
  $b$ and $c$ the coupling conditions number $2,13,63,272$ at orders $4,5,6,7$, as in 2003.
- **Internal L-stability.** $R^{(i)}_{\mathrm{int}}(-\infty)=0$ on as many ESDIRK stages as
  possible; stage 2, with row $(\gamma,\gamma)$, has $R^{(2)}_{\mathrm{int}}(z)=(1+\gamma z)/(1-\gamma z)\to-1$
  in every pair of this form *(compiler check, not in the source; Tables 5–7 print $-1.0$)*. The authors expect this to
  limit stiffness leakage (§2.4, §3.2.2); see [internal stability](/definitions/internal-stability.md).
- **Coupling term.** $\mathsf p_{s-1,1}=0$ as in 2003, so that $R(z_{\mathrm E},-\infty)=0$
  (Eq. (17)).
- **Boscarino's DAE condition.** $(\tilde b^\top\tilde A^{-2})_1=0$, with $\tilde A$ the
  lower-right $(s-1)\times(s-1)$ block of $A^{\mathrm I}$ and $\tilde b=(b_2,\dots,b_s)$
  (page-local; the paper calls it $\tau_{\mathrm{DAE}}=0$), for the emergent algebraic variable
  (Eq. (9)); see [DAEs](/definitions/differential-algebraic-equation.md).
- **Small $\gamma$.** For the Newton matrix $I-h\gamma J$ (§2.6); $\gamma s_I$ estimates the
  implicit work ([implicit stage solvers](/methods/implicit-stage-solvers.md)).
- **Algebraic stability.** Small negative eigenvalues of the algebraic-stability matrices of
  the ESDIRK and of the pair (Eqs. (20)–(22)); see [algebraic stability](/properties/a-stability.md).

**Variants built (§3–4).** The five-stage fourth-order ESDIRK pair is fully determined
($\gamma\approx0.5728$, $\mathcal A^{(5)}=0.1814$, $c_3\approx-0.379$, unstable internal
stages) and rejected (§3.2.1). Six stages leave two ESDIRK parameters, so at most two of small
$\gamma$, the DAE condition and internal L-stability of stages 3–5 can be had: besides the
2003 pair (SA$_1$: $\gamma=\frac14$, neither of the other two), SA$_2$ has internal L-stability
with $\gamma=\frac14$, SA$_3$ internal L-stability and the DAE condition at the price of
$\gamma\approx0.5124$ and $c_2\approx1.025$, $c_3\approx1.749$ ("useful only as a testing
tool"), SA$_4$ the DAE condition with $\gamma=\frac14$ (§3.2.2). Seven stages allow all three:
ARK4(3)7L[2]SA$_1$ (§3.2.3). An eight-stage pair with $\gamma<0.1059$ "probably doesn't exist"
in useful form (§3.2.4). Three SDIRK-based pairs ARK4(3)6L[1]SA$_{1,2,3}$ (stage order 1,
$C(2)$ on the later stages, one shared SDIRK with $\gamma=\frac14$) improve on Calvo et al.'s
LIRK4 (§3.3). At order 5, a seven-stage 5(3) pair ARK5(3)7L[2]SA$_1$ ($\gamma=\frac{23}{125}$,
coefficients not printed) is "not realistically a viable method", and the eight-stage
ARK5(4)8L[2]SA$_2$ satisfies 57 conditions with 63 parameters (§4.2–4.3).

**Properties** (Tables 5–7; $(\ell_{\mathrm{im}},\ell_{\mathrm{re}})$ are the imaginary- and
real-axis limits of the explicit main and embedded stability regions, page-local, the second
printed as a magnitude; $\mathcal M$ the algebraic-stability matrix, page-local; $R^{(i)}_{\mathrm{int}}$
for $i\ge3$):

| pair | $\gamma$ | $\mathcal A^{(p+1)}$ | $(\ell_{\mathrm{im}},\ell_{\mathrm{re}})$ main; embedded | $\tau_{\mathrm{DAE}}$ | $D$ | min eig $\mathcal M$ ESDIRK / pair | $R^{(i)}_{\mathrm{int}}(-\infty)$, $i\ge3$ | $\hat R(z_{\mathrm E},-\infty)$ |
|---|---|---|---|---|---|---|---|---|
| ARK4(3)6L[2]SA$_1$ (2003) | 0.25 | 0.01224 | (4.001, 4.234); (3.861, 4.378) | −1.286 | 1.06 | −0.492 / −1.34 | −0.774, −0.083, −0.157, 0 | $0.15-0.040z_{\mathrm E}$ (as printed) |
| ARK4(3)6L[2]SA$_2$ | 0.25 | 0.01471 | (4.001, 4.234); (2.436, 5.020) | 7.495 | 1.23 | −0.419 / −1.15 | 0 (stage 4 not I-stable) | $0.5+0.470z_{\mathrm E}$ |
| ARK4(3)6L[2]SA$_3$ | 0.5124 | 0.07587 | (4.001, 4.234); (2.868, 3.302) | 0 | 1.75 | −1.86 / −4.39 | 0 | $-0.25+0.055z_{\mathrm E}$ |
| ARK4(3)6L[2]SA$_4$ | 0.25 | 0.01644 | (4.001, 4.234); (0.000, 4.088) | 0 | 1.35 | −1.59 / −3.50 | −0.633, −0.128, −0.063, −0.0 | $-0.25+0.008z_{\mathrm E}$ |
| **ARK4(3)7L[2]SA$_1$** | 0.1235 | 0.00348 | (4.695, 6.762); (4.768, 4.825) | 0 | 7.36 | −0.384 / −2.24 | 0 | $0.0-0.056z_{\mathrm E}$ |
| ARK4(3)6L[1]SA$_1$ | 0.25 | 0.01428 | (4.001, 4.234); (2.441, 5.014) | −0.25 | 1.46 | −0.471 / −1.46 | 0 (stage 4 not I-stable) | $0.5+0.460z_{\mathrm E}$ |
| LIRK4 (Calvo et al.) | 0.25 | 0.03919 | (0.000, 3.406); — | −0.25 | 14.17 | −112.091 / −1.15 | 0 | no embedding |
| ARK5(3)7L[2]SA$_1$ | 0.184 | 0.00705 | (0.000, 5.934); (0.000, 5.493) | 13.5 | 10.3 | −41.5 / −117. | −0.523, −0.399, −0.106, +0.201, 0 | $0.00+0.00z_{\mathrm E}$ |
| ARK5(4)8L[2]SA$_1$ (2003) | 0.205 | 0.00699 | (0.795, 3.828); (0.000, 4.262) | 13.7 | 14.7 | −10.7 / −28.8 | −0.732, −0.649, +0.856, −0.967, −0.353, 0 | $0.20+0.286z_{\mathrm E}$ |
| **ARK5(4)8L[2]SA$_2$** | 0.222 | 0.00415 | (2.997, 2.877); (3.209, 3.078) (as printed) | 0.0 | 1.29 | −0.303 / −0.777 | 0 | $0.25+0.248z_{\mathrm E}$ |

All are I-stable, stiffly accurate, $R(z_{\mathrm I}\to-\infty)=0$, with $C(2)$ on the stated
stages; ARK4(3)6L[1]SA$_{2,3}$ differ from SA$_1$ only in the explicit part and embedding
($\mathcal A^{(5)}=0.01498$, $0.01739$). The SDIRK pairs and LIRK4 have
$R^{(i)}_{\mathrm{int}}(-\infty)=0$ at every stage; LIRK4 alone is I-stable on every stage
(§3.3). The 2003 values agree with the 2003 paper where it gives them: $\mathcal A^{(5)}$, $D$, the internal stability values and, for ARK5(4)8L[2]SA$_1$, $\hat R$;
LIRK4's $\mathcal A^{(5)}=0.03919$ and $D=14.17$ also match 2003 App. B. Two entries disagree
(see Contradictions).

**ARK4(3)7L[2]SA$_1$** (§3.2.3, Eqs. (32)–(34); App. A, Table 8). Seven stages,
$\gamma=\frac{1235}{10000}$, $c_3=(2+\sqrt2)\gamma$, $c_4=\frac{67}{200}$, $c_5=\frac3{40}$,
$c_6=\frac7{10}$; the explicit stability polynomial has
$b^\top(A^{\mathrm E})^kc=\frac1{135},\frac1{990},\frac1{14200}$ for $k=3,4,5$ (a "balanced
linear stability envelope"); internally L-stable from stage 3 on and satisfying the DAE
condition. Against ARK4(3)6L[2]SA$_1$ it is "10.2% more accuracy efficient" and 0.6% and 36.9%
more stability efficient on the imaginary and real axes (Shampine's measures), with $\gamma$
halved; $\gamma s_I=0.741$ against $1.25$ (§3.2.3–3.2.4). Coefficients as printed, with the
relations (A.1) $a^{\mathrm I}_{i1}=a^{\mathrm I}_{i2}$, $b_1=b_2$, $\hat b_1=\hat b_2$,
$a^{\mathrm E}_{21}=c_2$, $a^{\mathrm E}_{s1}=a^{\mathrm E}_{s2}$, $c_1=0$, $c_s=1$:

- $\gamma=\frac{247}{2000}$ (printed $\frac{1235}{10000}$); $c=\bigl(0,\ \frac{247}{1000},\ \frac{4276536705230}{10142255878289},\ \frac{67}{200},\ \frac{3}{40},\ \frac{7}{10},\ 1\bigr)$, $c_2=2\gamma$;
- $A^{\mathrm E}$: $a_{21}=c_2$; $a_{31}=\frac{247}{4000}, a_{32}=\frac{2694949928731}{7487940209513}$; $a_{41}=\frac{464650059369}{8764239774964}, a_{42}=\frac{878889893998}{2444806327765}, a_{43}=-\frac{952945855348}{12294611323341}$; $a_{51}=\frac{476636172619}{8159180917465}, a_{52}=-\frac{1271469283451}{7793814740893}, a_{53}=-\frac{859560642026}{4356155882851}, a_{54}=\frac{1723805262919}{4571918432560}$; $a_{61}=\frac{6338158500785}{11769362343261}, a_{62}=-\frac{4970555480458}{10924838743837}, a_{63}=\frac{3326578051521}{2647936831840}, a_{64}=-\frac{880713585975}{1841400956686}, a_{65}=-\frac{1428733748635}{8843423958496}$; $a_{72}=\frac{760814592956}{3276306540349}, a_{73}=-\frac{47223648122716}{6934462133451}, a_{74}=\frac{71187472546993}{9669769126921}, a_{75}=-\frac{13330509492149}{9695768672337}, a_{76}=\frac{11565764226357}{8513123442827}$; $a_{71}=a_{72}$;
- $A^{\mathrm I}$ (diagonal $\gamma$ from row 2, $a^{\mathrm I}_{i1}=a^{\mathrm I}_{i2}$, row 2 $(\gamma,\gamma)$): $a_{32}=\frac{624185399699}{4186980696204}$; $a_{42}=\frac{1258591069120}{10082082980243}, a_{43}=-\frac{322722984531}{8455138723562}$; $a_{52}=-\frac{436103496990}{5971407786587}, a_{53}=-\frac{2689175662187}{11046760208243}, a_{54}=\frac{4431412449334}{12995360898505}$; $a_{62}=-\frac{2207373168298}{14430576638973}, a_{63}=\frac{242511121179}{3358618340039}, a_{64}=\frac{3145666661981}{7780404714551}, a_{65}=\frac{5882073923981}{14490790706663}$; row 7 $=b$;
- $b=\bigl(0,\ 0,\ \frac{9164257142617}{17756377923965},\ -\frac{10812980402763}{74029279521829},\ \frac{1335994250573}{5691609445217},\ \frac{2273837961795}{8368240463276},\ \gamma\bigr)$;
- $\hat b=\bigl(0,\ 0,\ \frac{4469248916618}{8635866897933},\ -\frac{621260224600}{4094290005349},\ \frac{696572312987}{2942599194819},\ \frac{1532940081127}{5565293938103},\ \frac{2441}{20000}\bigr)$.

**ARK5(4)8L[2]SA$_2$** (§4.3, Eqs. (45)–(52); App. A, Table 8). Eight stages,
$\gamma=\frac29$, $c_3=(2+\sqrt2)\gamma$, $c_6=\frac{18}{25}$, $c_7=\frac{191}{200}$, internally
L-stable from stage 3 on and satisfying the DAE condition. Several design iterations raised
$\gamma$ until the ESDIRK admitted a usable explicit method; the explicit part is optimized for
error, not for a large stability region, which "we suspect" would "ruin the overall method"
(§4.3). The embedding has $\hat R(z_{\mathrm I}\to-\infty)=\frac14$ at $z_{\mathrm E}=0$ so
that main and embedded methods do not "collide", and is fourth order because the two remaining
embedded conditions "vanish as a consequence of" the DAE condition (Eqs. (47)–(49)); its
stability region "fully engulfs" the main one in the left half-plane (§6, Fig. 1). "At least on
paper, ARK5(4)8L[2]SA$_2$ is a vastly improved method over ARK5(4)8L[2]SA$_1$" (§4.3).
Coefficients as printed (same relations, $b_8=\gamma$):

- $\gamma=\frac{2}{9}$; $c=\bigl(0,\ \frac{4}{9},\ \frac{6456083330201}{8509243623797},\ \frac{1632083962415}{14158861528103},\ \frac{6365430648612}{17842476412687},\ \frac{18}{25},\ \frac{191}{200},\ 1\bigr)$, $c_2=2\gamma$;
- $A^{\mathrm E}$: $a_{21}=c_2$; $a_{31}=\frac{1}{9}, a_{32}=\frac{1183333538310}{1827251437969}$; $a_{41}=\frac{895379019517}{9750411845327}, a_{42}=\frac{477606656805}{13473228687314}, a_{43}=-\frac{112564739183}{9373365219272}$; $a_{51}=-\frac{4458043123994}{13015289567637}, a_{52}=-\frac{2500665203865}{9342069639922}, a_{53}=\frac{983347055801}{8893519644487}, a_{54}=\frac{2185051477207}{2551468980502}$; $a_{61}=-\frac{167316361917}{17121522574472}, a_{62}=\frac{1605541814917}{7619724128744}, a_{63}=\frac{991021770328}{13052792161721}, a_{64}=\frac{2342280609577}{11279663441611}, a_{65}=\frac{3012424348531}{12792462456678}$; $a_{71}=\frac{6680998715867}{14310383562358}, a_{72}=\frac{5029118570809}{3897454228471}, a_{73}=\frac{2415062538259}{6382199904604}, a_{74}=-\frac{3924368632305}{6964820224454}, a_{75}=-\frac{4331110370267}{15021686902756}, a_{76}=-\frac{3944303808049}{11994238218192}$; $a_{82}=\frac{2193717860234}{3570523412979}, a_{83}=\frac{5952760925747}{18750164281544}, a_{84}=-\frac{4412967128996}{6196664114337}, a_{85}=\frac{4151782504231}{36106512998704}, a_{86}=\frac{572599549169}{6265429158920}, a_{87}=-\frac{457874356192}{11306498036315}$; $a_{81}=a_{82}$;
- $A^{\mathrm I}$ (diagonal $\gamma$ from row 2, $a^{\mathrm I}_{i1}=a^{\mathrm I}_{i2}$, row 2 $(\gamma,\gamma)$): $a_{32}=\frac{2366667076620}{8822750406821}$; $a_{42}=-\frac{257962897183}{4451812247028}, a_{43}=\frac{128530224461}{14379561246022}$; $a_{52}=-\frac{486229321650}{11227943450093}, a_{53}=-\frac{225633144460}{6633558740617}, a_{54}=\frac{1741320951451}{6824444397158}$; $a_{62}=\frac{621307788657}{4714163060173}, a_{63}=-\frac{125196015625}{3866852212004}, a_{64}=\frac{940440206406}{7593089888465}, a_{65}=\frac{961109811699}{6734810228204}$; $a_{72}=\frac{2036305566805}{6583108094622}, a_{73}=-\frac{3039402635899}{4450598839912}, a_{74}=-\frac{1829510709469}{31102090912115}, a_{75}=-\frac{286320471013}{6931253422520}, a_{76}=\frac{8651533662697}{9642993110008}$; row 8 $=b$;
- $b=\bigl(0,\ 0,\ \frac{3517720773327}{20256071687669},\ \frac{4569610470461}{17934693873752},\ \frac{2819471173109}{11655438449929},\ \frac{3296210113763}{10722700128969},\ -\frac{1142099968913}{5710983926999},\ \gamma\bigr)$;
- $\hat b=\bigl(0,\ 0,\ \frac{520639020421}{8300446712847},\ \frac{4550235134915}{17827758688493},\ \frac{1482366381361}{6201654941325},\ \frac{5551607622171}{13911031047899},\ -\frac{5266607656330}{36788968843917},\ \frac{1074053359553}{5740751784926}\bigr)$.

The printed rationals of both pairs satisfy the row sums, $C(2)$ on the stated stages and all
bicoloured order conditions to orders 4 and 5 (embeddings 3 and 4) to about $10^{-26}$, and give
$R^{(2)}_{\mathrm{int}}(-\infty)=-1$, $R^{(i)}_{\mathrm{int}}(-\infty)=0$ for $i\ge3$,
$\mathsf p_{s,0}=\mathsf p_{s-1,0}=\mathsf p_{s-1,1}=0$, the DAE condition, and the explicit and
implicit error norms, $D$ and $\hat R$ of Tables 5 and 7 *(compiler check, not in the source:
exact rational arithmetic on the Table 8 entries)*. For ARK4(3)7L[2]SA$_1$ they also give the
printed stability limits; for ARK5(4)8L[2]SA$_2$ they do not (Qualifications).

**Tests** (§5–6). On [Kaps' problem](/benchmarks/kaps-problem.md) the twelve methods "basically
perform as expected" and are reduced to four: ARK4(3)6L[1]SA$_1$ improves the algebraic-variable
rate of LIRK4 from 2 to 3 (Figs. 2–4); among the six-stage ESDIRK pairs the differences are
subtle, the DAE condition "may add more value" than internal L-stability of stages 3–5, but
SA$_4$'s embedded method has a near-zero imaginary-axis limit that "could compromise the error
estimate" (Figs. 5–7); ARK5(4)8L[2]SA$_2$ beats ARK5(4)8L[2]SA$_1$ in the algebraic variable
(Figs. 8–10). On Kaps' and the [Van der Pol](/benchmarks/van-der-pol-oscillator.md) problems
(Figs. 11–12) ARK4(3)6L[1]SA$_1$ is "uncompetitive" and ARK4(3)6L[2]SA$_4$ has "noticable
deficiencies", leaving ARK4(3)7L[2]SA$_1$, "the best fourth-order method in this study", and
ARK5(4)8L[2]SA$_2$, suited to "mildly stiff problems with tight error tolerances" (abstract,
§6.2, §7). Van der Pol gives the strongest order reduction of the algebraic variable; by
Boscarino's theory all twelve are "anticipated" to show $h^4+\varepsilon h^2$ and
$h^3+\varepsilon h$ in the differential and algebraic variables (§5.2), which matches the 2003
Table 15 forms of the IMEX ARK4 and ARK5 pairs above and accounts for the fourth-order behaviour
of ARK5(4)8L[2]SA$_1$ that the 2003 paper left unexplained *(compiler observation)*; see
[order reduction](/definitions/order-reduction.md). The 2019 paper assesses the 2003 fifth-order
pair as having "many shortcomings including stiffness leakage on problems with significant
stiffness" (§4.1).

## Later use in the sources

ARKODE ships the three pairs and ARK4(3)7L[2]SA1, the seven-stage pair of Kennedy & Carpenter
(2019) above; the ESDIRK of ARK5(4)8L[2]SA is ARKODE's default fifth-order DIRK
(Reynolds et al. 2023, §2.2). [Orlando et al. (2025b)](/sources/orlando-2025-b.md) (Table 23)
use a seven-stage type-II fourth-order pair attributed to Kennedy and Carpenter (2019) with
$\gamma=\frac{247}{2000}$, the diagonal of ARK4(3)7L[2]SA$_1$ ($\frac{1235}{10000}=\frac{247}{2000}$;
the identification by $\gamma$ and stage count is a *compiler check, not in the sources*). The third-order pair is the IMEX scheme of
[Orlando & Bonaventura (2025)](/sources/orlando-2025.md) (Table 1) and
[Orlando et al. (2025b)](/sources/orlando-2025-b.md) (Table 21), both attributing it to
Kennedy and Carpenter. Their diagonal $\gamma=\frac{1767732205903}{4055673282236}$ and
abscissae $c=(0,2\gamma,\frac35,1)$ are those of App. D; for the sign of $a^{\mathrm I}_{32}$,
printed without the minus in Orlando & Bonaventura's Table 1, see
[IMEX Runge–Kutta](/methods/imex-runge-kutta.md) (Qualifications): with the App. D entries
and a plus sign row 3 sums to $0.25765+0.09351+0.43587=0.78703$, the sum recorded for that
table *(compiler check, not in the sources)*.
[Biswas & Ketcheson (2023)](/sources/biswas-2023-b.md) (§6) relax ARK3(2)4L[2]SA and
ARK4(3)6L[2]SA for the energy of KdV, and
[Kang & Constantinescu (2022)](/sources/kang-2022.md) relax Kennedy–Carpenter ARK methods
on Burgers ([relaxation Runge–Kutta](/methods/relaxation-runge-kutta.md)).
[Roberts et al. (2021)](/sources/roberts-2021.md) (§6.2) use ARK4(3)6L[2]SA as an IMEX
baseline for [multirate GARK](/methods/multirate-gark.md) methods, and
[González-Tabernero et al. (2024)](/sources/gonzaleztabernero-2024.md) as a fourth-order
integrator in boundary-treatment tests
([Runge–Kutta stage boundary treatment](/methods/runge-kutta-stage-boundary-treatment.md)).

## Qualifications

- **Printed stability limits of ARK5(4)8L[2]SA.** The §6 text prints
  $(\lambda,\lambda_v)=(0.43,0.96)$, App. B $(0.43,0.67)$; Table 14 gives a viscous
  $\mathrm{CFL}/s_I=0.096$ with $s_I=7$, and $0.67/7=0.096$ while $0.96/7=0.137$ *(compiler
  check, not in the sources)*. The paper's $(\lambda,\lambda_v)$ are
  $(\lambda_{\mathrm{inv}},\lambda_{\mathrm{visc}})$ here. The table above uses the App. B value. Kennedy &
  Carpenter (2019) bear on the choice; see Contradictions.
- **Normalization of the controller exponents.** The I controller is written with exponent
  $1/(\hat p+1)$, the PI, PID and PC controllers with $1/\hat p$, $\hat p$ the embedded order
  (Eqs. (39)–(42)). Comparisons of gain triples across sources depend on this choice.
- **Scope of the tests.** The leakage and efficiency rankings come from one reacting-shock
  problem at fixed Courant number and three small singular-perturbation problems (§7–8), and
  the controller ranking from two problems (§8.4).
- An ESDIRK with stage order 2 cannot be algebraically stable, which the paper states citing
  Spijker without proof (§3).
- **Stability data of ARK5(4)8L[2]SA$_2$ as printed in 2019.** With the Table 8 coefficients,
  which reproduce Table 7's error norms, $D$, $\hat R$, internal stability values and DAE
  condition, the explicit tall-tree values are $b^\top(A^{\mathrm E})^{4,5,6}c\approx
  \frac1{2320.7},-\frac1{22905},-\frac1{484764}$ instead of Eq. (51)'s
  $\frac1{611.03},\frac1{1798.65},\frac1{3184.68}$, the real-axis limit of the explicit
  method is $3.855$ instead of $2.877$, and $\lvert R(\mathrm iy)\rvert$ exceeds 1 by up to
  $7.7\times10^{-3}$ for $0<y<3.4$, so no tolerance recovers the printed $2.997$; Fig. 1 shows
  the printed limits *(compiler check, not in the source)*. Eq. (52) for the embedding does not
  match either. The table above keeps the printed values; which data set describes the intended
  explicit method is open.
- **Five-stage fourth-order pairs.** Both papers find the same five-stage ESDIRK diagonal
  ($c_2=2\gamma\approx1.1456$; $\gamma=0.57281606\ldots$ in 2019) but report different pairs
  built on it: $\mathcal A^{(5)}=0.07664$ for a 4(2) pair (2003, §5) and $0.1814$ for the 4(2)
  pair fully determined by the 2019 conditions, which include $C(2)$ on explicit stages 3–5,
  $b_2=0$ and $\mathsf p_{4,1}=0$ (2019, §3.2.1, Eq. (27)). The constraint sets differ, so the
  numbers describe different pairs; both papers reject the five-stage design.
- **Scope of the 2019 tests.** The ranking of the twelve methods rests on two two-component
  singular-perturbation problems, which the authors say "are not necessarily useful in
  distinguishing the practical utility differences between several well-designed methods"
  (§5), and the preference for the DAE condition over internal L-stability is stated "with less
  than absolute conviction" (§6.1). No stiffness-leakage test is repeated, although leakage is
  the stated reason for internal L-stability and for discarding ARK5(4)8L[2]SA$_1$.

## Contradictions

**Abscissa $c_4$ of ARK4(3)6L[2]SA.** *Open.* Kennedy & Carpenter (2003, App. D) print
$c=(0,\frac12,\frac{83}{250},\frac{31}{50},\frac{17}{20},1)$; Kennedy & Carpenter (2019,
§3.2.2) state that ARK4(3)6L[2]SA$_1$ "enforces $\gamma=1/4$, $c_3=332/1000$, $c_4=61/100$,
$c_5=85/100$". The 2003 explicit and implicit rows sum to $\frac{31}{50}$ at stage 4, and the
2019 Table 5 stability limits $(4.001,4.234)$ and embedded limits $(3.861,4.378)$ are those of
the 2003 rationals *(compiler check, not in the sources)*, so the 2019 value reads as a slip;
no source says so. Decision left to the human.

**Embedded damping of ARK4(3)6L[2]SA.** *Open.* Kennedy & Carpenter (2003, App. C) give
$\hat R(z_{\mathrm E},-\infty)=-0.150-0.040z_{\mathrm E}$; Kennedy & Carpenter (2019, Table 5)
print $0.15-0.040z_{\mathrm E}$ for ARK4(3)6L[2]SA$_1$. The 2003 rationals give
$-0.150-0.040z_{\mathrm E}$ *(compiler check, not in the sources)*. Decision left to the human.

**Explicit stability limits of ARK5(4)8L[2]SA.** *Open.* The 2003 paper prints
$(\lambda_{\mathrm{inv}},\lambda_{\mathrm{visc}})=(0.43,0.96)$ in §6 and $(0.43,0.67)$ in App. B,
with Table 14's viscous efficiency $0.096=0.67/7$ (Qualifications above; the Properties table
uses 0.67). Kennedy & Carpenter (2019, Table 7) give the axis limits $(0.795,3.828)$ for the same
pair and the conversion $\max\Im z\approx1.99\lambda_{\mathrm{inv}}$,
$\min\Re z\approx-1.99^2\lambda_{\mathrm{visc}}$ (§2.4), which yields
$(\lambda_{\mathrm{inv}},\lambda_{\mathrm{visc}})\approx(0.40,0.967)$: the viscous value of
§6, not of App. B, and an inviscid value below both 2003 printings. The 2003 rationals give
$(0.795,3.828)$ *(compiler check, not in the sources)*; for ARK4(3)6L[2]SA the same conversion
maps 2019's $(4.001,4.234)$ onto 2003's $(2.01,1.06)$. The 2019 paper notes that the
imaginary-axis limit is "very sensitive to numerical precision" (§2.4). Decision left to the
human: whether the 2003 App. B and Table 14 viscous value is the slip.

**How many stages a better 5(4) pair needs.** *Open.* Kennedy & Carpenter (2003, §6): "better
5(4) pairs probably require nine-stages". Kennedy & Carpenter (2019, §4.3) build the eight-stage
ARK5(4)8L[2]SA$_2$, "at least on paper ... a vastly improved method over ARK5(4)8L[2]SA$_1$", with
a smaller principal error ($0.00415$ against $0.00699$), $D=1.29$ against $14.7$, internal
L-stability and the DAE condition (Table 7). The later paper does not refer to the earlier
remark, and "better" is measured by different criteria in the two papers.

# Citations

- [Kennedy & Carpenter (2003)](/sources/kennedy-2003.md) — NASA/TM-2001-211038: §2.1.2 (Tables 1–4), §2.1.3 (Eqs. (7)–(11)), §2.1.6 (Eq. (20)), §3 (Eqs. (24)–(25)), §3.1.2 (Eqs. (26)–(31)), §3.1.3 (Eqs. (32)–(33)), §3.2.2–3.2.3 (Eqs. (37)–(45)), §4 (Eqs. (47)–(49)), §5 (Eqs. (50)–(55)), §6 (Eqs. (56)–(59)), §7, §8.1–8.5 (Tables 8–16, Figs. 2–13), §9, App. B–D.
- [Ascher et al. (1997)](/sources/ascher-1997.md) — §2.7 (the cubic $6x^3-18x^2+9x-1=0$ for the ARS(3,4,3) diagonal).
- [Reynolds et al. (2023)](/sources/reynolds-2023.md) — §2.2 (ARKODE default tables).
- [Orlando & Bonaventura (2025)](/sources/orlando-2025.md) — Table 1.
- [Orlando et al. (2025b)](/sources/orlando-2025-b.md) — Tables 21, 23.
- [Biswas & Ketcheson (2023)](/sources/biswas-2023-b.md) — §6.
- [Kang & Constantinescu (2022)](/sources/kang-2022.md) — §3.2.
- [Roberts et al. (2021)](/sources/roberts-2021.md) — §6.2.
- [González-Tabernero et al. (2024)](/sources/gonzaleztabernero-2024.md) — 1D convective heat test with ARK4(3)6L[2]SA.
- [Kennedy & Carpenter (2019)](/sources/kennedy-2019.md) — version of record: §1, §2.1–2.6 (Eqs. (6)–(26), Tables 1–4), §3.1–3.3 (Eqs. (27)–(38), Tables 5–6), §4.1–4.3 (Eqs. (39)–(52), Table 7), §5–7 (Figs. 1–12), App. A (Table 8).
