---
tags:
    - electrical-engineering
---

# Summing Amplifiers

## Inverting Op-Amp Summing Amplifier

A [summing amplifier](#Summing%20Amplifiers) can be implemented using an [op-amp](./Operational%20Amplifiers.md) and [resistors](../Resistors.md):

![Op_Amp_Summing_Amplifier](./res/Op_Amp_Summing_Amplifier.svg)

Each [resistor](../Resistors.md) $R_k$ converts the corresponding [voltage](../../Physics/Voltage.md) $v_k$ into a [current](../Current.md) $i_k$.

>[!THEOREM] Theorem: Op-Amp Summing Amplifier
>
>$$v_{\text{out}}(t) = -\sum_{k = 1}^n \frac{R}{R_k} v_{k}(t) = -R\left(\frac{v_1(t)}{R_1} + \frac{v_2(t)}{R_2} + \cdots + \frac{v_n(t)}{R_n}\right)$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

## Non-Inverting Op-Amp Summing Amplifier

