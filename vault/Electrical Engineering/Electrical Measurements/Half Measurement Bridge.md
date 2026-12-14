---
tags:
    - electrical-engineering
---

# Half Measurement Bridge

A **half measurement bridge** is a variation of the [Wheatstone bridge](./Wheatstone%20Bridge.md) in which the two [components](../Electronic%20Components.md) in one branch are [sensors](./Sensors.md), while the rest are passives with a specific [impedance](../Impedance.md) $Z$ which is chosen so as to match the [sensor](./Sensors.md)'s nominal [impedance](../Impedance.md) at the equilibrium of the measurement setup. The layout is set up in such a way that the measured phenomenon causes equal but opposite changes $+\Delta Z_{\text{M}}$ and $-\Delta Z_{\text{M}}$ in the [impedance](../Impedance.md) of the [sensors](./Sensors.md):

![Half_Measurement_Bridge](./res/Half_Measurement_Bridge.svg)

At equilibrium, the [Wheatstone bridge](./Wheatstone%20Bridge.md) is [balanced](./Wheatstone%20Bridge.md), since all four [components](../Electronic%20Components.md) have the same [impedance](../Impedance.md) $Z$. As the [sensors](./Sensors.md) measure whatever they measure, their [impedance](../Impedance.md) changes by $\pm \Delta Z_{\text{M}}$ and this is reflected by $V_{\text{b}}$ as follows:

$$\begin{aligned} V_{\text{b}} & = \pm \frac{V}{2} \frac{\Delta Z_{\text{M}}}{Z} & \text{(Voltage Supply)} \\ V_{\text{b}} & = \pm \frac{I}{2}\Delta Z_{\text{M}} & \text{(Current Supply)}\end{aligned}$$

The sensitivity is the following:

||Voltage Supply|Current Supply|
|:--:|:--:|:--:|
|**Absolute Sensitivity** $\frac{\mathrm{d}V_{\text{b}}}{\mathrm{d}(\Delta Z_{\text{M}})}$|$$\pm \frac{V}{2Z}$$|$$\pm \frac{I}{2}$$|
|**Relative Sensitivity** $\frac{\mathrm{d}V_{\text{b}}}{\mathrm{d}(\Delta Z_{\text{M}} / Z)}$|$$\pm \frac{V}{2}$$|$$\pm \frac{I Z}{2}$$|

The $\pm$ sign depends on whether the [sensors](./Sensors.md) are on the left or the right branch and on which [sensor](./Sensors.md) measures $+\Delta Z_{\text{M}}$ vs which measures $-\Delta Z_{\text{M}}$:

||**Upper Sensor** $+\Delta Z_{\text{M}}$|**Lower Sensor** $+\Delta Z_{\text{M}}$|
|:--:|:--:|:--:|
|**Left Branch**|$$-$$|$$+$$|
|**Right Branch**|$$+$$|$$-$$|

The [half measurement bridge](./Half%20Measurement%20Bridge.md) provides several advantages over the [quarter measurement bridge](./Quarter%20Measurement%20Bridge.md) such as a completely linear measurement and a higher sensitivity. Furthermore, it suppresses temperature drifts. Specifically, the [impedance](../Impedance.md) of one [sensor](./Sensors.md) can be expressed as $Z + \Delta Z_{\text{M}} + \Delta Z_{\text{T}}$, while the [impedance](../Impedance.md) of the other is $Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}}$. The measured phenomenon produces deviations $\pm \Delta Z_{\text{M}}$ with different signs in the two [sensors](./Sensors.md), but temperature changes produce the deviation $+\Delta Z_{\text{T}}$ in the same direction for both [sensors](./Sensors.md). Plugging these into the formula for $V_{\text{b}}$ and assuming that the two passive [components](../Electronic%20Components.md) are isolated from temperature changes, we get the following:

$$\begin{aligned} |V_{\text{b}}| & = \left|\frac{V}{2} \frac{\Delta Z_{\text{M}}}{Z\left(1 + \frac{\Delta Z_{\text{T}}}{Z}\right)}\right| & \text{(Voltage Supply)} \\ |V_{\text{b}}| & = \left| \frac{I}{2}\frac{\Delta Z_{\text{M}}}{1 + \frac{\Delta Z_{\text{T}}}{2Z}}\right| & \text{(Current Supply)}\end{aligned}$$

