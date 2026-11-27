---
type: Definition
title: "Notation registry"
description: "Normative symbol registry — every concept page writes mathematics in this notation, never in paper-native symbols."
status: established
tags: [notation, meta]
timestamp: 2026-11-26T00:00:00Z
---

# Notation registry

Every concept page of this bundle writes mathematics in the symbols below.
A source's own symbols are translated on its Source page (`# Notation map`).
Seeded on 2026-11-26 with the conventions that dominate the detonation
literature (SI units). Subscripts name states and qualifiers: $1$ unburnt
(pre-shock) state, $2$ post-shock state, $\mathrm{CJ}$ Chapman–Jouguet,
$\mathrm{vN}$ von Neumann spike, $0$ total (stagnation) quantities,
$\infty$ ambient (exhaust back-pressure) state; the superscript $*$ marks the
sonic (choked) state of an isentropic expansion from the stagnation state,
and an overbar a time average.
Extend this registry, and log the extension, before writing a symbol it lacks.

## 1. Flow and thermochemistry

| Symbol | Meaning | Note |
|---|---|---|
| $\rho$, $\mathbf u$, $p$, $T$ | density, velocity, pressure, temperature |  |
| $e$, $E$ | specific internal energy, specific total energy |  |
| $Y_k$ | mass fraction of species $k$ |  |
| $\dot\omega_k$ | net mass production rate of species $k$ |  |
| $\phi$ | equivalence ratio |  |
| $\gamma$ | ratio of specific heats |  |
| $c$ | speed of sound |  |
| $\mathrm{Ma}$ | Mach number |  |
| $R$ | specific gas constant of the mixture | composition-dependent |
| $\dot q$ | heat-release rate per unit volume (W/m³) |  |

## 2. Detonation

| Symbol | Meaning | Note |
|---|---|---|
| $D$ | detonation wave speed (lab frame) |  |
| $D_{\mathrm{CJ}}$ | Chapman–Jouguet detonation speed |  |
| $\lambda$ | detonation cell width |  |
| $\Delta_{1/2}$ | half-reaction length of the ZND structure |  |

## 3. Engine geometry and operation

| Symbol | Meaning | Note |
|---|---|---|
| $\dot m$ | mass flow rate | subscripts $f$ fuel, $o$ oxidizer |
| $n_w$ | number of co-rotating detonation waves |  |
| $f_w$ | wave passage frequency at a fixed probe |  |
| $h$ | fresh-mixture fill height ahead of the wave |  |
| $p_c$ | combustor (chamber) pressure |  |
| $A$ | area | subscripts $\mathrm{inj}$ open injector (inlet) area, $\mathrm{wall}$ solid head-end wall area, $\mathrm{exit}$ combustor exit plane |
| $\psi$ | inlet-area ratio $A_{\mathrm{inj}}/(A_{\mathrm{inj}}+A_{\mathrm{wall}})$ over the injection annulus | $\psi=1$: full-area injection |
| $p_{\mathrm{hw}}$ | static pressure on the head-end wall, at the injector exit |  |
| $u_{\mathrm{inj}}$ | injection velocity at the injector exit |  |

## 4. Coordinates

| Symbol | Meaning | Note |
|---|---|---|
| $r$, $\theta$, $z$ | radial, azimuthal and axial coordinates of the combustor | $z$ measured from the head end |
| $u_r$, $u_\theta$, $u_z$ | velocity components along $r$, $\theta$, $z$ |  |
| $t$ | time |  |

## 5. Performance

| Symbol | Meaning | Note |
|---|---|---|
| $F$ | thrust |  |
| $F_{\mathrm{sp}}$ | specific thrust, $F$ per unit mass flow rate | the mass-flow basis (fuel or mixture) is stated at every use |
| $I_{\mathrm{sp}}$ | specific impulse, $F_{\mathrm{sp}}/g_0$ | same basis as $F_{\mathrm{sp}}$ |
| $g_0$ | standard gravitational acceleration |  |

## 6. Mixture statistics

| Symbol | Meaning | Note |
|---|---|---|
| $N_\theta$ | number of equal azimuthal bins of $[0, 2\pi)$ |  |
| $n_j$ | number of detonable-mixture cells in azimuthal bin $j$ |  |
| $P_j$ | fraction of the detonable-mixture cells that fall in azimuthal bin $j$ | $\sum_j P_j = 1$ |
| $\sigma_P^2$ | variance of the $P_j$ over the $N_\theta$ bins |  |
| $\dot q_{\mathrm{th}}$ | heat-release-rate threshold above which a cell counts as detonating |  |
