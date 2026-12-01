---
tags:
    - electronic-components
    - electrical-engineering
---

# Bipolar Junction Transistors

A **bipolar junction transistor** is an [electronic component](../Electronic%20Components.md) consisting of two consecutive [P-N junctions](../../Chemistry/P-N%20Junctions.md):

![BJT](./res/BJT.svg)

In a **PNP transistor**, an [n-type region](../../Chemistry/N-Type%20Semiconductors.md) is sandwiched between two [p-type region](../../Chemistry/P-Type%20Semiconductors.md), while in an **NPN transistor**, a [p-type region](../../Chemistry/P-Type%20Semiconductors.md) is sandwiched between two [n-type regions](../../Chemistry/N-Type%20Semiconductors.md). 

The three regions are as follows:

- The **emitter** (E) is one of the two identically [doped](../../Chemistry/Semiconductor%20Doping.md) regions, specifically the one with the higher [dopant concentration](../../Chemistry/Semiconductor%20Doping.md). Its name comes from the fact that the [majority charge carriers](TODO) responsible for the flow of [current](../Current.md) will be "emitted" by it.
- The **base** (B) is the region in the middle. It has a [dopant concentration](../../Chemistry/Semiconductor%20Doping.md) sitting somewhere midway between that of the [emitter](#Bipolar%20Junction%20Transistors) and [collector](#Bipolar%20Junction%20Transistors).
- The **collector** (C) is the other of the two identically [doped](../../Chemistry/Semiconductor%20Doping.md) regions, specifically the one with the lower [dopant concentration](../../Chemistry/Semiconductor%20Doping.md). Its name comes from the fact that it will be *collecting* the [majority charge carriers](TODO) coming from the [emitter](#Bipolar%20Junction%20Transistors).

Typical [dopant concentrations](../../Chemistry/Semiconductor%20Doping.md) for [emitter](#Bipolar%20Junction%20Transistors), [base](#Bipolar%20Junction%20Transistors) and [collector](#Bipolar%20Junction%20Transistors) are on the order of $10^{19}\,\mathrm{cm}^{-3}$, $10^{17} \,\mathrm{cm}^{-3}$ and $10^{15}\,\mathrm{cm}^{-3}$, respectively.

>[!NOTATION] Notation: Schematic Symbols
>
>The following symbols are used for [bipolar junction transistors](#Bipolar%20Junction%20Transistors).
>
>![BJT_Symbols](./res/BJT_Symbols.svg)
>
>The symbols may be rotated or mirrored in arbitrary ways, but can always be interpreted correctly using the following:
>
>- The arrow is always at the [emitter](#Bipolar%20Junction%20Transistors).
>- If the arrow points towards the [base](#Bipolar%20Junction%20Transistors), then the [transistor](#Bipolar%20Junction%20Transistors) is [PNP](#Bipolar%20Junction%20Transistors).
>- If the arrow points away from the [base](#Bipolar%20Junction%20Transistors), then the [transistor](#Bipolar%20Junction%20Transistors) is [NPN](#Bipolar%20Junction%20Transistors).
>
>>[!TIP]
>>
>>One way to remember this is that the arrow always shows whether [conventional current](../Current.md) flows into or out of the [emitter](#Bipolar%20Junction%20Transistors) during normal operation.
>>
>

![BJT_V_I_Convention](./res/BJT_V_I_Convention.svg)

>[!DEFINITION] Definition: Common-Base Current Gain
>
>The **common-base DC current gain** is the ratio of [collector](#Bipolar%20Junction%20Transistors) [current](../Current.md) to [emitter](#Bipolar%20Junction%20Transistors) [current](../Current.md):
>
>$$\frac{|I_{\text{C}}|}{|I_{\text{E}}|}$$
>
>>[!NOTATION]
>>
>>$$\alpha$$
>>
>

>[!DEFINITION] Definition: Common-Emitter DC Current Gain
>
>The **common-emitter DC current gain** is the ratio of [collector](#Bipolar%20Junction%20Transistors) [current](../Current.md) to [base](#Bipolar%20Junction%20Transistors) [current](../Current.md):
>
>$$\frac{|I_{\text{C}}|}{|I_{\text{B}}|}$$
>
>>[!NOTATION]
>>
>>$$B$$
>>
>

>[!DEFINITION] Definition: Common-Emitter AC Current Gain
>
>
>

## Cutoff Operation

A [BJT](#Bipolar%20Junction%20Transistors) is in **cutoff operation** when both of its [P-N junctions](../../Chemistry/P-N%20Junctions.md) are in [reverse bias](../../Chemistry/P-N%20Junctions.md#Reverse%20Bias).

## Forward-Active Operation

A [BJT](#Bipolar%20Junction%20Transistors) is in **forward-active operation** when its [base](#Bipolar%20Junction%20Transistors)-[emitter](#Bipolar%20Junction%20Transistors) [junction](../../Chemistry/P-N%20Junctions.md) is in [forward bias](../../Chemistry/P-N%20Junctions.md#Forward%20Bias), while its [base](#Bipolar%20Junction%20Transistors)-[collector](#Bipolar%20Junction%20Transistors) [junction](../../Chemistry/P-N%20Junctions.md) is in [reverse bias](../../Chemistry/P-N%20Junctions.md#Reverse%20Bias).

![BJT_forward_active_currents](./res/BJT_forward_active_currents.svg)

The [base](#Bipolar%20Junction%20Transistors)-[emitter](#Bipolar%20Junction%20Transistors) [voltage](../../Physics/Voltage.md) ($V_{\text{BE}} \approx -0.7 \,\mathrm{V}$ for [PNP](#Bipolar%20Junction%20Transistors) and $V_{\text{BE}} \approx 0.7 \,\mathrm{V}$ for [NPN](#Bipolar%20Junction%20Transistors)) is responsible for the [emitter](#Bipolar%20Junction%20Transistors) [current](../Current.md) $I_{\text{E}}$:

- It injects [majority charge carriers](../../Chemistry/Semiconductor%20Doping.md) from the [emitter](#Bipolar%20Junction%20Transistors) as [minority charge carriers](../../Chemistry/Semiconductor%20Doping.md) into the [base](#Bipolar%20Junction%20Transistors), causing the [current](../Current.md) $I_{\text{EB}}$ ([holes](TODO) for [PNP](#Bipolar%20Junction%20Transistors) and [electrons](TODO) for [NPN](#Bipolar%20Junction%20Transistors)).
- It also injects [majority charge carriers](../../Chemistry/Semiconductor%20Doping.md) from the [base](#Bipolar%20Junction%20Transistors) as [minority charge carriers](../../Chemistry/Semiconductor%20Doping.md) into the [emitter](#Bipolar%20Junction%20Transistors), causing the [current](../Current.md) $I_{\text{BE}}$ ([electrons](TODO) for [PNP](#Bipolar%20Junction%20Transistors) and [holes](TODO) for [NPN](#Bipolar%20Junction%20Transistors)).

The [emitter](#Bipolar%20Junction%20Transistors) [current](../Current.md) $I_{\text{E}}$ is the sum of $I_{\text{EB}}$ and $I_{\text{BE}}$:

$$I_{\text{E}} = \begin{cases} + (|I_{\text{EB}}| + |I_{\text{BE}}|), & \text{PNP} \\ -(|I_{\text{EB}}| + |I_{\text{BE}}|), & \text{NPN}\end{cases}$$

Since the [dopant](../../Chemistry/Semiconductor%20Doping.md) concentration of the [emitter](#Bipolar%20Junction%20Transistors) is two or three orders of magnitude higher than that of the [base](#Bipolar%20Junction%20Transistors), $I_{\text{EB}}$ accounts for more than 99 % of $I_{\text{E}}$.  

The [collector](#Bipolar%20Junction%20Transistors)-[base](#Bipolar%20Junction%20Transistors) [voltage](../../Physics/Voltage.md) ($V_{\text{CB}} \lt 0 \,\mathrm{V}$ for [PNP](#Bipolar%20Junction%20Transistors) and $V_{\text{CB}} \gt 0 \,\mathrm{V}$ for [NPN](#Bipolar%20Junction%20Transistors)) is responsible for the [collector](#Bipolar%20Junction%20Transistors) [current](../Current.md) $I_{\text{C}}$:

- It sucks up the [minority charge carriers](../../Chemistry/Semiconductor%20Doping.md) injected into the [base](#Bipolar%20Junction%20Transistors) by the [emitter](#Bipolar%20Junction%20Transistors), which manifests as the [current](../Current.md) $I_{\text{BC}}$ ([holes](TODO) for [PNP](#Bipolar%20Junction%20Transistors) and [electrons](TODO) for [NPN](#Bipolar%20Junction%20Transistors)).
- It also sweeps thermally generated [minority charge carriers](../../Chemistry/Semiconductor%20Doping.md) across the [depletion region](../../Chemistry/P-N%20Junctions.md), which manifests as the [current](../Current.md) $I_{\text{CB}}$. Due to the lower [dopant](../../Chemistry/Semiconductor%20Doping.md) concentration, $I_{\text{CB}}$ is mainly comprised of the [minority charge carriers](../../Chemistry/Semiconductor%20Doping.md) of the [collector](#Bipolar%20Junction%20Transistors): [electrons](TODO) for [PNP](#Bipolar%20Junction%20Transistors) and [holes](TODO) for [NPN](#Bipolar%20Junction%20Transistors).

The [collector](#Bipolar%20Junction%20Transistors) [current](../Current.md) $I_{\text{C}}$ is the sum of $I_{\text{CB}}$ and $I_{\text{BC}}$:

$$I_{\text{C}} = \begin{cases} -(|I_{\text{BC}}| + |I_{\text{CB}}|), & \text{PNP} \\ +(|I_{\text{BC}}| + |I_{\text{CB}}|), & \text{NPN}\end{cases}$$

The [collector](#Bipolar%20Junction%20Transistors) [current](../Current.md) $I_{\text{C}}$ is dominated by $I_{\text{BC}}$, while $I_{\text{CB}}$ is extremely small, usually a few nanoamperes. The carriers of $I_{\text{BC}}$ are the  [minority charge carriers](../../Chemistry/Semiconductor%20Doping.md) injected into the [base](#Bipolar%20Junction%20Transistors) by the [emitter](#Bipolar%20Junction%20Transistors) and so $I_{\text{BC}} \approx I_{\text{EB}}$. However, a few of these [minority charge carriers](../../Chemistry/Semiconductor%20Doping.md) do manage to recombine in the [base](#Bipolar%20Junction%20Transistors) before they can be sucked up by the [collector](#Bipolar%20Junction%20Transistors). Therefore, $|I_{\text{BC}}|$ is always a bit smaller than $|I_{\text{EB}}|$ and so $|I_{\text{C}}| \approx |I_{\text{E}}|$ with $|I_{\text{C}}| \lt |I_{\text{E}}|$. 

The [base](#Bipolar%20Junction%20Transistors) [current](../Current.md) $I_{\text{B}}$ is what keeps the [base](#Bipolar%20Junction%20Transistors) electrically neutral by replacing the [majority charge carriers](../../Chemistry/Semiconductor%20Doping.md) which are lost due to $I_{\text{BE}}$ as well as the small number of recombinations which occur with the [minority charge carriers](../../Chemistry/Semiconductor%20Doping.md) injected from the [emitter](#Bipolar%20Junction%20Transistors), which manifests as $I_{\text{BB}}$:

$$I_{\text{B}} = \begin{cases} -(|I_{\text{BE}}| + |I_{\text{BB}}| - |I_{\text{CB}}|), & \text{PNP} \\ +(|I_{\text{BE}}| + |I_{\text{BB}}| - |I_{\text{CB}}|), & \text{NPN} \end{cases}$$

To derive formulas for the [currents](../Current.md) $I_{\text{E}}$, $I_{\text{B}}$ and $I_{\text{C}}$, we look at the [majority charge carrier](../../Chemistry/Semiconductor%20Doping.md) concentrations in the three regions. The [emitter](#Bipolar%20Junction%20Transistors) continuously [injects](../../Chemistry/Charge%20Carrier%20Injection.md) [minority charge carriers](../../Chemistry/Semiconductor%20Doping.md) which causes them to pile up at the boundary between the [base](#Bipolar%20Junction%20Transistors) and the [emitter](#Bipolar%20Junction%20Transistors). At the same time, the [collector](#Bipolar%20Junction%20Transistors) sucks up [minority charge carriers](../../Chemistry/Semiconductor%20Doping.md) away from the boundary between the [base](#Bipolar%20Junction%20Transistors) and the [collector](#Bipolar%20Junction%20Transistors). This yields the following profiles for the [minority charge carrier concentrations](../../Chemistry/Semiconductor%20Doping.md):

![BJT_minority_carrier_concentration](./res/BJT_minority_carrier_concentration.svg)

>[!THEOREM] Theorem: Collector Current
>
>The [collector](#Bipolar%20Junction%20Transistors) [current](../Current.md) of a [BJT](./Bipolar%20Junction%20Transistors.md) in [forward active operation](#Forward%20Active%20Operation) is the following:
>
>$$I_{\text{C}} = \begin{cases}-\frac{e \cdot A_{\text{BC}} \cdot D_{p \text{B}} \cdot p_{\text{B}0}}{W} \cdot \exp\left( \frac{-V_{\text{BE}}}{V_{\text{T}}} \right) & \text{(PNP)} \\ +\frac{e \cdot A_{\text{BC}} \cdot D_{n \text{B}} \cdot n_{\text{B}0}}{W} \cdot \exp\left( \frac{V_{\text{BE}}}{V_{\text{T}}} \right) & \text{(NPN)}\end{cases}$$
>
>- $e = 1.602\,176\,634\times 10^{-19}\,\mathrm{C}$ is the [elementary electric charge](../../Physics/Classical%20Electromagnetism/Elementary%20Electric%20Charge.md);
>- $A_{\text{BC}}, [\mathrm{m}^2]$ is the cross-sectional area of the [P-N junction](../../Chemistry/P-N%20Junctions.md) between the [base](#Bipolar%20Junction%20Transistors) and the [collector](#Bipolar%20Junction%20Transistors);
>- $D_{p\text{B}}$ and $D_{n\text{B}}$ are the [diffusion coefficients](../../Physics/Classical%20Electromagnetism/Diffusion%20Current.md) of the [minority charge carriers](../../Chemistry/Semiconductor%20Doping.md) in the [base](#Bipolar%20Junction%20Transistors);
>- $p_{\text{B}0}$ and $n_{\text{B}0}$ are the [equilibrium concentrations](TODO) of the [minority charge carriers](../../Chemistry/Semiconductor%20Doping.md) in the [base](#Bipolar%20Junction%20Transistors).
>- $W, [\mathrm{m}]$ is the width of the [base](#Bipolar%20Junction%20Transistors);
>- $V_{\text{T}}, [\mathrm{V}]$ is the [thermal voltage](../../Chemistry/Thermal%20Voltage.md).
>
>>[!PROOF]-
>>
>>Since the [base](#Bipolar%20Junction%20Transistors) is intentionally much shorter than the [diffusion length](../../Chemistry/Charge%20Carrier%20Injection.md) of the [minority charge carriers](../../Chemistry/Semiconductor%20Doping.md) ($W \ll L_{p/n}$), the gradient of the [minority charge carrier concentration](../../Chemistry/Semiconductor%20Doping.md) there can be approximated as a straight line. The [base](#Bipolar%20Junction%20Transistors) itself is electrically neutral and there is no [voltage](../../Physics/Voltage.md) across it (the [voltages](../../Physics/Voltage.md) are only at the boundaries with the [emitter](#Bipolar%20Junction%20Transistors) and the [collector](#Bipolar%20Junction%20Transistors)). Therefore, the flow of the [minority charge carriers](../../Chemistry/Semiconductor%20Doping.md) inside the [base](#Bipolar%20Junction%20Transistors) (and thus $I_{\text{EB}}$ and $I_{\text{BC}}$) is driven solely by [diffusion](../../Physics/Classical%20Electromagnetism/Diffusion%20Current.md). Since $|I_{\text{C}}| \approx |I_{\text{BC}}|$, we know that $I_{\text{C}}$ is primarily a [diffusion current](../../Physics/Classical%20Electromagnetism/Diffusion%20Current.md):
>>
>>$$\begin{aligned} I_{\text{C}} \approx -I_{\text{BC}} & = -\begin{cases}-e \cdot A_{\text{BC}} \cdot D_{p \text{B}} \cdot \left.\frac{\mathrm{d}p_{\text{B}}}{\mathrm{d}x}\right\vert_{x = W} & \text{(PNP)} \\ +e \cdot A_{\text{BC}} \cdot D_{n \text{B}} \cdot \left.\frac{\mathrm{d}n_{\text{B}}}{\mathrm{d}x}\right\vert_{x = W} & \text{(NPN)}\end{cases} \\ & = \begin{cases}+e \cdot A_{\text{BC}} \cdot D_{p \text{B}} \cdot \frac{p_{\text{B}}(W) - p_{\text{B}}(0)}{W - 0} & \text{(PNP)} \\ -e \cdot A_{\text{BC}} \cdot D_{n \text{B}} \cdot \frac{n_{\text{B}}(W) - n_{\text{B}}(0)}{W - 0} & \text{(NPN)}\end{cases} \\ & = \begin{cases}+e \cdot A_{\text{BC}} \cdot D_{p \text{B}} \cdot \frac{0 - p_{\text{B}}(0)}{W} & \text{(PNP)} \\ -e \cdot A_{\text{BC}} \cdot D_{n \text{B}} \cdot \frac{0 - n_{\text{B}}(0)}{W} & \text{(NPN)}\end{cases} \\ & = \begin{cases}-\frac{e \cdot A_{\text{BC}} \cdot D_{p \text{B}} \cdot p_{\text{B}0}}{W} \cdot \exp\left( \frac{-V_{\text{BE}}}{V_{\text{T}}} \right) & \text{(PNP)} \\ +\frac{e \cdot A_{\text{BC}} \cdot D_{n \text{B}} \cdot n_{\text{B}0}}{W} \cdot \exp\left( \frac{V_{\text{BE}}}{V_{\text{T}}} \right) & \text{(NPN)}\end{cases}\end{aligned}$$
>>
>

By defining the **transfer saturation current**

$$I_{\text{S}} \overset{\text{def}}{=} \begin{cases} \frac{e \cdot A_{\text{BC}} \cdot D_{p \text{B}} \cdot p_{\text{B}0}}{W} & \text{(PNP)} \\ \frac{e \cdot A_{\text{BC}} \cdot D_{n \text{B}} \cdot n_{\text{B}0}}{W} & \text{(NPN)} \end{cases}$$

we can express the [collector](#Bipolar%20Junction%20Transistors) [current](../Current.md) $I_{\text{C}}$ as follows:

$$I_{\text{C}} = \begin{cases}- I_{\text{S}} \cdot \mathrm{e}^{\frac{-V_{\text{BE}}}{V_{\text{T}}}} & \text{(PNP)} \\ + I_{\text{S}} \cdot \mathrm{e}^{\frac{V_{\text{BE}}}{V_{\text{T}}}} & \text{(NPN)} \end{cases}$$

>[!THEOREM] Theorem: Base Recombination Current
>
>The [base recombination current](#Forward%20Active%20Operation) of a [BJT](./Bipolar%20Junction%20Transistors.md) in [forward active operation](#Forward%20Active%20Operation) is the following:
>
>$$I_{\text{BB}} = \begin{cases} - \frac{e \cdot A_{\text{EB}} \cdot W \cdot p_{\text{B}0}}{2 \tau_{p\text{B}}} \left( \mathrm{e}^{\frac{-V_{\text{BE}}}{V_{\text{T}}}} - 2\right) & \text{(PNP)} \\ + \frac{e \cdot A_{\text{EB}} \cdot W \cdot n_{\text{B}0}}{2 \tau_{n\text{B}}} \left( \mathrm{e}^{\frac{V_{\text{BE}}}{V_{\text{T}}}} - 2\right) & \text{(NPN)}\end{cases}$$
>
>$$I_{\text{BB}} = \begin{cases} - \frac{e \cdot A_{\text{EB}} \cdot W \cdot D_{p\text{B}} \cdot p_{\text{B}0}}{2 L_{p\text{B}}^2} \left( \mathrm{e}^{\frac{-V_{\text{BE}}}{V_{\text{T}}}} - 2\right) & \text{(PNP)} \\ + \frac{e \cdot A_{\text{EB}} \cdot W \cdot D_{n\text{B}} \cdot n_{\text{B}0}}{2 L_{n\text{B}}^2} \left( \mathrm{e}^{\frac{V_{\text{BE}}}{V_{\text{T}}}} - 2\right) & \text{(NPN)}\end{cases}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

### Early Effect

## Forward-Saturation Operation

A [BJT](#Bipolar%20Junction%20Transistors) is in **forward-saturation operation** when its [base](#Bipolar%20Junction%20Transistors)-[emitter](#Bipolar%20Junction%20Transistors) [junction](../../Chemistry/P-N%20Junctions.md) and its [base](#Bipolar%20Junction%20Transistors)-[collector](#Bipolar%20Junction%20Transistors) [junction](../../Chemistry/P-N%20Junctions.md) are both in [forward bias](../../Chemistry/P-N%20Junctions.md#Forward%20Bias).

## Reverse-Active Operation

## Modeling

### Input Characteristic

The **input characteristic** of a [BJT](./Bipolar%20Junction%20Transistors.md) describes the relationship between the [base current](#Bipolar%20Junction%20Transistor) $I_{\text{B}}$ and the [base-emitter voltage](#Bipolar%20Junction%20Transistor) $V_{\text{BE}}$:

$$I_{\text{B}} = \begin{cases}+ \frac{I_{\text{S}}}{B} \exp\left( \frac{V_{\text{BE}}}{V_{\text{T}}} \right), & \text{NPN} \\ - \frac{I_{\text{S}}}{B} \exp\left( \frac{V_{\text{BE}}}{V_{\text{T}}} \right), & \text{PNP}\end{cases}$$

-  The **transfer saturation current** $I_{\text{S}}$ is strongly dependent on the [temperature](TODO). It increases roughly 8 % to 10 % per °C (doubling approximately every 8°C to 10°C). 

### Output Characteristic

The **output characteristic** describes the relationship between the [collector current](#Bipolar%20Junction%20Transistor) $I_{\text{C}}$ and the [collector-emitter voltage](#Bipolar%20Junction%20Transistor) $V_{\text{CE}}$.

### Current Transfer Characteristic

The **current transfer characteristic** describes the relationship between the [collector current](#Bipolar%20Junction%20Transistor) $I_{\text{C}}$ and the [base current](#Bipolar%20Junction%20Transistor) $I_{\text{B}}$.

$$I_{\text{C}} = B \cdot I_{\text{B}}$$

### Small-Signal Models

#### Hybrid-Pi Model

In the active region:

$$I_{\text{C}} = I_{\text{S}} \exp\left(\frac{V_{\text{BE}}}{V_{\text{T}}}\right)\left(1 + \frac{V_{\text{CE}}}{V_{\text{A}}}\right)$$

**Transconductance** $g_{\text{m}}$ and **transfer resistance**:

$$g_{\text{m}} = \left.\frac{\partial I_{\text{C}}}{\partial V_{\text{BE}}}\right\vert_{\text{OP}} = \frac{I_{\text{C}}^0}{V_{\text{T}}} \qquad r_{\text{m}} = \frac{1}{g_{\text{m}}} = \frac{V_{\text{T}}}{I_{\text{C}}^0}$$

**Differential input conductance** and **differential input resistance**:

$$g_{\text{BE}} = \left.\frac{\partial I_{\text{B}}}{\partial V_{\text{BE}}}\right\vert_{\text{OP}} = \frac{g_{\text{m}}}{\beta} = \frac{I_{\text{C}}^0}{\beta \cdot V_{\text{T}}} \qquad r_{\text{BE}} = \frac{1}{g_{\text{BE}}} = \frac{\beta \cdot V_{\text{T}}}{I_{\text{C}}^0} = \beta r_{\text{m}}$$

**Differential output conductance** and **differential output resistance**:

$$g_{\text{CE}} = \left.\frac{I_{\text{C}}}{V_{\text{CE}}}\right\vert_{\text{OP}} = \frac{I_{\text{C}}^0}{V_{\text{A}} + V_{\text{CE}}^0} \approx \frac{I_{\text{C}}^0}{V_{\text{A}}} \qquad r_{\text{CE}} = \frac{1}{g_{\text{CE}}} = \frac{V_{\text{CE}}^0 + V_{\text{A}}}{I_{\text{C}}^0} \approx \frac{V_{\text{A}}}{I_{\text{C}}^0}$$

![BJT_AR_SSM](./res/BJT_AR_SSM.svg)