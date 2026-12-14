---
tags:
    - electrical-engineering
---

# Resistance Thermometers

**Resistance thermometers** are [sensors](./Sensors.md) which use the [resistance](../Resistors.md) of a specific substance to measure temperature.

Most commonly, their [resistance](../Resistors.md) $R$ is modeled as a function of the [temperature](TODO) $T$ using a polynomial relationship:

$$R(T) = R_{\text{c}} [1 + \alpha_1 (T - T_{\text{c}}) + \alpha_2 (T-T_{\text{c}})^2 + \cdots ]$$

- The coefficients $\alpha_1$, $\alpha_2$, etc. are known as **temperature coefficients**.
- The **calibration resistance** $R_{\text{c}}$ is the [resistance](../Resistors.md) at some chosen **calibration temperature** $T_{\text{c}}$.

Typically, the linear approximation is accurate enough.