>[!PROOF]- Proof: Derivation of Temperature Drift Suppression
>
>![Powered_Wheatstone_Bridge](./res/Powered_Wheatstone_Bridge.svg)
>
>Using the general formula of the [Wheatstone bridge](./Wheatstone%20Bridge.md) with $Z_1 = Z + \Delta Z_{\text{M}} + \Delta Z_{\text{T}}$, $Z_2 = Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}}$, $Z_3 = Z_4 = Z$:
>
>$$\begin{aligned} V_{\text{b}} & \approx \left(\frac{Z_2}{Z_1 + Z_2} - \frac{Z_4}{Z_3 + Z_4}\right) V \\ & = \left(\frac{Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}}}{(Z + \Delta Z_{\text{M}} + \Delta Z_{\text{T}}) + (Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}})} - \frac{Z}{Z + Z}\right)V \\ & = \left(\frac{Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}}}{2Z + 2\Delta Z_{\text{T}}} - \frac{Z}{2Z}\right)V \\ & = \left(\frac{Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}}}{2(Z + \Delta Z_{\text{T}})} - \frac{1}{2}\right)V \\ & = \left(\frac{(Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}}) - (Z + \Delta Z_{\text{T}})}{2(Z + \Delta Z_{\text{T}})}\right)V \\ & = \left(\frac{Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}} - Z - \Delta Z_{\text{T}}}{2(Z + \Delta Z_{\text{T}})}\right)V \\ & = \left(\frac{-\Delta Z_{\text{M}}}{2(Z + \Delta Z_{\text{T}})}\right)V \\ & = -\frac{V}{2}\frac{\Delta Z_{\text{M}}}{Z + \Delta Z_{\text{T}}} \\ & = -\frac{V}{2}\frac{\Delta Z_{\text{M}}}{Z\left(1 + \frac{\Delta Z_{\text{T}}}{Z}\right)} \qquad \text{(Voltage Supply)}\end{aligned}$$
>
>
>
>$$\begin{aligned} V_{\text{b}} & \approx \left(\frac{Z_2 Z_3 - Z_1 Z_4}{Z_1 + Z_2 + Z_3 + Z_4}\right) I \\ & = \left(\frac{(Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}})Z - (Z + \Delta Z_{\text{M}} + \Delta Z_{\text{T}})Z}{(Z + \Delta Z_{\text{M}} + \Delta Z_{\text{T}}) + (Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}}) + Z + Z}\right)I \\ & = \left(\frac{(Z^2 - Z\Delta Z_{\text{M}} + Z\Delta Z_{\text{T}}) - (Z^2 + Z\Delta Z_{\text{M}} + Z\Delta Z_{\text{T}})}{4Z + 2\Delta Z_{\text{T}}}\right)I \\ & = \left(\frac{Z^2 - Z\Delta Z_{\text{M}} + Z\Delta Z_{\text{T}} - Z^2 - Z\Delta Z_{\text{M}} - Z\Delta Z_{\text{T}}}{4Z + 2\Delta Z_{\text{T}}}\right)I \\ & = \left(\frac{-2Z\Delta Z_{\text{M}}}{2(2Z + \Delta Z_{\text{T}})}\right)I \\ & = \left(\frac{-Z\Delta Z_{\text{M}}}{2Z + \Delta Z_{\text{T}}}\right)I \\ & = -\frac{I}{2}\frac{Z\Delta Z_{\text{M}}}{Z + \frac{\Delta Z_{\text{T}}}{2}} \\ & = -\frac{I}{2}\frac{Z\Delta Z_{\text{M}}}{Z\left(1 + \frac{\Delta Z_{\text{T}}}{2Z}\right)} \\ & = -\frac{I}{2}\frac{\Delta Z_{\text{M}}}{1 + \frac{\Delta Z_{\text{T}}}{2Z}} \qquad \text{(Current Supply)}\end{aligned}$$
>
>Analogous for the other configurations.
>

At equilibrium, the measured phenomenon produces no changes ($\Delta Z_{\text{M}} = 0$) and so $V_{\text{b}} = 0$ is maintained regardless of $\Delta Z_{\text{T}}$ (the [bridge](./Wheatstone%20Bridge.md) remains [balanced](./Wheatstone%20Bridge.md)). Outside equilibrium, suppression works thanks to the fact that, typically, $\Delta Z_{\text{T}}$ is usually much smaller than $Z$ and so $\frac{\Delta Z_{\text{T}}}{Z} \approx 0$. This suppression is twice as effective in the case of a [current source](../Current%20Source.md) supply, since the fraction is additionally divided by two.

The main disadvantages of the [half measurement bridge](./Half%20Measurement%20Bridge.md) are that it is more expensive due to the presence of two [sensors](./Sensors.md) and the fact that making the setup such that the measured phenomenon produces identical but oppositely signed changes $\pm \Delta Z_{\text{M}}$ is often an engineering challenge requiring creativity.