---
tags:
    - electrical-engineering
---

# Active Power

>[!DEFINITION] Definition: Active Power
>
>The **active power** of a [port](../Ports.md) within a time interval $[t_1, t_2]$ is the [mean](TODO) of its [instantaneous power](./Instantaneous%20Power.md) $p(t)$:
>
>$$\frac{1}{t_2 - t_1} \int_{t_1}^{t_2} p(t) \,\mathrm{d}t$$
>
>>[!NOTATION]
>>
>>$$P$$
>>
>

>[!THEOREM] Theorem: Active Power of Periodic Signals
>
>If the [current](../../Current.md) $i(t)$ and the [voltage](../../../Physics/Voltage.md) $v(t)$ are [periodic signals](../../../Systems%20Theory/Signals/Periodicity%20(Signal%20Theory).md) with the same [fundamental period](../../../Systems%20Theory/Signals/Periodicity%20(Signal%20Theory).md) $T$, then the [active power](./Active%20Power.md) within $T$ is given using the [RMS values](../../../Systems%20Theory/Signals/Root-Mean-Square%20Value.md) of their [amplitude-phase Fourier series](../../../Systems%20Theory/Signals/Fourier%20Series%20(Signal%20Theory).md) and their [DC components](../../../Systems%20Theory/Signals/DC-AC%20Decomposition.md) as follows:
>
>$$P = V_{\text{DC}} \cdot I_{\text{DC}} + \sum_{n = 1}^{\infty} V_{n, \text{RMS}} \cdot I_{n, \text{RMS}} \cdot \cos (\varphi_{V, n} - \varphi_{I, n})$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM] Theorem: Active Power of Strictly Linear Time-Invariant Resistive One-Ports
>
>The [active power](#Active%20Power) through of a [strictly linear time-invariant resistive one-port](../One-Ports/Strictly%20Linear%20Resistive%20One-Ports.md) with [resistance](../One-Ports/Strictly%20Linear%20Resistive%20One-Ports.md) $R$ or [conductance](../One-Ports/Strictly%20Linear%20Resistive%20One-Ports.md) $G$ can be expressed using the [RMS values](../../../Systems%20Theory/Signals/Root-Mean-Square%20Value.md) of its [current](../../Current.md) and [voltage](../../../Physics/Voltage.md) as follows:
>
>$$P = \frac{V_{\text{RMS}}^2}{R} = GV_{\text{RMS}}^2$$
>
>$$P = I_{\text{RMS}}^2 R = \frac{I_{\text{RMS}}^2}{G}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM] Theorem: Active Power of Strictly Linear Time-Invariant Capacitive One-Ports
>
>If the [current](../../Current.md) / [voltage](../../../Physics/Voltage.md) across a [strictly linear time-invariant capacitive one-port](../One-Ports/Strictly%20Linear%20Capacitive%20One-Ports.md) is [periodic](../../../Systems%20Theory/Signals/Periodicity%20(Signal%20Theory).md), then the [active power](#Active%20Power) over one [period](../../../Systems%20Theory/Signals/Periodicity%20(Signal%20Theory).md) is zero:
>
>$$P = 0$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM] Theorem: Active Power of Strictly Linear Time-Invariant Inductive One-Ports
>
>If the [current](../../Current.md) / [voltage](../../../Physics/Voltage.md) across a [strictly linear time-invariant inductive one-port](../One-Ports/Strictly%20Linear%20Inductive%20One-Ports.md) is [periodic](../../../Systems%20Theory/Signals/Periodicity%20(Signal%20Theory).md), then the [active power](#Active%20Power) over one [period](../../../Systems%20Theory/Signals/Periodicity%20(Signal%20Theory).md) is zero:
>
>$$P = 0$$
>
>>[!PROOF]-
>>
>>TODO
>>
>