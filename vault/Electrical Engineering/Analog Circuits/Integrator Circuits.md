---
tags:
    - analog-circuits
    - electrical-engineering
---

# Integrator Circuits

## Op-Amp Capacitor Integrator

![Op_Amp_Capacitor_Integrator](./res/Op_Amp_Capacitor_Integrator.svg)

>[!THEOREM] Theorem: Op-Amp Capacitor Integrator
>
>Under the [ideal op-amp model](./Amplifiers/Operational%20Amplifiers.md#Ideal%20Op-Amp%20Model), the output of the [op-amp capacitor integrator](#Op-Amp%20Capacitor%20Integrator) is the following:
>
>$$v_{\text{out}}(t) = -v_C(t_0) -\frac{1}{RC}\int_{t_0}^t v_{\text{in}}(\tilde{t})\,\mathrm{d}\tilde{t}$$
>
>>[!PROOF]-
>>
>>Under the [ideal op-amp model](./Amplifiers/Operational%20Amplifiers.md#Ideal%20Op-Amp%20Model) the inverting input is at the same [potential](../../Physics/Classical%20Electromagnetism/Electric%20Potential.md) as the non-inverting input, the [resistor](./Resistors.md) converts the entire input [voltage](../../Physics/Voltage.md)
>>
>>$$i(t) = \frac{v_{\text{in}}(t)}{R}$$
>>
>>$$i(t) = C\frac{\mathrm{d}v_C(t)}{\mathrm{d}t}$$
>>
>>$$v_C(t) = -v_{\text{out}}(t)$$
>>
>>$$i(t) = -C\frac{\mathrm{d}v_C(t)}{\mathrm{d}t}$$
>>
>

## Op-Amp Inductor Integrator

![Op_Amp_Inductor_Integrator](./res/Op_Amp_Inductor_Integrator.svg)

>[!THEOREM] Theorem: Op-Amp Inductor Integrator
>
>Under the [ideal op-amp model](./Amplifiers/Operational%20Amplifiers.md#Ideal%20Op-Amp%20Model), the output of the [op-amp inductor integrator](#Op-Amp%20inductor%20Integrator) is the following:
>
>$$v_{\text{out}}(t) = -\frac{i_L(t_0)}{G} -\frac{1}{GL}\int_{t_0}^t v_{\text{in}}(\tilde{t})\,\mathrm{d}\tilde{t}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>