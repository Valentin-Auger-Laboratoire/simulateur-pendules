# Pendulum simulator: from the simple pendulum to the clock

**Try the tool:** https://valentin-auger-laboratoire.github.io/portfolio/outils/pendules/

## What the tool does
Real-time simulation of several mechanical oscillators, in plain HTML / CSS / JavaScript (no library, no server). The equations of motion are integrated with a hand-written 4th-order Runge-Kutta method.

**1. Simple pendulum**
- Adjustable length, mass, starting angle and gravity (Earth, Moon, Mars, Jupiter). The mass can also be dragged with the mouse.
- Real period compared with the small-angle formula T₀ = 2π√(L/g). The gap grows with the amplitude.
- A second pendulum, in grey, follows the sin θ ≈ θ approximation, for comparison.
- Viscous damping and driving, with the resonance curve and the quality factor Q.
- Charts: angle versus time, phase portrait, energies, period versus amplitude.

**2. Double pendulum**
- Up to 7 "ghosts" started one thousandth of a degree apart: they separate after a few seconds (chaos).
- Trail of the pendulum tip, separation between trajectories on a log scale, energy drift (numerical error).
- Normal modes of small oscillations.

**3. Coupled pendulums**
- Two pendulums linked by a spring: beats and full energy exchange.
- In-phase and anti-phase modes, beat period.

**4. Pendulum clock**
- Animated dial, 30-tooth escape wheel, anchor and pendulum. The hands move one second at each simulated beat.
- Length of the seconds pendulum (≈ 99.36 cm).
- Gain or loss in seconds per day, broken down by:
  - rod expansion depending on the material (steel, brass, invar, wood, aluminium) and temperature;
  - bob adjustment;
  - gravity depending on latitude;
  - amplitude (circular error).
- Speed ×1 to ×3600: the rate **measured** on the simulation is compared with the **computed** rate.
- Gear train from the escape wheel to the hands (ratios 60 and 12).

**5. Numerical methods**
These are the methods from my numerical physics course, applied to the pendulum:
- **Differential equations**: Euler, Euler-Cromer, Heun (RK2), Verlet and Runge-Kutta 4 run together with the same step. For each one, the energy error and the **measured order of convergence** (log-log slope: 1, 1, 2, 2, 4).
- **Numerical integration**: the exact period, which is an integral, computed with rectangles, trapezoids and Simpson. Here trapezoids beat Simpson, because the integrand is periodic.
- **Least squares and Gaussian elimination**: periods measured on the simulation are fitted with T/T₀ − 1 = a·θ² + b·θ⁴. The normal equations are solved by Gaussian elimination with partial pivoting. The fit recovers a ≈ 1/16 (Borda's formula).

## Files
| File | Role |
|---|---|
| `pendules.js` | Engine: integrators (Euler, Euler-Cromer, Heun, Verlet, RK4), pendulum equations, energy, normal modes, exact period (elliptic integral), clock, Gaussian elimination, least squares, quadratures |
| `index.html` | Interface and animations, French / English |
| `tests/test.js` | Engine tests |

## Running the tests
```bash
node tests/test.js
```
71 checks:
- simulated period identical to the exact period from 1° to 175° (within 10⁻⁸);
- energy conserved without friction, including for the chaotic double pendulum;
- analytical normal modes recovered by the simulation;
- energy transfer between coupled pendulums;
- driven-response amplitude;
- clock rate compared with the approximate formulas (½·α·ΔT, ½·ΔL/L, ½·Δg/g, θ²/16);
- convergence orders of the five integrators;
- Gaussian elimination (zero pivot, random 8 × 8 system, singular matrix);
- quadrature orders.

## Limitations
- Point masses and massless rods: no compound pendulum or moment of inertia.
- Friction is viscous (proportional to velocity). No dry friction or v² drag.
- The clock escapement is idealised: it returns exactly the energy lost at each swing, without modelling the anchor impacts.
- Typical expansion coefficients, to be taken as orders of magnitude.

## Running locally
Open `index.html` in a browser. Nothing is sent over the Internet.

---

← [Portfolio](https://valentin-auger-laboratoire.github.io/portfolio/#projets)
