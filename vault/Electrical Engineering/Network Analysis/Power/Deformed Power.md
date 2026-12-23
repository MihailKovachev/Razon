---
tags:
    - network-analysis
    - electrical-engineering
---

# Deformed Power

>[!THEOREM] Theorem: Deformed Power with Periodic Signals
>
>Let $v(t)$ and $i(t)$ be the [voltage](../../../Physics/Voltage.md) and [current](../../Current.md) [signals](../../../Systems%20Theory/Signals/Continuous-Time%20Signals.md) across a [one-port](../One-Ports/One-Ports.md).
>
>If $v(t)$ and $i(t)$ are [periodic](../../../Systems%20Theory/Signals/Periodicity%20(Signal%20Theory).md) and $T$ is the [least common multiple](TODO) of their [fundamental periods](../../../Systems%20Theory/Signals/Periodicity%20(Signal%20Theory).md), then the [deformed power](./Deformed%20Power.md) $D$ over $T$ is given using the [RMS values](../../../Systems%20Theory/Signals/Root-Mean-Square%20Value.md) of their [amplitude-phase harmonics](../../../Systems%20Theory/Signals/Fourier%20Series%20(Signal%20Theory).md) as follows:
>
>$$D = \sqrt{\sum_{n = 1}^{\infty} \sum_{m = 0}^{n - 1} \left(V_{n, \text{RMS}}^2 \cdot I_{m, \text{RMS}}^2 + V_{m, \text{RMS}}^2 \cdot I_{n, \text{RMS}}^2 - 2 V_{n,\text{RMS}} V_{m, \text{RMS}} I_{n, \text{RMS}} I_{m, \text{RMS}} \cos \big((\varphi_{V, n} - \varphi_{I, n}) - (\varphi_{V, m} - \varphi_{I, m})\big)\right)}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>