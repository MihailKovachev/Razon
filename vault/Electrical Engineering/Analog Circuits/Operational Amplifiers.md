---
tags:
    - electrical-engineering
---

# Operational Amplifiers

An **operational amplifier** (**op-amp**) is a specific type of [differential amplifier](./Differential%20Amplifiers.md) which is characterized by very high [input impedances](../Input%20Impedance.md) (megaohms to petaohms) and a very high [gain](./Amplifiers/Amplifiers.md) (on the order of $10^5$ to $10^7$). They can be packaged into discrete [electronic components](../Electronic%20Components.md) as [integrated circuits](../Integrated%20Circuits.md) or be directly embedded into larger [integrated circuits](../Integrated%20Circuits.md).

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

![Ideal_Op_Amp_Model](./res/Ideal_Op_Amp_Model.svg)

The first "golden rule" models the extremely high [input impedance](../Input%20Impedance.md) of the [operational amplifier](./Operational%20Amplifiers.md). The second rule is a bit more subtle and stems from the fact that the [ideal op-amp model](#Ideal%20Op-Amp%20Model) assumes that the amplification of the [op amp](./Operational%20Amplifiers.md) is infinite. 

>[!NOTATION]
>
>The following symbol is often used to indicate the usage of the [ideal op-amp model](#Ideal%20Op-Amp%20Model):
>
>![Ideal_Op_Amp_Symbol](./res/Ideal_Op_Amp_Symbol.svg)
>

In [network analysis](../Network%20Analysis/Network%20Analysis.md), the [ideal op-amp model](#Ideal%20Op-Amp%20Model) is represented by a [nullor](../Network%20Analysis/Two-Ports/Nullors.md):

![Ideal_Op_Amp_Nullor](./res/Ideal_Op_Amp_Nullor.svg)

### Finite Gain Ideal Op-Amp Model

