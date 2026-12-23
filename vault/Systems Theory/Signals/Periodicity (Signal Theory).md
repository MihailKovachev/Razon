---
tags:
    - signal-theory
---

# Periodic Signals

>[!DEFINITION] Definition: Periodic Signal
>
>A [signal](./Continuous-Time%20Signals.md) $S(t)$ is **periodic** if there exists some $\tau \in \mathbb{R}_{\gt 0}$ such that
>
>$$S(t + \tau) = S(t)$$
>
>for all $t \in \mathbb{R}$.
>
>
>>[!DEFINITION] Definition: Fundamental Period
>>
>>The **fundamental period** of $S(t)$ is the smallest $\tau \in \mathbb{R}_{\gt 0}$ such that
>>
>>$$S(t + \tau) = S(t)$$
>>
>>for all $t \in \mathbb{R}$.
>>
>>>[!NOTATION]
>>>
>>>$$T$$
>>>
>>
>
>>[!DEFINITION] Definition: Fundamental Frequency
>>
>>The **fundamental frequency** of $S(t)$ is the inverse of its [fundamental period](#Periodic%20Signals):
>>
>>$$\frac{1}{T}$$
>>
>>>[!NOTATION]
>>>
>>>$$f$$
>>>
>>
>
>>[!DEFINITION] Definition: Angular Frequency
>>
>>The **angular frequency** of $S(t)$ is defined using its [frequency](#Periodic%20Signals) as follows:
>>
>>$$2 \uppi f$$
>>
>>>[!NOTATION]
>>>
>>>$$\omega$$
>>>
>>
>

>[!THEOREM] Theorem: Sum of Periodic Signals
>
>If a [signal](./Continuous-Time%20Signals.md) $S(t)$ is a finite sum of [periodic signals](./Periodicity%20(Signal%20Theory).md) $S_1(t), \dotsc, S_n(t)$ with (possibly non-fundamental) [periods](#Periodic%20Signals) $T_1, \dotsc, T_n$ and corresponding (possibly non-fundamental) [frequencies](#Periodic%20Signals) $f_1, \dotsc, f_n$ and if there exist integers $k_1, \dotsc, k_n \in \mathbb{N}$ such that with $k_1 T_1 = \cdots = k_n T_n = T$ and $\frac{f_1}{k_1} = \cdots = \frac{f_n}{k_n} = f$, then $S(t)$ is [periodic](#Periodic%20Signals) and $T$ and $f$ are a [period](#Periodic%20Signals) and a [frequency](#Periodic%20Signals) of it, respectively.
>
>If a [continuous-time signal](./Continuous-Time%20Signals.md) $S(t)$ can be represented as a finite sum of [periodic signals](#Periodic%20Signals) $S_1(t), \dotsc, S_n(t)$ such that the ratios of all pairs of [fundamental periods](#Periodic%20Signals) $T_1, \dotsc, T_n$ (or, equivalently, of the [fundamental frequencies](#Periodic%20Signals) $f_1, \dotsc, f_n$) are [rational numbers](TODO), then $S(t)$ is itself [periodic](./Periodicity%20(Signal%20Theory).md):
>
>$$\frac{T_i}{T_j} \in \mathbb{Q}, \frac{f_i}{f_j} \in \mathbb{Q} \qquad \forall i, j \in \{1, \dotsc, n\}$$
>
>In this case, the [least common multiple](TODO) of $T_1, \dotsc, T_n$ is a [period](#Periodic%20Signals) of $S(t)$ and the [greatest common divisor](TODO) of $f_1, \dotsc, f_n$ is a [frequency](#Periodic%20Signals) of $S(t)$:
>
>$$T = \operatorname{lcm}(T_1, \dotsc, T_n)$$
>
>$$f = \operatorname{gcd}(f_1, \dotsc, f_n)$$
>
>>[!PROOF]-
>>
>>TODO
>>
>