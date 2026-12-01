---
tags:
    - analog-circuits
    - electrical-engineering
---

# Operational Amplifiers

## Ideal Op-Amp Model

The **ideal op-amp model** treats an [operational amplifier](./Operational%20Amplifiers.md) as a [two-port](../../Network%20Analysis/Two-Ports/Two-Ports.md) consisting of a [nullator](../../Network%20Analysis/Nullators.md) and a [norator](../../Network%20Analysis/Norators.md).

The [nullator](../../Network%20Analysis/Nullators.md) forces 

>[!ALGORITHM] Algorithm: Golden Rules of the Ideal Op-Amp Model
>
>The following algorithm is very useful when analysing a [circuits](../../Electronic%20Circuits.md) using the [ideal op-amp model](#Ideal%20Op-Amp%20Model):
>
>1. Set $i_{+} = 0$ and and $i_{-} = 0$. Determine the consequences.
>2. Find an expression for the [potential](../../../Physics/Classical%20Electromagnetism/Electric%20Potential.md) $\varphi_{+}$ at the non-inverting input.
>3. The output $V_{\text{out}}$ is always such that the differential input $V_{\text{d}}$ is zero.
>

## Linear Model

## Feedback

There are two key steps when analyzing [feedback configurations](#Feedback) with an [operational amplifier](./Operational%20Amplifiers.md):

1. Determine the [potential](../../../Physics/Classical%20Electromagnetism/Electric%20Potential.md) at the [op-amp](./Operational%20Amplifiers.md)'s input which participates in the [feedback loop](#Feedback) ($\varphi_{\text{+}}$ or $\varphi_{\text{-}}$).
2. Determine the [current](../../Current.md) $i$ flowing into the terminal which participates in the [feedback loop](#Feedback). The high input impedance forces $i$ to flow almost entirely through the [one-port](../../Network%20Analysis/One-Ports/One-Ports.md) establishing the [feedback](#Feedback).
3. Use the characteristics of the [one-port](../../Network%20Analysis/One-Ports/One-Ports.md) to establish a between $i$ and the [voltage](../../../Physics/Voltage.md) across it and then use this [voltage](../../../Physics/Voltage.md) and the [potential](../../../Physics/Classical%20Electromagnetism/Electric%20Potential.md) of the input to find the output [potential](../../../Physics/Classical%20Electromagnetism/Electric%20Potential.md) $\varphi_{\text{out}}$.

![Op_Amp_Feedback_Analysis](./res/Op_Amp_Feedback_Analysis.svg)

### Negative Feedback

In a **negative feedback** configuration, the output of an [operational amplifier](./Operational%20Amplifiers.md) is somehow connected to its [inverting input](./Operational%20Amplifiers.md).

![Op_Amp_Negative_Feedback](./res/Op_Amp_Negative_Feedback.svg)

### Positive Feedback

In a **positive feedback** configuration, the output of an [operational amplifier](./Operational%20Amplifiers.md) is somehow connected to its [non-inverting input](./Operational%20Amplifiers.md).

![Op_Amp_Positive_Feedback](./res/Op_Amp_Positive_Feedback.svg)