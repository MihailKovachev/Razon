---
tags:
    - analog-circuits
    - electrical-engineering
---

# Schmitt Triggers

A **Schmitt trigger** is a [comparator](TODO) with [hysterisis](TODO).

## Op-Amp Schmitt Triggers

A common implementation of a [Schmitt trigger](./Schmitt%20Triggers.md) involves an [operational amplifier](./Operational%20Amplifiers.md) with [positive feedback](./Operational%20Amplifiers.md#Positive%20Feedback).

![Schmitt_Trigger_Op_Amp](./res/Schmitt%20Triggers/Schmitt_Trigger_Op_Amp.svg)

The [resistor](../Resistors.md) $R_2$

## Non-Inverting Schmitt Trigger

![Schmitt_Trigger_Non_Inverting_Op_Amp](./res/Schmitt%20Triggers/Schmitt_Trigger_Non_Inverting_Op_Amp.svg)

>[!THEOREM] Theorem: Threshold Voltages
>
>![Non_Inverting_Schmitt_Trigger](./res/Non_Inverting_Schmitt_Trigger.svg)
>
>$$V_{\text{th, high}} = \left(1 + \frac{R_1}{R_2} \right)V_{\text{ref}} - \frac{R_1}{R_2} V_{\text{out, min}}$$
>
>$$V_{\text{th, low}} = \left( 1 + \frac{R_1}{R_2}\right)V_{\text{ref}} - \frac{R_1}{R_2}V_{\text{out, max}}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

## Inverting Schmitt Trigger

![Inverting_Schmitt_Trigger_Op_Amp](./res/Schmitt%20Triggers/Inverting_Schmitt_Trigger_Op_Amp.svg)

>[!THEOREM]
>
>![Inverting_Schmitt_Trigger](./res/Schmitt%20Triggers/Inverting_Schmitt_Trigger.svg)
>
>$$V_{\text{th, low}} = \frac{R_1}{R_1 + R_2}V_{\text{out, min}} + \frac{R_2}{R_1 + R_2}V_{\text{ref}}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>