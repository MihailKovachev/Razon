---
tags:
    - analog-circuits
    - electrical-engineering
---

# Operational Amplifiers

## Ideal Op-Amp Model

The **ideal op-amp model** treats an [operational amplifier](./Operational%20Amplifiers.md) as a [two-port](../../Network%20Analysis/Two-Ports/Two-Ports.md) consisting of a [nullator](../Nullators.md) and a [norator](../Norators.md).

The [nullator](../Nullators.md) forces 

>[!ALGORITHM] Algorithm: Golden Rules of the Ideal Op-Amp Model
>
>The following algorithm is very useful when analysing a [circuits](../../Electronic%20Circuits.md) using the [ideal op-amp model](#Ideal%20Op-Amp%20Model):
>
>1. Set $i_{+} = 0$ and and $i_{-} = 0$. Determine the consequences.
>2. Find an expression for the [potential](../../../Physics/Classical%20Electromagnetism/Electric%20Potential.md) $\varphi_{+}$ at the non-inverting input.
>3. The output $V_{\text{out}}$ is always such that the differential input $V_{\text{d}}$ is zero.
>

## Linear Model

