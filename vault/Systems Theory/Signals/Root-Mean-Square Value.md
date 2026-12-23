---
tags:
    - signal-theory
---

# Root-Mean-Square Value

>[!DEFINITION] Definition: Root-Mean-Square Value
>
>The **root-mean-square value** (**RMS value**) of a [signal](./Continuous-Time%20Signals.md) $S(t)$ within a time span $[t_1, t_2]$ is defined as follows:
>
>$$\sqrt{\frac{1}{t_2 - t_1}\int_{t_1}^{t_2} |S(t)|^2 \,\mathrm{d}t}$$
>
>>[!TIP]
>>
>>In [electrical engineering](../../Electrical%20Engineering/Electrical%20Engineering.md), the [RMS value](./Root-Mean-Square%20Value.md) is also known as the **effective value**.
>>
>
>>[!NOTATION]
>>
>>$$S_{\text{RMS}} \qquad S_{\text{eff}} \qquad S$$
>>
>

>[!THEOREM] Theorem: Effective Value of Sum of Signals
>
>If a [signal](./Continuous-Time%20Signals.md) $S(t)$ can be expressed as a (potentially infinite) sum of [signals](./Continuous-Time%20Signals.md) $S_1(t), S_2(t), \dotsc$, then the [RMS value](./Root-Mean-Square%20Value.md) of $S(t)$ within a time span $[t_1, t_2]$ is related to the [effective values](#Effective%20Value) of $S_1(t), S_2(t),\dotsc$ as follows:
>
>$$S_{\text{RMS}} = \sqrt{\sum_{n} S_{n, \text{RMS}}^2 + \sum_{i \ne j} \frac{1}{t_2 - t_1} \int_{t_1}^{t_2} S_i(t) S_j(t) \,\mathrm{d}t}$$
>
>>[!THEOREM] Theorem: DC and AC
>>
>>If $S(t) = S_{\text{DC}} + S_{\text{AC}}(t)$  is the [DC-AC decomposition](./DC-AC%20Decomposition.md) of $S(t)$ on $[t_1, t_2]$, then the [effective value](./Root-Mean-Square%20Value.md) of $S(t)$ is the following:
>>
>>$$S_{\text{RMS}} = \sqrt{S_{\text{DC}}^2 + S_{\text{AC, RMS}}^2}$$
>>
>>>[!PROOF]-
>>>
>>>TODO
>>>
>>
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM] Theorem: RMS Value from Mean Value and Fourier Series
>
>Let $S(t)$ be a [periodic](./Periodicity%20(Signal%20Theory).md) [signal](./Continuous-Time%20Signals.md) with an [amplitude-phase Fourier series](./Fourier%20Series%20(Signal%20Theory).md#Amplitude-Phase%20Form).
>
>The [RMS value](./Root-Mean-Square%20Value.md) of $S(t)$ for any integer multiple of its period can be expressed using its [DC component](./DC-AC%20Decomposition.md) $A_0$ and the [RMS values](./Root-Mean-Square%20Value.md) $S_{\text{RMS},n}$ of its [amplitude-phase harmonics](./Fourier%20Series%20(Signal%20Theory).md#Amplitude-Phase%20Form) as follows:
>
>$$S_{\text{RMS}} = \sqrt{A_0^2 + \sum_{n = 1}^{\infty} S_{\text{RMS},n}^2}$$
>
>The [effective value](./Root-Mean-Square%20Value.md) of $S(t)$ for any integer multiple of its period can be expressed using its [DC component](./DC-AC%20Decomposition.md) $A_0$ and the amplitudes $A_1, A_2, \dotsc$ of its [amplitude-phase harmonics](./Fourier%20Series%20(Signal%20Theory).md#Amplitude-Phase%20Form) as follows:
>
>$$S_{\text{RMS}} = \sqrt{A_0^2 + \frac{1}{2}\sum_{n = 1}^{\infty} A_n^2}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>