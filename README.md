# Bistable Kinetic Energy Storage & Snap-Through Actuator

A compliant bistable mechanism designed for **kinetic energy storage and high-velocity linear actuation**, using a spring-steel beam that snaps through between two stable states. Designed and analysed in **SimScale**.

## Overview

The actuator stores elastic energy in a compliant spring-steel beam held in a pre-buckled geometry. When triggered, the beam snaps through to its second stable state, releasing the stored energy as a fast linear stroke — a mechanism suited to applications needing a quick, decisive actuation from a compact compliant design with no separate motor or sliding parts.

## Key Results (SimScale)

| Metric | Result |
|---|---|
| Stroke | **18 mm** |
| Factor of Safety | **2.58** |

## Analysis Approach

- **Non-linear FEA in SimScale** to capture the snap-through behaviour — a linear analysis cannot represent the buckling / snap-through path
- Compliant **spring-steel beam** geometry with defined boundary conditions to model the bistable behaviour
- Snap-through response analysed to confirm the stroke and check stresses against the factor of safety

## How Bistability Works

1. The beam has **two stable equilibrium shapes**
2. Energy is stored as the beam is held near the unstable transition point
3. A small trigger pushes it past the transition — it **snaps through** to the second stable shape
4. The snap releases stored energy quickly, producing the **18 mm linear stroke**

## Gallery

_Images coming soon._

## Tools Used

- **SimScale** — non-linear FEA / snap-through simulation

## Author

**Prachi Dashrath** — Mechanical Engineering undergraduate, Cummins College, Pune
[LinkedIn](https://www.linkedin.com/in/prachi-dashrath) · [GitHub](https://github.com/PrachiDashrath)
