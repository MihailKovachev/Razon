---
tags:
    - electrical-engineering
---

# Quarter Measurement Bridge

A **quarter measurement bridge** is a variation of the [Wheatstone bridge](./Wheatstone%20Bridge.md) in which one of the [components](../Electronic%20Components.md) is a [sensor](./Sensors.md), while the rest are passives with a specific [impedance](../Impedance.md) $Z$ which is chosen so as to match the [sensor](./Sensors.md)'s nominal [impedance](../Impedance.md) at the equilibrium of the measurement setup:

![Quarter_Measurement_Bridge](./res/Quarter_Measurement_Bridge.svg)

At equilibrium, the [Wheatstone bridge](./Wheatstone%20Bridge.md) is [balanced](./Wheatstone%20Bridge.md), since all four [components](../Electronic%20Components.md) have the same [impedance](../Impedance.md) $Z$. As the [sensor](./Sensors.md) measures whatever it measures, its [impedance](../Impedance.md) changes by $\Delta Z$ and this is reflected by $V_{\text{b}}$ as follows:

$$\begin{aligned} V_{\text{b}} & = \pm V\frac{\Delta Z}{4Z + 2\Delta Z} \approx \pm \frac{V}{4}\frac{\Delta Z}{Z} & \text{(Voltage Supply)} \\ V_{\text{b}} & = \pm I \frac{Z \Delta Z}{4Z + \Delta Z} \approx \pm \frac{I}{4} \Delta Z & \text{(Current Supply)}\end{aligned}$$

The sensitivity is the following:

||Voltage Supply|Current Supply|
|:--:|:--:|:--:|
|**Absolute Sensitivity** $\frac{\mathrm{d}V_{\text{b}}}{\mathrm{d}(\Delta Z)}$|$$\pm \frac{V}{4Z \left(1 + \frac{\Delta Z}{2Z}\right)^2}$$|$$\pm \frac{I}{4\left( 1 + \frac{\Delta Z}{4Z} \right)^2}$$|
|**Relative Sensitivity** $\frac{\mathrm{d}V_{\text{b}}}{\mathrm{d}(\Delta Z / Z)}$|$$\pm \frac{V}{4 \left(1 + \frac{\Delta Z}{2Z}\right)^2}$$|$$\pm \frac{I Z}{4\left( 1 + \frac{\Delta Z}{4Z} \right)^2}$$|

The $\pm$ sign depends on whether the [sensor](./Sensors.md) is on the left or the right branch and whether it is in the upper or the lower part of that branch's [voltage divider](../Analog%20Circuits/Voltage%20Divider.md):

||**Upper Position** ($Z_1$ or $Z_3$)|**Lower Position** ($Z_2$ or $Z_4$)|
|:--:|:--:|:--:|
|**Left Branch**|$$-$$|$$+$$|
|**Right Branch**|$$+$$|$$-$$|

The [quarter measurement bridge](./Quarter%20Measurement%20Bridge.md) is useful due to its simplicity and inexpensiveness. Furthermore, by changing the type of supply ([voltage source](../Voltage%20Source.md) vs [current source](../Current%20Source.md)), one can either measure the relative change $\frac{\Delta Z}{Z}$ or the absolute change $\Delta Z$, respectively. However, the [quarter measurement bridge](./Quarter%20Measurement%20Bridge.md) only produces an approximately linear measurement and does not account for unwanted temperature drifts.