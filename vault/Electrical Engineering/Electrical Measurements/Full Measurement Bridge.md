---
tags:
    - electrical-engineering
---

# Full Measurement Bridge

A **full measurement bridge** is a variation of the [Wheatstone bridge](./Wheatstone%20Bridge.md) in which all four [components](../Electronic%20Components.md) are [sensors](./Sensors.md). The layout is set up in such a way that the measured phenomenon causes equal but opposite changes $+\Delta Z_{\text{M}}$ and $-\Delta Z_{\text{M}}$ in the [impedance](../Impedance.md) of adjacent [sensors](./Sensors.md) (such that diagonally opposite [sensors](./Sensors.md) experience changes of the same sign):

![Full_Measurement_Bridge](./res/Full_Measurement_Bridge.svg)

At equilibrium, the [Wheatstone bridge](./Wheatstone%20Bridge.md) is [balanced](./Wheatstone%20Bridge.md), since all four [sensors](./Sensors.md) have the same [impedance](../Impedance.md) $Z$. As the [sensors](./Sensors.md) measure whatever they measure, their [impedance](../Impedance.md) changes by $\pm \Delta Z_{\text{M}}$ and this is reflected by $V_{\text{b}}$ as follows:

$$\begin{aligned} V_{\text{b}} & = \pm V \frac{\Delta Z_{\text{M}}}{Z} & \text{(Voltage Supply)} \\ V_{\text{b}} & = \pm I \Delta Z_{\text{M}} & \text{(Current Supply)}\end{aligned}$$

The sensitivity is the following:

||Voltage Supply|Current Supply|
|:--:|:--:|:--:|
|**Absolute Sensitivity** $\frac{\mathrm{d}V_{\text{b}}}{\mathrm{d}(\Delta Z_{\text{M}})}$|$$\pm \frac{V}{Z}$$|$$\pm I$$|
|**Relative Sensitivity** $\frac{\mathrm{d}V_{\text{b}}}{\mathrm{d}(\Delta Z_{\text{M}} / Z)}$|$$\pm V$$|$$\pm I Z$$|

The $\pm$ sign depends on which diagonal pair of [sensors](./Sensors.md) measures $+\Delta Z_{\text{M}}$ vs which measures $-\Delta Z_{\text{M}}$:

|**Sensors with** $+\Delta Z_{\text{M}}$|**Sensors with** $-\Delta Z_{\text{M}}$|**Sign of** $V_{\text{b}}$|
|:--:|:--:|:--:|
|Upper-Left & Lower-Right|Lower-Left & Upper-Right|$$-$$|
|Lower-Left & Upper-Right|Upper-Left & Lower-Right|$$+$$|

The [full measurement bridge](./Full%20Measurement%20Bridge.md) provides several advantages over both the [quarter measurement bridge](./Quarter%20Measurement%20Bridge.md) and the [half measurement bridge](./Half%20Measurement%20Bridge.md), such as a completely linear measurement across both supply types and double the sensitivity of the [half measurement bridge](./Half%20Measurement%20Bridge.md) (four times that of the [quarter measurement bridge](./Quarter%20Measurement%20Bridge.md)). Furthermore, it offers superior suppression of temperature drifts without requiring thermally isolated passive [components](../Electronic%20Components.md). Specifically, the [impedance](../Impedance.md) of one diagonal pair of [sensors](./Sensors.md) can be expressed as $Z + \Delta Z_{\text{M}} + \Delta Z_{\text{T}}$, while the [impedance](../Impedance.md) of the other diagonal pair is $Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}}$. The measured phenomenon produces deviations $\pm \Delta Z_{\text{M}}$ with opposite signs in adjacent [sensors](./Sensors.md), whereas uniform temperature changes produce the deviation $+\Delta Z_{\text{T}}$ in the same direction across all four [sensors](./Sensors.md). Plugging these into the formula for $V_{\text{b}}$, we get the following:

$$\begin{aligned} |V_{\text{b}}| & = \left|V \frac{\Delta Z_{\text{M}}}{Z\left(1 + \frac{\Delta Z_{\text{T}}}{Z}\right)}\right| & \text{(Voltage Supply)} \\ |V_{\text{b}}| & = \left|I \Delta Z_{\text{M}}\right| & \text{(Current Supply)}\end{aligned}$$

