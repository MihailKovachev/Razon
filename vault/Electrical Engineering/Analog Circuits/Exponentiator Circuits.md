---
tags:
    - analog-circuits
    - electrical-engineering
---

# Exponentiator Circuits

## Op-Amp Diode Exponentiator

![Op_Amp_Diode_Exponentiator](./res/Op_Amp_Diode_Exponentiator.svg)

>[!THEOREM] Theorem: Op-Amp Diode Exponentiator
>
>$$v_{\text{out}}(t) \approx \begin{cases} -R I_{\text{S}} \mathrm{e}^{\frac{v_{\text{in}}(t)}{n V_{\text{T}}}} & \text{(Cathode at Inverting Input)} \\ +R I_{\text{S}} \mathrm{e}^{\frac{-v_{\text{in}}(t)}{n V_{\text{T}}}} & \text{(Anode at Inverting Input)}\end{cases}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

## Op-Amp Transistor Exponentiator

![Op_Amp_Transdiode_Antilog_Amplifier](./res/Op_Amp_Transdiode_Antilog_Amplifier.svg)

>[!THEOREM] Theorem: Op-Amp Transistor Exponentiator
>
>$$v_{\text{out}}(t) \approx \begin{cases} -R I_{\text{S}} \mathrm{e}^{\frac{v_{\text{in}}(t)}{n V_{\text{T}}}} & (\text{PNP}, v_{\text{in}} \gt 0) \\ +R I_{\text{S}} \mathrm{e}^{\frac{-v_{\text{in}}(t)}{n V_{\text{T}}}} & (\text{NPN}, v_{\text{in}} \lt 0)\end{cases}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>