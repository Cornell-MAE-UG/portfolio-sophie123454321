---
layout: project
title: Automobile A/C Refrigerant Conversion (R-134a to R-1234yf)
description: Thermodynamic redesign of a vapor-compression A/C cycle for a new refrigerant at fixed cooling capacity
technologies: [Thermodynamics, Vapor-Compression Cycles, Refrigerant Property Tables]
image: /assets/images/ac-system.jpg
imagealt: Hand-drawn schematic of a vapor-compression cycle with compressor, condenser, expansion valve, and evaporator
---

*MAE 2210 project. Original solution worked by hand, digitized here.*

An automobile air-conditioning system is being redesigned to use R-1234yf instead of R-134a. The replacement system must deliver the **same evaporator cooling capacity** (6.50 kW) at the **same evaporator and condenser saturation temperatures** (5 °C and 50 °C). The goal is to find out what changes when only the refrigerant changes.

## System and Assumptions

The system is a conventional vapor-compression cycle: compressor (1 → 2), condenser (2 → 3), expansion valve (3 → 4), evaporator (4 → 1).

| Parameter | Specified value |
|---|---|
| Evaporator cooling capacity, Q̇ₑ | 6.50 kW |
| Evaporator saturation temperature, Tₑ | 5 °C |
| Condenser saturation temperature, T꜀ | 50 °C |
| Compressor inlet superheat | 0 K (saturated vapor at state 1) |
| Condenser outlet subcooling | 0 K (saturated liquid at state 3) |
| Compressor isentropic efficiency, η꜀ | 0.75 |
| Expansion valve | Isenthalpic, h₄ = h₃ |

Additional assumptions: steady state; negligible pressure losses in the evaporator, condenser, and lines (P₁ = P₄, P₂ = P₃); negligible kinetic and potential energy changes. All pressures are absolute.

**Equations used**

- q<sub>e</sub> = h₁ − h₄ = h₁ − h₃
- ṁ = Q̇ₑ / q<sub>e</sub>
- s₂ₛ = s₁, P₂ₛ = P₂
- η꜀ = (h₂ₛ − h₁) / (h₂ − h₁)
- Ẇ꜀ = ṁ (h₂ − h₁)
- COP<sub>R</sub> = Q̇ₑ / Ẇ꜀
- Q̇꜀ = Q̇ₑ + Ẇ꜀
- V̇₁ = ṁ v₁
- r<sub>p</sub> = P₂ / P₁

---

## R-134a Baseline

Saturation pressures from the R-134a tables:

- P₁ = P₄ = P<sub>sat</sub>(5 °C) = **3.626 bar**
- P₂ = P₃ = P<sub>sat</sub>(50 °C) = **13.189 bar**

| State | Description | P (bar abs) | T (°C) | h (kJ/kg) |
|---|---|---|---|---|
| 1 | Saturated vapor, compressor inlet | 3.626 | 5 | 250.665 |
| 2s | Isentropic compressor outlet | 13.189 | – | 277.33 |
| 2 | Actual compressor outlet | 13.189 | – | 286.22 |
| 3 | Saturated liquid, condenser outlet | 13.189 | 50 | 121.465 |
| 4 | Expansion-valve outlet (two-phase) | 3.626 | 5 | 121.465 |

Additional properties: s₁ = 0.91595 kJ/(kg·K), v₁ = 0.05625 m³/kg, x₄ ≈ 0.329.

**Calculations**

- Refrigeration effect: q<sub>e</sub> = h₁ − h₃ = 250.665 − 121.465 = **129.20 kJ/kg**
- Mass flow rate: ṁ = 6.50 / 129.20 = **0.05031 kg/s**
- Isentropic outlet (s₂ₛ = s₁, P₂ₛ = P₂, superheated table): h₂ₛ = 277.33 kJ/kg
- Actual outlet: h₂ = 250.665 + (277.33 − 250.665)/0.75 = **286.22 kJ/kg**
- Compressor power: Ẇ꜀ = 0.05031 (286.22 − 250.665) = **1.79 kW**
- Cooling COP: COP<sub>R</sub> = 6.50 / 1.79 = **3.63**
- Condenser heat rejection: Q̇꜀ = 6.50 + 1.79 = **8.29 kW**
- Compressor inlet volume flow: V̇₁ = (0.05031)(0.05625) = 0.002830 m³/s = **10.19 m³/h**
- Pressure ratio: r<sub>p</sub> = 13.189 / 3.626 = **3.64**