>[!PROOF]- Proof: Derivation of Temperature Drift Suppression
>
>![Powered_Wheatstone_Bridge](./res/Powered_Wheatstone_Bridge.svg)
>
>Using the general formula of the [Wheatstone bridge](./Wheatstone%20Bridge.md) with $Z_1 = Z_4 = Z + \Delta Z_{\text{M}} + \Delta Z_{\text{T}}$ and $Z_2 = Z_3 = Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}}$:
>
>$$\begin{aligned} V_{\text{b}} & \approx \left(\frac{Z_2}{Z_1 + Z_2} - \frac{Z_4}{Z_3 + Z_4}\right) V \\ & = \left(\frac{Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}}}{(Z + \Delta Z_{\text{M}} + \Delta Z_{\text{T}}) + (Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}})} - \frac{Z + \Delta Z_{\text{M}} + \Delta Z_{\text{T}}}{(Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}}) + (Z + \Delta Z_{\text{M}} + \Delta Z_{\text{T}})}\right)V \\ & = \left(\frac{Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}}}{2Z + 2\Delta Z_{\text{T}}} - \frac{Z + \Delta Z_{\text{M}} + \Delta Z_{\text{T}}}{2Z + 2\Delta Z_{\text{T}}}\right)V \\ & = \left(\frac{(Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}}) - (Z + \Delta Z_{\text{M}} + \Delta Z_{\text{T}})}{2(Z + \Delta Z_{\text{T}})}\right)V \\ & = \left(\frac{Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}} - Z - \Delta Z_{\text{M}} - \Delta Z_{\text{T}}}{2(Z + \Delta Z_{\text{T}})}\right)V \\ & = \left(\frac{-2\Delta Z_{\text{M}}}{2(Z + \Delta Z_{\text{T}})}\right)V \\ & = -V\frac{\Delta Z_{\text{M}}}{Z + \Delta Z_{\text{T}}} \\ & = -V\frac{\Delta Z_{\text{M}}}{Z\left(1 + \frac{\Delta Z_{\text{T}}}{Z}\right)} \qquad \text{(Voltage Supply)}\end{aligned}$$
>
>
>
>$$\begin{aligned} V_{\text{b}} & \approx \left(\frac{Z_2 Z_3 - Z_1 Z_4}{Z_1 + Z_2 + Z_3 + Z_4}\right) I \\ & = \left(\frac{(Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}})^2 - (Z + \Delta Z_{\text{M}} + \Delta Z_{\text{T}})^2}{(Z + \Delta Z_{\text{M}} + \Delta Z_{\text{T}}) + (Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}}) + (Z - \Delta Z_{\text{M}} + \Delta Z_{\text{T}}) + (Z + \Delta Z_{\text{M}} + \Delta Z_{\text{T}})}\right)I \\ & = \left(\frac{\left((Z + \Delta Z_{\text{T}}) - \Delta Z_{\text{M}}\right)^2 - \left((Z + \Delta Z_{\text{T}}) + \Delta Z_{\text{M}}\right)^2}{4Z + 4\Delta Z_{\text{T}}}\right)I \\ & = \left(\frac{\left((Z + \Delta Z_{\text{T}})^2 - 2(Z + \Delta Z_{\text{T}})\Delta Z_{\text{M}} + \Delta Z_{\text{M}}^2\right) - \left((Z + \Delta Z_{\text{T}})^2 + 2(Z + \Delta Z_{\text{T}})\Delta Z_{\text{M}} + \Delta Z_{\text{M}}^2\right)}{4(Z + \Delta Z_{\text{T}})}\right)I \\ & = \left(\frac{-4(Z + \Delta Z_{\text{T}})\Delta Z_{\text{M}}}{4(Z + \Delta Z_{\text{T}})}\right)I \\ & = -I\Delta Z_{\text{M}} \qquad \text{(Current Supply)}\end{aligned}$$
>
>Analogous for the opposite configuration.
>

At equilibrium, the measured phenomenon produces no changes ($\Delta Z_{\text{M}} = 0$) and so $V_{\text{b}} = 0$ is maintained regardless of $\Delta Z_{\text{T}}$ (the [bridge](./Wheatstone%20Bridge.md) remains [balanced](./Wheatstone%20Bridge.md)). Outside equilibrium, suppression works for a voltage supply thanks to the fact that $\Delta Z_{\text{T}}$ is usually much smaller than $Z$ and so $\frac{\Delta Z_{\text{T}}}{Z} \approx 0$. In the case of a [current source](../Current%20Source.md) supply, the temperature drift $\Delta Z_{\text{T}}$ cancels out completely, making the measurement immune to uniform temperature changes even outside equilibrium.

The main disadvantages of the [full measurement bridge](./Full%20Measurement%20Bridge.md) are its higher cost and complexity due to requiring four [sensors](./Sensors.md), as well as the mechanical and engineering challenge of arranging all four [sensors](./Sensors.md) such that the measured phenomenon induces equal-magnitude changes $\pm \Delta Z_{\text{M}}$ with opposite signs in adjacent pairs while keeping all four at the same temperature.