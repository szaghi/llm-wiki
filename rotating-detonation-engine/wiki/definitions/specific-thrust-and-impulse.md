---
type: Definition
title: "Specific thrust and specific impulse"
description: "Thrust per unit mass flow rate and its ratio to standard gravity, the usual RDE performance figures; whether the mass flow is that of the fuel or of the whole mixture changes the value by more than an order of magnitude for hydrocarbon–air, so the basis decides every comparison."
status: established
aliases: [specific thrust, specific impulse, fuel-based specific impulse, mixture-based specific impulse, Isp, Fsp]
tags: [propulsive-performance, definition, rotating-detonation]
timestamp: 2026-11-27T00:00:00Z
---

# Specific thrust and specific impulse

The thrust of an RDE combustor with an exit plane of area
$A_{\mathrm{exit}}$, exhausting to ambient pressure $p_\infty$, is the
time-averaged axial momentum and pressure flux through that plane:

$$
F=\overline{\int_{A_{\mathrm{exit}}}\left(\rho u_z^2+p-p_\infty\right)\,\mathrm dA}.
$$

The *specific thrust* is the thrust per unit mass flow rate, and the
*specific impulse* is the same quantity per unit weight on Earth:

$$
F_{\mathrm{sp}}=\frac{F}{\dot m},\qquad I_{\mathrm{sp}}=\frac{F}{\dot m\,g_0}.
$$

$F_{\mathrm{sp}}$ is in N·s/kg (an effective exhaust velocity) and
$I_{\mathrm{sp}}$ in seconds ([He et al. 2022](/sources/he-2022.md),
Eqs. 21–24, with $p_\infty$ = 1 atm).

## Why the mass-flow basis is load-bearing

The rocket convention puts the total propellant flow in $\dot m$. The
air-breathing convention puts the fuel flow $\dot m_f$ alone. For a
stoichiometric kerosene–air mixture the fuel is about 6 % of the mass (for
the C₁₀H₂₀ surrogate, fuel-to-air ratio about 0.068). The fuel-based value
is therefore about 16 times the mixture-based value, so the two cannot be
compared without conversion.

He et al. call their denominator the "mass flow rate of KERO", the fuel
surrogate, but their values look mixture-based (reader's remark). They
report $F_{\mathrm{sp}}$ ≈ 1450–1615 N·s/kg and $I_{\mathrm{sp}}$ ≈
148–165 s (Fig. 15). That is an effective exhaust velocity of about
1.5 km/s, the size expected for thrust per unit *mixture* flow; per unit
kerosene flow the same thrust would give about 2600 s. The printed Eqs. 21–22
are also ambiguous: they divide each flux integral by the area of the
surface it is taken over. Read literally, $F_{\mathrm{sp}}$ is then a ratio
of area-averaged fluxes, which equals $F/\dot m$ only if the two areas
cancel.

## Values reported

In the cavity and annular kerosene–air simulations of He et al. (§3.4,
Fig. 15), $F_{\mathrm{sp}}$ and $I_{\mathrm{sp}}$ rise with the
[inlet-area ratio](/methods/isentropic-micro-nozzle-injection.md) $\psi$ in
all four models. The rise is steep between $\psi$ = 0.445 and 0.547 and
slower up to $\psi$ = 1, the same trend as earlier banded-injection
simulations by Liu et al. (2020), whose absolute values are higher. At high
$\psi$ the [cavity-based combustors](/definitions/cavity-based-combustor.md)
outperform the annular one. He et al. place the crossovers at $\psi \approx 0.6$
(C3 over C4) and $\psi \approx 0.75$ (C1 and C2 over C4), but no case was
simulated between $\psi$ = 0.547 and 1: those crossovers are intersections of
the lines joining the simulated points, and only the ordering at $\psi$ = 1 is
a computed result.

# Citations

1. [He et al. (2022)](/sources/he-2022.md), §3.4, Eqs. 21–24 (definitions),
   Fig. 15 (values against $\psi$).