---

## R-1234yf Redesign

All values below come from the R-1234yf property tables (same Q̇ₑ, Tₑ, T꜀).

### Part A: Operating Pressures

1. Evaporator: P₁ = P₄ = P<sub>sat</sub>(5 °C) = **3.73 bar** absolute
2. Condenser: P₂ = P₃ = P<sub>sat</sub>(50 °C) = **13.02 bar** absolute
3. Pressure ratio: r<sub>p</sub> = P₂ / P₁ = 13.02 / 3.73 = **3.49**

Compared with R-134a (3.64), the ratio is smaller by (3.64 − 3.49) / 3.64 × 100 = **4.12 %**.

### Part B: Thermodynamic States

**State 1** (saturated vapor at 5 °C):
h₁ = h<sub>g</sub>(5 °C) = 366.52 kJ/kg, s₁ = s<sub>g</sub>(5 °C) = 1.5987 kJ/(kg·K), v₁ = v<sub>g</sub>(5 °C) = 0.0482 m³/kg

**State 3** (saturated liquid at 50 °C):
h₃ = h<sub>f</sub>(50 °C) = 269.85 kJ/kg

**State 4** (isenthalpic expansion to P₄ = 3.73 bar):
h₄ = h₃ = 269.85 kJ/kg. At 3.73 bar, h<sub>f</sub> = 206.51 kJ/kg and h<sub>g</sub> = 366.52 kJ/kg, so

x₄ = (h₄ − h<sub>f</sub>) / (h<sub>g</sub> − h<sub>f</sub>) = (269.85 − 206.51) / (366.52 − 206.51) = **0.396**

**State 2s** (s₂ₛ = s₁ = 1.5987 kJ/(kg·K), P₂ = 13.02 bar):
At 13.02 bar, s<sub>g</sub> = 1.6092 and s<sub>f</sub> = 1.2312 kJ/(kg·K). Since s₂ₛ < s<sub>g</sub>, **state 2s lies inside the saturation dome** (a two-phase mixture), not in the superheated region.

x₂ₛ = (s₂ₛ − s<sub>f</sub>) / (s<sub>g</sub> − s<sub>f</sub>) = (1.5987 − 1.2312) / (1.6092 − 1.2312) = **0.972**

h₂ₛ = h<sub>f</sub> + x₂ₛ (h<sub>g</sub> − h<sub>f</sub>) at 13.02 bar = **388.59 kJ/kg**

{% comment %}
TODO: add the table values of h_f and h_g at 13.02 bar to the line above so the interpolation is fully shown.
{% endcomment %}

**State 2** (η꜀ = 0.75):
h₂ = h₁ + (h₂ₛ − h₁)/η꜀ = 366.52 + (388.59 − 366.52)/0.75 = **395.94 kJ/kg**

**R-1234yf state table**

| State | Description | P (bar abs) | T (°C) | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) |
|---|---|---|---|---|---|---|
| 1 | Saturated vapor, compressor inlet | 3.73 | 5 | 366.52 | 1.5987 | 0.0482 |
| 2s | Isentropic outlet (mixture, x = 0.972) | 13.02 | – | 388.59 | 1.5987 | – |
| 2 | Actual compressor outlet | 13.02 | – | 395.94 | – | – |
| 3 | Saturated liquid, condenser outlet | 13.02 | 50 | 269.85 | – | – |
| 4 | Expansion-valve outlet (mixture, x = 0.396) | 3.73 | 5 | 269.85 | – | – |

### Part C: System Performance

