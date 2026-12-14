---
tags:
    - analog-circuits
    - electrical-engineering
---

# Rectifiers

**Rectifiers** are [analog circuits](./Analog%20Circuits.md) which prevent [signals](../../Systems%20Theory/Signals/Continuous-Time%20Signals.md) from reversing polarity.

## Non-Inverting Half-Wave Op-Amp Rectifier

One way to implement a half-wave [rectifier](#Rectifiers) is using an [operational amplifier](./Operational%20Amplifiers.md) and a [diode](../Diodes/Diodes.md).

![Non_Inverting_Half_Wave_Op_Amp_Rectifier](./res/Non_Inverting_Half_Wave_Op_Amp_Rectifier.svg)

>[!TIP] Tip: Loading
>
>Typically, $R$ is the load itself. However, if the load is not [resistive](../Network%20Analysis/One-Ports/Resistive%20One-Ports.md), then it must be separately connected in parallel to a [resistor](../Resistors.md) $R$, since this type of [rectifier](#Non-Inverting%20Half-Wave%20Op-Amp%20Rectifier) requires a [resistive](../Network%20Analysis/One-Ports/Resistive%20One-Ports.md) path between the output and [ground](../Ground.md) to function properly:
>
>![Non_Inverting_Half_Wave_Op_Amp_Rectifier_Loaded](./res/Non_Inverting_Half_Wave_Op_Amp_Rectifier_Loaded.svg)
>

The function of the two [rectifiers](#Rectifiers) can be explained as follows:

- For the [positive half-wave rectifier](#Non-Inverting%20Half-Wave%20Op-Amp%20Rectifier): When the input $v_{\text{in}}$ is greater than $\phi_{-}$, the [differential input](./Operational%20Amplifiers.md) $v_{\text{d}} = \phi_{+} - \phi_{-} = v_{\text{in}} - \phi_{-}$ is positive and gets massively amplified by the [op-amp](./Operational%20Amplifiers.md) at its output. The [potential](../../Physics/Classical%20Electromagnetism/Electric%20Potential.md) at the [anode](../Diodes/Diodes.md) quickly rises above that of the [cathode](../Diodes/Diodes.md) which forces the [diode](../Diodes/Diodes.md) in [forward bias](../Diodes/Diodes.md). As long as $v_{\text{in}}$ is not high enough to bring the [op-amp](./Operational%20Amplifiers.md) into [positive saturation](./Operational%20Amplifiers.md), the [op-amp](./Operational%20Amplifiers.md) maintains $\phi_{-} \approx \phi_{+}$ and so $v_{\text{out}} \approx v_{\text{in}}$. When the input $v_{\text{in}}$ is lower than $\phi_{-}$, the [differential input](./Operational%20Amplifiers.md) $v_{\text{d}} = \phi_{+} - \phi_{-} = v_{\text{in}} - \phi_{-}$ is negative and gets massively amplified by the [op-amp](./Operational%20Amplifiers.md) at its output. The [diode](../Diodes/Diodes.md) becomes [reverse biased](../Diodes/Diodes.md) and no [current](../Current.md) can flow. Since there is no [current](../Current.md), the [voltage](../../Physics/Voltage.md) across $R$ must be zero: $v_{\text{out}} = 0$.
- For the [negative half-wave rectifier](#Non-Inverting%20Half-Wave%20Op-Amp%20Rectifier): When the input $v_{\text{in}}$ is lower than $\phi_{-}$, the [differential input](./Operational%20Amplifiers.md) $v_{\text{d}} = \phi_{+} - \phi_{-} = v_{\text{in}} - \phi_{-}$ is negative and gets massively amplified by the [op-amp](./Operational%20Amplifiers.md) at its output. The [potential](../../Physics/Classical%20Electromagnetism/Electric%20Potential.md) at the [cathode](../Diodes/Diodes.md) quickly drops below that of the [anode](../Diodes/Diodes.md) which forces the [diode](../Diodes/Diodes.md) in [forward bias](../Diodes/Diodes.md). As long as $v_{\text{in}}$ is not low enough to bring the [op-amp](./Operational%20Amplifiers.md) into [negative saturation](./Operational%20Amplifiers.md), the [op-amp](./Operational%20Amplifiers.md) maintains $\phi_{-} \approx \phi_{+}$ and so $v_{\text{out}} \approx v_{\text{in}}$. When the input $v_{\text{in}}$ is greater than $\phi_{-}$, the [differential input](./Operational%20Amplifiers.md) $v_{\text{d}} = \phi_{+} - \phi_{-} = v_{\text{in}} - \phi_{-}$ is positive and gets massively amplified by the [op-amp](./Operational%20Amplifiers.md) at its output. The [diode](../Diodes/Diodes.md) becomes [reverse biased](../Diodes/Diodes.md) and no [current](../Current.md) can flow. Since there is no [current](../Current.md), the [voltage](../../Physics/Voltage.md) across $R$ must be zero: $v_{\text{out}} = 0$.

>[!THEOREM] Theorem: Non-Inverting Half-Wave Op-Amp Rectifier with Resistive Load
>
>$$v_{\text{out}}(t) = \begin{cases} v_{\text{in}}(t), & v_{\text{in}}(t) \ge 0 \\ 0, & v_{\text{in}}(t) \lt 0 \end{cases} \qquad (\text{Positive Half-Wave Rectifier})$$
>
>$$v_{\text{out}}(t) = \begin{cases} v_{\text{in}}(t), & v_{\text{in}}(t) \le 0 \\ 0, & v_{\text{in}}(t) \gt 0 \end{cases} \qquad (\text{Negative Half-Wave Rectifier})$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

## Inverting Half-Wave Op-Amp Rectifier

![Inverting_Op_Amp_Half_Wave_Rectifier](./res/Inverting_Op_Amp_Half_Wave_Rectifier.svg)

## Non-Inverting Full-Wave Op-Amp Rectifier

