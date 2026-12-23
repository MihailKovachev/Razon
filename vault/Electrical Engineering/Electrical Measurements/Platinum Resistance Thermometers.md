---
tags:
    - electrical-engineering
---

# Platinum Resistance Thermometers

**Platinum resistance thermometers** are [resistance thermometers](./Resistance%20Thermometers.md) based on [platinum](TODO). They are governed by the IEC 60751 standard.

According to IEC 60751, the resistance-temperature characteristic of [platinum resistors](./Platinum%20Resistance%20Thermometers.md) must obey the **Callendar-Van-Dusen equation**:

$$R(T) = R_0 [1 + A\cdot T + B \cdot T^2 + C \cdot (T - 0^{\circ} \mathrm{C})\cdot T^3]$$

- $A = +3.9083 \times 10^{-3}\,{}^{\circ}\mathrm{C}^{-1}$
- $B = -5.775 \times 10^{-7}\,{}^{\circ}\mathrm{C}^{-2}$
- $C = -4.183 \times 10^{-12}\,{}^{\circ}\mathrm{C}^{-4}$ for $-200^{\circ}\mathrm{C} \le T \lt 0^{\circ}\mathrm{C}$ and $C = 0$ for $0 \le T \le 850^{\circ}\mathrm{C}$

The **nominal resistance** $R_0$ is defined as the [resistance](../Resistors.md) at $0^{\circ}\mathrm{C}$. The typical naming convention for [platinum resistance thermometers](./Platinum%20Resistance%20Thermometers.md) is "Pt" followed by the nominal resistance: Pt100 with $R_0 = 100 \,\Omega$, Pt500 with $R_0 = 500 \,\Omega$, etc.

## Tolerance Classes

The IEC 60751 standard divides both the bare platinum resistors (elements) and the complete platinum thermometers (PRTs) into classes based on their usable temperature range and the associated allowed errors.

|Wire-Wound Element Class|Valid Temperature Range|Maximum Absolute Error|
|:--:|:--:|:--:|
|W 0.1|-100 ℃ to +350 ℃|$\pm(0.1\,{}^{\circ}\mathrm{C} + 0.0017\vert T\vert)$|
|W 0.15|-100 ℃ to +450 ℃|$\pm(0.15\,{}^{\circ}\mathrm{C} + 0.002\vert T\vert)$|
|W 0.3|-196 ℃ to +660 ℃|$\pm(0.3\,{}^{\circ}\mathrm{C} + 0.005\vert T\vert)$|
|W 0.6|-196 ℃ to +660 ℃|$\pm(0.6\,{}^{\circ}\mathrm{C} + 0.01\vert T\vert)$|

|Thin-Film Element Class|Valid Temperature Range|Maximum Absolute Error|
|:--:|:--:|:--:|
|F 0.1|0 ℃ to +150 ℃|$\pm(0.1\,{}^{\circ}\mathrm{C} + 0.0017\vert T\vert)$|
|F 0.15|-30 ℃ to +300 ℃|$\pm(0.15\,{}^{\circ}\mathrm{C} + 0.002\vert T\vert)$|
|F 0.3|-50 ℃ to +500 ℃|$\pm(0.3\,{}^{\circ}\mathrm{C} + 0.005\vert T\vert)$|
|F 0.6|-50 ℃ to +600 ℃|$\pm(0.6\,{}^{\circ}\mathrm{C} + 0.01\vert T\vert)$|

|Wire-Wound PRT Class|Valid Temperature Range|Maximum Absolute Error|
|:--:|:--:|:--:|
|Class AA|-50 ℃ to +250 ℃|$\pm(0.1\,{}^{\circ}\mathrm{C} + 0.0017\vert T\vert)$|
|Class A|-100 ℃ to +450 ℃|$\pm(0.15\,{}^{\circ}\mathrm{C} + 0.002\vert T\vert)$|
|Class B|-196 ℃ to +600 ℃|$\pm(0.3\,{}^{\circ}\mathrm{C} + 0.005\vert T\vert)$|
|Class C|-196 ℃ to +600 ℃|$\pm(0.6\,{}^{\circ}\mathrm{C} + 0.01\vert T\vert)$|

|Thin-Film PRT Class|Valid Temperature Range|Maximum Absolute Error|
|:--:|:--:|:--:|
|Class AA|0 ℃ to +150 ℃|$\pm(0.1\,{}^{\circ}\mathrm{C} + 0.0017\vert T\vert)$|
|Class A|-30 ℃ to +300 ℃|$\pm(0.15\,{}^{\circ}\mathrm{C} + 0.002\vert T\vert)$|
|Class B|-50 ℃ to +500 ℃|$\pm(0.3\,{}^{\circ}\mathrm{C} + 0.005\vert T\vert)$|
|Class C|-50 ℃ to +600 ℃|$\pm(0.6\,{}^{\circ}\mathrm{C} + 0.01\vert T\vert)$|