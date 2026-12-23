---
tags:
    - systems-theory
---

# Bode Plot

## Asymptotic Bode Plots

Given the [frequency response](./Frequency%20Response.md) $H(\mathrm{j}\omega)$:

$$H(\mathrm{j}\omega) = A_0 \times (\mathrm{j}\omega)^{\pm N} \times \frac{\prod 1 + \mathrm{j}\frac{\omega}{\omega_{z,i}}}{\prod 1 + \mathrm{j} \frac{\omega}{\omega_{p,i}}}$$

|Factor Type|Term|Magnitude Impact|Phase Impact|
|:--:|:--:|:--:|:--:|
|Gain|$A_0$|Flat Shift $20 \log_{10}\vert A_0\vert$|$+0^{\circ}$ for $A_0 \ge 0$ and $-180^{\circ}$ for $A_0 \lt 0$|
|Zero at Origin|$(\mathrm{j}\omega)^{+N}$|$+N \times 20\,\mathrm{dB/dec}$|Constant $+N \times 90^{\circ}$|
|Pole at Origin|$(\mathrm{j}\omega)^{-N}$|$-N \times 20\,\mathrm{dB/dec}$|Constant $-N \times 90^{\circ}$|
|Simple Zero|$1 + \mathrm{j} \frac{\omega}{\omega_z}$|$+20\,\mathrm{dB/dec}$ for $\omega \gt \omega_z$|$+45^{\circ}/\mathrm{dec}$ for $\omega \in [0.1 \omega_z, 10\omega_z]$|
|Simple Pole|$(1 + \mathrm{j} \frac{\omega}{\omega_p})^{-1}$|$-20\,\mathrm{dB/dec}$ for $\omega \gt \omega_p$|$-45^{\circ}/\mathrm{dec}$ for $\omega \in [0.1 \omega_p, 10\omega_p]$|