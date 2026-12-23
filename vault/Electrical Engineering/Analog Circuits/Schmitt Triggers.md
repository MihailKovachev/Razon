---
tags:
    - analog-circuits
    - electrical-engineering
---

# Schmitt Triggers

A **Schmitt trigger** is a [comparator](../Digital%20Circuits/Comparators.md) with two separate thresholds for the transitions LOW-to-HIGH and HIGH-to-LOW.

![Schmitt_Trigger_Hysteresis_Loop](./res/Schmitt%20Triggers/Schmitt_Trigger_Hysteresis_Loop.svg)

>[!NOTATION]
>
>The following symbols are often used to represent a [non-inverting Schmitt trigger](./Schmitt%20Triggers.md) in [schematics](../Schematics.md):
>
>![Non_Inverting_Schmitt_Trigger_Symbol](./res/Schmitt%20Triggers/Non_Inverting_Schmitt_Trigger_Symbol.svg)
>
>The following symbols are often used to represent an [inverting Schmitt trigger](./Schmitt%20Triggers.md) in [schematics](../Schematics.md):
>
>![Inverting_Schmitt_Trigger_Symbols](./res/Schmitt%20Triggers/Inverting_Schmitt_Trigger_Symbols.svg)
>

## Non-Inverting Schmitt Trigger

![Non_Inverting_Op_Amp_Schmitt_Trigger](./res/Sources/Non_Inverting_Op_Amp_Schmitt_Trigger.svg)

>[!THEOREM] Theorem: Hysteresis Loop
>
>$$\begin{aligned} V_{\text{TL}} & = \left(1 + \frac{R_{\text{ref}}}{R_{\text{f}}}\right)V_{\text{ref}} - \frac{R_{\text{ref}}}{R_{\text{f}}}V_{\text{OH}} \\ V_{\text{TH}} & = \left(1 + \frac{R_{\text{ref}}}{R_{\text{f}}}\right)V_{\text{ref}} - \frac{R_{\text{ref}}}{R_{\text{f}}}V_{\text{OL}} \\ \Delta V_{\text{h}}& = \frac{R_{\text{ref}}}{R_{\text{f}}} (V_{\text{OH}} - V_{\text{OL}})\end{aligned}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

## Inverting Op-Amp Schmitt Trigger

An [inverting Schmitt trigger](./Schmitt%20Triggers.md) can be implemented using an [operational amplifier](./Operational%20Amplifiers.md) in [positive feedback](./Operational%20Amplifiers.md#Positive%20Feedback) with two [resistors](../Resistors.md):

![Inverting_Op_Amp_Schmitt_Trigger](./res/Schmitt%20Triggers/Inverting_Op_Amp_Schmitt_Trigger.svg)

>[!THEOREM] Theorem: Hysteresis Loop
>
>$$\begin{aligned}V_{\text{TL}} & = \frac{R_{\text{f}}}{R_{\text{ref}} + R_{\text{f}}}V_{\text{ref}} + \frac{R_{\text{ref}}}{R_{\text{ref}} + R_{\text{f}}}V_{\text{OL}} \\ V_{\text{TH}} & = \frac{R_{\text{f}}}{R_{\text{ref}} + R_{\text{f}}}V_{\text{ref}} + \frac{R_{\text{ref}}}{R_{\text{ref}} + R_{\text{f}}}V_{\text{OH}} \\ \Delta V_{\text{h}} & = \frac{R_{\text{ref}}}{R_{\text{ref}} + R_{\text{f}}} (V_{\text{OH}} - V_{\text{OL}})\end{aligned}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>