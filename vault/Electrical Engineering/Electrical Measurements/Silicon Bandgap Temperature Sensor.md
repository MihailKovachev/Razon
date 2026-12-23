---
tags:
    - electrical-engineering
---

# Silicon Bandgap Temperature Sensor

A **silicon bandgap temperature sensor** is a [temperature sensor](./Temperature%20Sensor.md) which uses the temperature dependence of a [P-N junction](../../Chemistry/P-N%20Junctions.md) to measure absolute temperature. This is typically the [base](../Transistors/Bipolar%20Junction%20Transistors.md)-[emitter](../Transistors/Bipolar%20Junction%20Transistors.md) [P-N junction](../../Chemistry/P-N%20Junctions.md) of a [BJT](../Transistors/Bipolar%20Junction%20Transistors.md). 

Specifically, two identical [P-N junctions](../../Chemistry/P-N%20Junctions.md) $D_1$ and $D_2$ are driven by two [current sources](../Current%20Source.md) that produce [currents](../Current.md) differing in at least one order of magnitude (commonly $10:1$). These [currents](../Current.md) cause [voltages](../../Physics/Voltage.md) $V_{D_1}$ and $V_{D_2}$ across the two [P-N junctions](../../Chemistry/P-N%20Junctions.md):

$$V_D \approx \frac{n k T}{e} \ln \frac{I_D}{I_{\text{S}}}$$

While the [voltage](../../Physics/Voltage.md) across a single [P-N junction](../../Chemistry/P-N%20Junctions.md) can already be used to measure temperature, the strong and non-linear dependence of the [reverse saturation current](../../Chemistry/P-N%20Junctions.md) $I_{\text{S}}$ results in a high non-linearity. To eliminate this problem, we measure the difference between $V_{D_1}$ and $V_{D_2}$:

$$\begin{aligned}\Delta V & = V_{D_1} - V_{D_2} \\ & = \frac{n k T}{e} \ln \frac{I_{D_1}}{I_{\text{S}}} - \frac{n k T}{e} \ln \frac{I_{D_2}}{I_{\text{S}}} \\ & = \frac{n k T}{e} \ln \frac{I_{D_1}}{I_{D_2}}\end{aligned}$$

This results in a nice linear relationship between $\Delta V$ and $T$.



