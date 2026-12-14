---
tags:
    - signal-theory
---

# Sinusoidal Signals

>[!DEFINITION] Definition: Sinusoidal Signal
>
>A **sinusoidal signal** is a [signal](./Continuous-Time%20Signals.md) $S(t)$ which can be expressed as
>
>$$S(t) = A \sin (2\uppi f t + \varphi)$$
>
>for some **amplitude** $A \gt 0$, **frequency** $f \gt 0$ and **phase** $\varphi \in (-\uppi, \uppi]$.
>
>>[!DEFINITION] Definition: Angular Frequency
>>
>>The **angular frequency** is $2\uppi f$.
>>
>>>[!NOTATION]
>>>
>>>$$\omega$$
>>>
>>
>

>[!THEOREM] Theorem: Periodicity of Sinusoidal Signals
>
>Every [sinusoidal signal](#Sinusoidal%20Signals) $S(t) = A \sin (2\uppi f t + \varphi)$ is [periodic](./Periodic%20Signals.md) with the following [period](./Periodic%20Signals.md):
>
>$$T = \frac{1}{f} = \frac{2\uppi}{\omega}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM]  Theorem: RMS Value of Sinusoidal Signals
>
>The [RMS value](./Root-Mean-Square%20Value.md) of a [sinusoidal signal](#Sinusoidal%20Signals) $S(t) = A \sin (2\uppi f t + \varphi)$ within any integer multiple $k \in \mathbb{Z}_{\ne 0}$ of its [period](./Periodic%20Signals.md) is $\frac{A}{\sqrt{2}}$:
>
>$$\sqrt{\frac{1}{k \cdot T}\int_{t_0}^{t_0 + k \cdot T} |S(t)|^2 \,\mathrm{d}t} = \frac{A}{\sqrt{2}}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>