1. Refrigeration effect: q<sub>e</sub> = h₁ − h₄ = 366.52 − 269.85 = **96.67 kJ/kg**
2. Mass flow rate: ṁ = Q̇ₑ / q<sub>e</sub> = 6.50 / 96.67 = **0.0672 kg/s**
3. Compressor power: Ẇ꜀ = ṁ (h₂ − h₁) = 0.0672 (395.94 − 366.52) = **1.978 kW**
4. Cooling COP: COP<sub>R</sub> = 6.50 / 1.978 = **3.285**
5. Condenser heat rejection: Q̇꜀ = Q̇ₑ + Ẇ꜀ = 6.50 + 1.978 = **8.478 kW**
6. Compressor inlet volume flow: V̇₁ = ṁ v₁ = (0.0672)(0.0482) = 3.24 × 10⁻³ m³/s = **11.67 m³/h**

---

## Comparison: R-134a vs. R-1234yf

Percent change = (R-1234yf − R-134a) / R-134a × 100.

| Quantity | R-134a | R-1234yf | Change |
|---|---|---|---|
| Evaporator pressure (bar abs) | 3.626 | 3.73 | +2.87 % |
| Condenser pressure (bar abs) | 13.189 | 13.02 | −1.28 % |
| Compressor pressure ratio | 3.64 | 3.49 | −4.12 % |
| Quality at evaporator inlet, x₄ | 0.329 | 0.396 | +0.067 (absolute) |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2 % |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.0672 | +33.6 % |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.94 | not comparable* |
| Compressor power (kW) | 1.79 | 1.978 | +10.52 % |
| Cooling COP | 3.63 | 3.285 | −9.49 % |
| Condenser heat rejection (kW) | 8.29 | 8.478 | +2.27 % |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.67 | +14.50 % |

Enthalpy values depend on each refrigerant's reference state, so absolute enthalpies cannot be compared directly. Only differences (q<sub>e</sub>, w<sub>c</sub>) are meaningful.

---

## Discussion

**Part D answers**

1. **Mass flow rate:** 33.6 % higher than the baseline (0.05031 kg/s).
2. **Compressor inlet volume flow:** 14.50 % higher than the baseline (10.19 m³/h).
3. **Compressor displacement:** With unchanged speed and volumetric efficiency, V<sub>d,yf</sub> / V<sub>d,134a</sub> = V̇₁,yf / V̇₁,134a = 1.145, so the compressor would need to be about **14.5 % larger**.
4. **Compressor power:** 10.52 % higher than the baseline (1.79 kW).
5. **Cooling COP:** 9.49 % lower than the baseline (3.63).
6. **Condenser heat rejection:** 2.27 % higher than the baseline (8.29 kW).
7. **Pressures:** The evaporator pressure (and the expansion-valve outlet pressure) rises from 3.626 to 3.73 bar (+2.87 %). The condenser pressure (and compressor discharge and expansion-valve inlet pressure) falls from 13.189 to 13.02 bar (−1.28 %).

**Engineering discussion**

Holding Q̇ₑ, Tₑ, and T꜀ fixed does not hold the cycle fixed. R-1234yf absorbs less heat per kilogram (96.67 vs. 129.20 kJ/kg, about 25 % less), so it needs 33.6 % more mass flow for the same 6.50 kW. Its vapor is also denser than R-134a's at the compressor inlet, but not enough to offset that, so the volume flow the compressor must pump still rises 14.5 %. At the same speed and volumetric efficiency, this requires a compressor with about 14.5 % more displacement. The compressor is also doing more work: its power rises 10.5 % and COP falls 9.5 %, because the refrigerant spends more of its enthalpy rise on compression relative to the cooling it delivers. This extra work shows up as 2.3 % more heat to reject, so the condenser must handle a slightly larger load.

The expansion valve is affected too. More of the flow flashes to vapor (x₄ = 0.396 vs. 0.329), and the valve must pass a 33.6 % higher mass flow of this two-phase mixture across a similar pressure difference (about 9.3 bar vs. 9.6 bar). The orifice or valve characteristic therefore has to be resized for the new flow rate and fluid properties.

The saturation pressures themselves change by only a few percent, so the pressure-rating of the components is not the main concern here. The main changes are in the flow capacity of the compressor and expansion valve. That is why a refrigerant swap at identical cooling capacity and temperatures still requires redesigning those components.

*This is a simplified comparison. Real systems also have pressure losses, superheat, subcooling, compressor maps, variable speed, and heat-exchanger approach temperatures.*