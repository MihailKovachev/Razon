---
tags:
    - electrical-engineering
---

# Operational Amplifiers

An **operational amplifier** (**op-amp**) is a specific type of [differential amplifier](./Differential%20Amplifiers/Differential%20Amplifiers.md) which is characterized by very high [input impedances](../Input%20Impedance.md) (megaohms to petaohms) and a very high [gain](./Amplifiers/Amplifiers.md) (on the order of $10^5$ to $10^7$). They can be packaged into discrete [electronic components](../Electronic%20Components.md) as [integrated circuits](../Integrated%20Circuits.md) or be directly embedded into larger [integrated circuits](../Integrated%20Circuits.md).

>[!NOTATION]
>
>![Op_Amp_Symbol](./res/Op_Amp_Symbol.svg)
>

Even though [op-amps](./Operational%20Amplifiers.md) amplify a [differential-mode signal](../../Systems%20Theory/Signals/Differential-Mode%20Signal.md), each individual input must still remain within a particular range, lest the [op-amp](#Operational%20Amplifiers) is driven into [saturation](./Operational%20Amplifiers.md).

## Power Supply

[Operational amplifiers](./Operational%20Amplifiers.md) typically have two supply rails: a **positive supply rail** and a **negative supply rail**:

>[!NOTATION]
>
>![Op_Amp_Symbol_with_Supply](./res/Op_Amp_Symbol_with_Supply.svg)
>

In a **unipolar supply configuration**, one supply rail of the [operational amplifier](./Operational%20Amplifiers.md) is connected to a [voltage source](../Voltage%20Source.md), while the other is connected to [ground](../Ground.md):

![Op_Amp_Unipolar_Supply_Configuration](./res/Op_Amp_Unipolar_Supply_Configuration.svg)

In a **bipolar supply configuration** (**rail-to-rail I/O** (**RRIO**)), the two supply rails of the [operational amplifier](./Operational%20Amplifiers.md) are tied to two [voltage sources](../Voltage%20Source.md) with 

## Input Offset Voltage

Asymmetries in the internal structure of a real [operational amplifier](./Operational%20Amplifiers.md) cause a tiny offset [voltage](../../Physics/Voltage.md) to be applied to the [differential input voltage](./Operational%20Amplifiers.md). This means that setting both the [non-inverting input](./Operational%20Amplifiers.md) and the [inverting input](./Operational%20Amplifiers.md) to the same [potential](../../Physics/Classical%20Electromagnetism/Electric%20Potential.md) results in a non-zero output despite $V_{\text{d}} = 0$.

>[!DEFINITION] Definition: Input Offset Voltage
>
>The **input offset voltage** of an [operational amplifier](./Operational%20Amplifiers.md) is the negative of the [differential input voltage](./Operational%20Amplifiers.md) $V_{\text{d}}$ which causes the [output voltage](./Operational%20Amplifiers.md) $V_{\text{out}}$ to be zero:
>
>$$-V_{\text{d}} \qquad \text{such that} \qquad V_{\text{out}} = 0$$
>
>>[!NOTATION]
>>
>>The [input offset voltage](#Input%20Offset%20Voltage) is typically denoted as $V_{\text{OS}}$.
>>
>

Every manufacturer specifies the [input offset voltage](#Input%20Offset%20Voltage) $V_{\text{OS}}$ in the datasheet. Its algebraic sign varies from part to part, so the above definition with a minus sign is just a convention. Some people use the opposite sign convention. For general-purpose parts, $V_{\text{OS}}$ is typically a few mV but can drop to a few tens of µV or even just a few µV in precision parts. 

Furthermore, $V_{\text{OS}}$ exhibits a dependence on temperature, typically ranging from a few µV/℃ in general-purpose parts down to a few nV/℃ in precision parts. This is again specified in the datasheet, usually as an **input offset voltage drift** $\frac{\mathrm{d} V_{\text{OS}}}{\mathrm{d}T}$ or a $V_{\text{OS}}(T)$ graph.

Modelling the [input offset voltage](#Input%20Offset%20Voltage) is usually done by connecting an [ideal voltage source](../Network%20Analysis/Ideal%20Voltage%20Source.md) in series with the [non-inverting input](./Operational%20Amplifiers.md) of an [ideal op-amp](#Ideal%20Op-Amp%20Model):

![Input_Offset_Voltage_Model](./res/Input_Offset_Voltage_Model.svg)

## Input Bias Currents

Through each of the two input terminals of a real [operational amplifier](./Operational%20Amplifiers.md) flows a small [DC](../../Systems%20Theory/Signals/DC%20Signal.md) [current](../Current.md). These are known as **input bias currents**:

- The **non-inverting input bias current** $I_{\text{B}+}$ flows through the [non-inverting input](./Operational%20Amplifiers.md).
- The **inverting input bias current** $I_{\text{B}-}$ flows through the [inverting input](./Operational%20Amplifiers.md).

The directions and the magnitudes of $I_{\text{B}+}$ and $I_{\text{B}-}$ depend on the internal structure of the [operational amplifier](./Operational%20Amplifiers.md) and are not necessarily the same.

In practice, the two [input bias currents](#Input%20Bias%20Currents) are quantified in datasheets by their average and their difference:

>[!DEFINITION] Definition: Input Bias Current
>
>The **input bias current** is the average of the [non-inverting input bias current](#Input%20Bias%20Currents) $I_{\text{B}+}$ and the [inverting input bias current](#Input%20Bias%20Currents) $I_{\text{B}-}$:
>
>$$\frac{I_{\text{B}+} + I_{\text{B}-}}{2}$$
>
>>[!NOTATION]
>>
>>$$I_{\text{B}}$$
>>
>

>[!DEFINITION] Definition: Input Offset Current
>
>The **input offset current** is the magnitude of the difference the [non-inverting input bias current](#Input%20Bias%20Currents) $I_{\text{B}+}$ and the [inverting input bias current](#Input%20Bias%20Currents) $I_{\text{B}-}$:
>
>$$|I_{\text{B}+} - I_{\text{B}-}|$$
>
>>[!NOTATION]
>>
>>$$I_{\text{OS}}$$
>>
>

The [input bias current](#Input%20Bias%20Currents) $I_{\text{B}}$ can range from a few µA down to less than 1 fA depending on the technology used.

The [input bias currents](#Input%20Bias%20Currents) are typically modeled by connecting [ideal current sources](../Network%20Analysis/Ideal%20Current%20Source.md) between each input and [ground](../Ground.md):

![Input_Bias_Currents_Modeling](./res/Input_Bias_Currents_Modeling.svg)

## Slew Rate

The output of a real [operational amplifier](./Operational%20Amplifiers.md) cannot change infinitely fast.

>[!DEFINITION] Definition: Slew Rate
>
>The **slew rate** of an [operational amplifier](./Operational%20Amplifiers.md) is the maximum of the magnitude of the rate of change of its output:
>
>$$\max \left\vert \frac{\mathrm{d}V_{\text{out}}}{\mathrm{d}t}\right\vert$$
>

Datasheets typically specify the [slew rate](#Slew%20Rate) in volts per microsecond (V/µs). It is a limiting factor for fast changing [signals](../../Systems%20Theory/Signals/Signals.md) because it distorts steeply rising and steeply falling curves into slanted straight lines. This is especially undesired in [comparators](../Digital%20Circuits/Comparators.md) such as the [Schmitt trigger](./Schmitt%20Triggers.md).

## Feedback

There are two key steps when analyzing [feedback configurations](#Feedback) with an [operational amplifier](./Operational%20Amplifiers.md):

1. Determine the [potential](../../Physics/Classical%20Electromagnetism/Electric%20Potential.md) at the [op-amp](./Operational%20Amplifiers.md)'s input which participates in the [feedback loop](#Feedback) ($\varphi_{\text{+}}$ or $\varphi_{\text{-}}$).
2. Determine the [current](../Current.md) $i$ flowing into the terminal which participates in the [feedback loop](#Feedback). The high input impedance forces $i$ to flow almost entirely through the [one-port](../Network%20Analysis/One-Ports/One-Ports.md) establishing the [feedback](#Feedback).
3. Use the characteristics of the [one-port](../Network%20Analysis/One-Ports/One-Ports.md) to establish a between $i$ and the [voltage](../../Physics/Voltage.md) across it and then use this [voltage](../../Physics/Voltage.md) and the [potential](../../Physics/Classical%20Electromagnetism/Electric%20Potential.md) of the input to find the output [potential](../../Physics/Classical%20Electromagnetism/Electric%20Potential.md) $\varphi_{\text{out}}$.

![Op_Amp_Feedback_Analysis](./Amplifiers/res/Op_Amp_Feedback_Analysis.svg)

### Negative Feedback

In a **negative feedback** configuration, the output of an [operational amplifier](./Operational%20Amplifiers.md) is somehow connected to its [inverting input](./Operational%20Amplifiers.md).

![Op_Amp_Negative_Feedback](./Amplifiers/res/Op_Amp_Negative_Feedback.svg)

### Positive Feedback

In a **positive feedback** configuration, the output of an [operational amplifier](./Operational%20Amplifiers.md) is somehow connected to its [non-inverting input](./Operational%20Amplifiers.md).

![Op_Amp_Positive_Feedback](./Amplifiers/res/Op_Amp_Positive_Feedback.svg)

## Modelling

### Ideal Op-Amp Model

The **ideal op-amp model** is a very simple but powerful model for analyzing [electronic circuits](../Electronic%20Circuits.md) with [operational amplifiers](./Operational%20Amplifiers.md) in [negative feedback](#Negative%20Feedback). It is characterized by the following set of "golden rules":

- There is zero [current](../Current.md) entering both the [non-inverting terminal](./Operational%20Amplifiers.md) and the [inverting terminal](./Operational%20Amplifiers.md).
- The [potential](../../Physics/Classical%20Electromagnetism/Electric%20Potential.md) at the [non-inverting terminal](./Operational%20Amplifiers.md) and the [inverting terminal](./Operational%20Amplifiers.md) are equal (known as a **virtual short**).

The first "golden rule" models the extremely high [input impedance](../Input%20Impedance.md) of the [operational amplifier](./Operational%20Amplifiers.md). The second rule is a bit more subtle and stems from the fact that the [ideal op-amp model](#Ideal%20Op-Amp%20Model) assumes that the amplification of the [op amp](./Operational%20Amplifiers.md) is infinite. 

>[!NOTATION]
>
>The following symbol is often used to indicate the usage of the [ideal op-amp model](#Ideal%20Op-Amp%20Model):
>
>![Ideal_Op_Amp_Symbol](./res/Ideal_Op_Amp_Symbol.svg)
>

### Nullor Model

![Ideal_Op_Amp_Model](./res/Ideal_Op_Amp_Model.svg)

In [network analysis](../Network%20Analysis/Network%20Analysis.md), it is represented by a [nullor](../Network%20Analysis/Two-Ports/Nullors.md):

![Ideal_Op_Amp_Nullor](./res/Ideal_Op_Amp_Nullor.svg)

### Finite Gain Ideal Op-Amp Model

