---
type: Method
title: "Isentropic micro-nozzle injection boundary condition"
description: "Inflow boundary condition for RDE simulations that treats every injector face cell as a converging micro-nozzle fed from a fixed stagnation state, giving no, subsonic or choked inflow from the head-end wall pressure; discrete (array-hole) injection restricts it to the open fraction ψ of the injection annulus."
status: established
aliases: [micro-nozzle inflow condition, isentropic injection boundary condition, array-hole injection model, full-area injection model]
tags: [injection, boundary-condition, simulation, rotating-detonation]
timestamp: 2026-11-26T00:00:00Z
---

# Isentropic micro-nozzle injection boundary condition

The injector of a [rotating detonation engine](/definitions/rotating-detonation-engine.md)
simulation is often not resolved. Instead, each face cell of the injection
zone is treated as the exit of a converging micro-nozzle fed from a plenum
at stagnation pressure $p_0$ and temperature $T_0$, and the inflow state is
set by an isentropic expansion to the static pressure $p_{\mathrm{hw}}$ that
the flow field imposes on the head-end wall in that cell. Three regimes
follow ([He et al. 2022](/sources/he-2022.md), Eqs. 16–19).

**No injection**, $p_{\mathrm{hw}}\ge p_0$ (the passing wave blocks the injector):

$$
p=p_{\mathrm{hw}},\qquad T=T_0\left(\frac{p_{\mathrm{hw}}}{p_0}\right)^{(\gamma-1)/\gamma},\qquad u_{\mathrm{inj}}=0 .
$$

**Subsonic injection**, $p_0>p_{\mathrm{hw}}>p^*$:

$$
p=p_{\mathrm{hw}},\qquad T=T_0\left(\frac{p_{\mathrm{hw}}}{p_0}\right)^{(\gamma-1)/\gamma},\qquad
u_{\mathrm{inj}}=\sqrt{\frac{2\gamma}{\gamma-1}\,R\,T_0\left[1-\left(\frac{p_{\mathrm{hw}}}{p_0}\right)^{(\gamma-1)/\gamma}\right]} .
$$

**Sonic (choked) injection**, $p^*\ge p_{\mathrm{hw}}$:

$$
p=p^*,\qquad T=T^*,\qquad u_{\mathrm{inj}}=\sqrt{\frac{2\gamma}{\gamma+1}\,R\,T_0},
$$

with the sonic state

$$
p^*=p_0\left(\frac{2}{\gamma+1}\right)^{\gamma/(\gamma-1)},\qquad T^*=T_0\,\frac{2}{\gamma+1}.
$$

Since $T^*=2T_0/(\gamma+1)$, the choked injection velocity is the sound
speed at the throat, $u_{\mathrm{inj}}=\sqrt{\gamma R T^*}$, and the subsonic
velocity tends to it continuously as $p_{\mathrm{hw}}\to p^*$; the three
branches join without jumps. The paper gives only the speed
$u_{\mathrm{inj}}$, not its direction. He et al. state that the condition is widely used and cite earlier
simulations for it (their refs. 20, 46, 69).

## Discrete injection and the inlet-area ratio

Real injectors feed the chamber through orifices, which leaves strips of
fresh mixture with gaps between them. He et al. model this by applying the
condition only on the cells of three rows of circular holes in the
injection annulus and treating the rest of the annulus as a solid wall
(array-hole injection), against applying it over the whole annulus
(full-area injection). The open fraction is the inlet-area ratio

$$
\psi=\frac{A_{\mathrm{inj}}}{A_{\mathrm{inj}}+A_{\mathrm{wall}}},
$$

where $A_{\mathrm{wall}}$ counts only the solid part of the injection
annulus (§2.3). Their 54, 60 and 66 holes give $\psi$ = 44.5, 49.8 and
54.7 %; full-area injection is $\psi$ = 100 %. A smaller $\psi$ means wider
gaps between the reactant strips, and the gaps matter for the wave count
(see [multiplicity and bifurcation](/definitions/detonation-wave-multiplicity.md)).

## Case values and checks

He et al. use $p_0$ = 6 atm and $T_0$ = 1300 K for every case, and quote
$p^*$ = 3.33 atm and $T^*$ = 1155.75 K. Both values follow from the sonic-state
relations with $\gamma$ = 1.25 (reader's back-calculation; the paper does
not state $\gamma$). The printed hole radius and $\psi$ do not agree:
54 holes of radius 0.7 mm cover about 15 % of a 1.5–2.0 cm annulus, not
44.5 %. The printed $\psi$ values are proportional to the hole count and
imply an effective hole radius of about 1.2 mm (reader's computation). The
paper does not explain the difference.

# Citations

1. [He et al. (2022)](/sources/he-2022.md), §2.3, Eqs. 16–19 (regimes and
   sonic state), definition of $\psi$, Fig. 2 (array-hole and full-area
   patterns).
