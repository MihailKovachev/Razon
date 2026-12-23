---
tags:
    - analog-circuits
    - electrical-engineering
---

# Differential Amplifiers

A **differential amplifier** is an [electronic circuit](../../Electronic%20Circuits.md) which takes the difference in the [potential](../../../Physics/Classical%20Electromagnetism/Electric%20Potential.md) between two of its inputs and forwards it to its output.

## Single Op-Amp Differential Amplifier

One way to implement a [differential amplifier](#Differential%20Amplifiers) is using an [op-amp](../Operational%20Amplifiers.md) and four [resistors](../../Resistors.md):

![Single_Op_Amp_Differential_Amplifier](../res/Single_Op_Amp_Differential_Amplifier.svg)

>[!THEOREM] Theorem: Single Op-Amp Differential Amplifier
>
>Under the [ideal op-amp model](../Operational%20Amplifiers.md#Ideal%20Op-Amp%20Model), the output of the [single op-amp differential amplifier](#Single%20Op-Amp%20Differential%20Amplifier) is the following:
>
>$$v_{\text{out}}(t) = \left( \frac{R_{\text{g}}}{R_{+}+R_{\text{g}}} \right)\left( 1 + \frac{R_{\text{f}}}{R_{-}} \right)v_{\text{in},+}(t) - \frac{R_{\text{f}}}{R_{-}}v_{\text{in},-}(t)$$
>
>>[!PROOF]-
>>
>>Thanks to the [op-amp](../Operational%20Amplifiers.md)'s high input impedance, no [current](../../Current.md) flows into the $+$ terminal and the [resistors](../../Resistors.md) $R_{+}$ and $R_{\text{g}}$ form a [voltage divider](../Voltage%20Divider.md):
>>
>>$$\varphi_{+} = \frac{R_{\text{g}}}{R_{+} + R_{\text{g}}} v_{\text{in},+}$$
>>
>

When the [resistors](../../Resistors.md) are chosen such that $\frac{R_{\text{f}}}{R_{-}} = \frac{R_{\text{g}}}{R_{+}}$, the output is the difference $v_{\text{in},+} - v_{\text{in},-}$ scaled by $\frac{R_{\text{f}}}{R_{\text{-}}}$:

$$\frac{R_{\text{f}}}{R_{-}} = \frac{R_{\text{g}}}{R_{+}} \implies v_{\text{out}} = \frac{R_{\text{f}}}{R_{-}} (v_{\text{in},+} - v_{\text{in},-})$$

Furthermore, if all [resistors](../../Resistors.md) are chosen with an equal value, then the output is simply equal to the difference of the inputs:

$$R_{+} = R_{-} = R_{\text{f}} = R_{\text{g}} \implies v_{\text{out}} = v_{\text{in},+} - v_{\text{in},-}$$

The major pros of the [single op-amp differential amplifier](#Single%20Op-Amp%20Differential%20Amplifier) can be summarized as follows:

- It is very simple, cheap and compact.
- Noise picked up by both inputs cancels out at the output.
- The input $v_{\text{in},+}$ can safely take very positive or very negative values, thanks to the [voltage divider](../Voltage%20Divider.md) at the $+$ terminal.

The major cons of the [single op-amp differential amplifier](#Single%20Op-Amp%20Differential%20Amplifier) can be summarized as follows:

- The input impedance is asymmetric and dependent on the other input. It is also relatively low, since the inputs do not look directly into the [op-amp](../Operational%20Amplifiers.md)'s inputs.
- The rejection of shared noise relies on the strict balance $\frac{R_{\text{f}}}{R_{-}} = \frac{R_{\text{g}}}{R_{+}}$. Even [resistors](../../Resistors.md) with 1 % tolerance still let enough noise leak through.
- It is hard to tune because adjustments require changing two [resistors](../../Resistors.md) simultaneously, while keeping the ratios identical.
 
## Dual Op-Amp Differential Amplifier

A [differential amplifier](#Differential%20Amplifiers) can be implemented using two [op-amp](../Operational%20Amplifiers.md) and five [resistors](../../Resistors.md) by chaining an [inverting amplifier](../Inverting%20Amplifiers.md#Op-Amp%20Inverting%20Amplifier) with an [inverting summing amplifier](../Summing%20Amplifiers.md#Inverting%20Op-Amp%20Summing%20Amplifier):

![Dual_Op_Amp_Differential_Amplifier](../res/Dual_Op_Amp_Differential_Amplifier.svg)

The [inverting amplifier](../Inverting%20Amplifiers.md#Op-Amp%20Inverting%20Amplifier) inverts $v_{\text{in},1}$ and passes the result onto the [inverting summing amplifier](../Summing%20Amplifiers.md#Inverting%20Op-Amp%20Summing%20Amplifier). The latter builds a weighted sum of this result with $v_{\text{in},2}$, while inverting both. Since the output of the [inverting amplifier](../Inverting%20Amplifiers.md#Op-Amp%20Inverting%20Amplifier) already inverted $v_{\text{in},1}$ in its output, the double inversion results in the restoration of the original polarity.

>[!THEOREM] Theorem: Dual Op-Amp Differential Amplifier
>
>Under the [ideal op-amp model](../Operational%20Amplifiers.md#Ideal%20Op-Amp%20Model), the output of the [dual op-amp differential amplifier](#Dual%20Op-Amp%20Differential%20Amplifier) is the following:
>
>$$v_{\text{out}} = \frac{R_{\text{f},1} R_{\text{f},2}}{R_1 R_3}v_{\text{in}, 1} - \frac{R_{\text{f},2}}{R_2}v_{\text{in},2}$$
>
>>[!PROOF]-
>>
>>The output of the [inverting amplifier](../Inverting%20Amplifiers.md#Op-Amp%20Inverting%20Amplifier) is independent of any load and we can use the corresponding formula directy:
>>
>>$$v_{\text{out, inv-amp}} = -\frac{R_{\text{f},1}}{R_2}v_{\text{in},1}$$
>>
>>This gets passed via $R_3$ an input into the [inverting summing amplifier](../Summing%20Amplifiers.md#Inverting%20Op-Amp%20Summing%20Amplifier) together with $v_{\text{in},2}$ via $R_2$. We use the corresponding formula:
>>
>>$$\begin{aligned}v_{\text{out}} & = -\frac{R_{\text{f},2}}{R_3} v_{\text{out, inv-amp}} - \frac{R_{\text{f},2}}{R_2} \\ & = -\frac{R_{\text{f},2}}{R_3} \cdot \left(-\frac{R_{\text{f},1}}{R_1}v_{\text{in}, 1}\right) - \frac{R_{\text{f},2}}{R_2}v_{\text{in},2} \\ & = \frac{R_{\text{f},1} R_{\text{f},2}}{R_1 R_3}v_{\text{in}, 1} - \frac{R_{\text{f},2}}{R_2}v_{\text{in},2}\end{aligned}$$
>>
>

By choosing the [resistors](../../Resistors.md) such that $R_1 = R_{\text{f},1}$ and $R_2 = R_3 = R_{\text{f},2}$, the output corresponds directly to the difference between $v_{\text{in},1}$ and $v_{\text{in},2}$:

$$R_1 = R_{\text{f},1} \text{ and } R_2 = R_3 = R_{\text{f},2} \implies v_{\text{out}} = v_{\text{in},1} - v_{\text{in},2}$$

## Instrumentation Amplifier

The **instrumentation amplifier** is an upgrade of the [single op-amp differential amplifier](#Single%20Op-Amp%20Differential%20Amplifier):

![Instrumentation_Amplifier](../res/Instrumentation_Amplifier.svg)

The inputs $v_{\text{in,1}}$ and $v_{\text{in},2}$ are connected to the [non-inverting inputs](../Operational%20Amplifiers.md) of two additional [op-amps](../Operational%20Amplifiers.md). When the latter are not in [saturation](../Operational%20Amplifiers.md), they establish [virtual shorts](../Operational%20Amplifiers.md) which force the [inverting](../Operational%20Amplifiers.md) terminals to the same [potential](../../../Physics/Classical%20Electromagnetism/Electric%20Potential.md) as the [non-inverting](../Operational%20Amplifiers.md) terminals: $v_{\text{in},1}$ and $v_{\text{in},2}$ are thus also at the [inverting](../Operational%20Amplifiers.md) terminals. Since $R_{\text{gain}}$ is connected across these two terminals, the [voltage](../../../Physics/Voltage.md) across it is the difference $v_{\text{in},1} - v_{\text{in},2}$.

>[!THEOREM] Theorem: Instrumentation Amplifier
>
>Under the [ideal op-amp model](../Operational%20Amplifiers.md#Ideal%20Op-Amp%20Model), the output of the [dual op-amp differential amplifier](#Dual%20Op-Amp%20Differential%20Amplifier) is the following:
>
>$$v_{\text{out}}=\left[\left(1+\frac{R_{\text{f},3}}{R_1}\right)\frac{R_{\text{gnd}}}{R_2+R_{\text{gnd}}}\left(1+\frac{R_{\text{f},2}}{R_{\text{gain}}}\right)+\frac{R_{\text{f},3}R_{\text{f},1}}{R_1 R_{\text{gain}}}\right]v_{\text{in},2}-\left[\frac{R_{\text{f},3}}{R_1}\left(1+\frac{R_{\text{f},1}}{R_{\text{gain}}}\right)+\left(1+\frac{R_{\text{f},3}}{R_1}\right)\frac{R_{\text{gnd}}}{R_2+R_{\text{gnd}}}\frac{R_{\text{f},2}}{R_{\text{gain}}}\right]v_{\text{in},1}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>