---
tags:
    - electrical-engineering
---

# Wheatstone Bridge

A **Wheatstone bridge** is an [electronic circuit](../Electronic%20Circuits.md) which is very common in measurement setups. It is comprised or

![Wheatstone_Bridge](./res/Wheatstone_Bridge.svg)

The idea is that three of the [resistors](../Resistors.md) have known [resistance](../Resistors.md) values but the fourth one does not and so its [resistance](../Resistors.md) needs to be measured. To do so, the [Wheatstone bridge](#Wheatstone%20Bridge) is powered using a [DC](../../Systems%20Theory/Signals/DC%20Signal.md) [voltage source](../Voltage%20Source.md) or a [DC](../../Systems%20Theory/Signals/DC%20Signal.md) [current source](../Current%20Source.md) and the [voltage](../../Physics/Voltage.md) across the middle is measured:

![Wheatstone_Bridge_Measurement](./res/Wheatstone_Bridge_Measurement.svg)

>[!THEOREM] Theorem: Thévenin Equivalents of Powered Wheatstone Bridges
>
>A [Wheatstone bridge](#Wheatstone%20Bridge) powered using a [DC](../../Systems%20Theory/Signals/DC%20Signal.md) [voltage source](../Voltage%20Source.md) has the following [Thévenin equivalent](../Network%20Analysis/Thévenin%20Equivalent%20Circuits.md) with respect to the terminals across the middle:
>
>![Voltage_Driven_Wheatstone_Bridge_Thevenin](./res/Voltage_Driven_Wheatstone_Bridge_Thevenin.svg)
>
>$$V_{\text{th}} = \left(\frac{R_2}{R_1 + R_2} - \frac{R_4}{R_3 + R_4} \right)V$$
>
>$$R_{\text{th}} = \frac{R_1 R_2}{R_1 + R_2} + \frac{R_3 R_4}{R_3 + R_4}$$
>
>A [Wheatstone bridge](#Wheatstone%20Bridge) powered using a [DC](../../Systems%20Theory/Signals/DC%20Signal.md) [current source](../Current%20Source.md) has the following [Thévenin equivalent](../Network%20Analysis/Thévenin%20Equivalent%20Circuits.md) with respect to the terminals across the middle:
>
>![Current_Driven_Wheatstone_Bridge_Thevenin](../res/Current_Driven_Wheatstone_Bridge_Thevenin.svg)
>
>$$V_{\text{th}} = \left(\frac{R_2 R_3 - R_1 R_4}{R_1 + R_2 + R_3 + R_4} \right)I$$
>
>$$R_{\text{th}} = \frac{(R_1 + R_3)(R_2 + R_4)}{R_1 + R_2 + R_3 + R_4}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

Since the [voltmeter](./Voltmeter.md) has an extremely high resistance, the [current](../Current.md) flowing across it is negligibly small:

![Wheatstone_Bridge_Thevenin_Measurement](./res/Wheatstone_Bridge_Thevenin_Measurement.svg)

The [voltage](../../Physics/Voltage.md) across $R_{\text{th}}$ is thus approximately zero and so the [voltage](../../Physics/Voltage.md) $V_{\text{b}}$ is pretty much equal to $V_{\text{th}}$. The value of the unknown [resistor](../Resistors.md) can be calculated using a measurement of $V_{\text{b}}$, the known values of the other [resistors](../Resistors.md) and the known supply $V$ or $I$ via the [Thévenin equivalent](../Network%20Analysis/Thévenin%20Equivalent%20Circuits.md) equations.

## Balancing

Calculating the unknown [resistance](../Resistors.md) via the measured [voltage](../../Physics/Voltage.md) $V_{\text{b}}$ is a bit tedious. In practice, the unknown [resistance](../Resistors.md) is determined by "balancing" the [Wheatstone bridge](#Wheatstone%20Bridge).

>[!DEFINITION] Definition: Balanced Wheatstone Bridge
>
>A [Wheatstone bridge](#Wheatstone%20Bridge) is **balanced** when the [voltage](../../Physics/Voltage.md) across it is zero:
>
>$$V_{\text{b}} = 0$$
>

>[!THEOREM] Theorem: Balancing Condition
>
>A [Wheatstone bridge](#Wheatstone%20Bridge) is [balanced](#Balanced) if and only if the [resistances](../Network%20Analysis/One-Ports/Strictly%20Linear%20Resistive%20One-Ports.md) obey the following **balancing condition**:
>
>$$R_1 \cdot R_4 = R_2 \cdot R_3$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

To find the value of the unknown [resistor](../Resistors.md), one of the other [resistors](../Resistors.md) is typically replaced by a [rheostat](../Rheostat.md). The value of the latter is calibrated until the measured $V_{\text{b}}$ is equal to zero and then the value of the unknown [resistor](../Resistors.md) is easily calculated from the [balancing condition](#Balancing) $R_1 \cdot R_4 = R_2 \cdot R_3$.
