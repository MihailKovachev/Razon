---
tags:
    - signal-theory
---

# Bandlimited Signals

>[!DEFINITION] Definition: Bandlimited Signal
>
>Let $S(t)$ be a [continuous-time signal](../Continuous-Time%20Signals.md) with [frequency spectrum](./Fourier%20Transform%20(Signal%20Theory).md) $\mathcal{F}\{S\}$.
>
>We say that $S(t)$ is **bandlimited** if there exists some $f_{\text{max}} \in \mathbb{R}_{\ge 0}$ such that $\mathcal{F}\{S\}(f) = 0$ for all $f \in \mathbb{R}$ with $|f| \gt f_{\text{max}}$.
>
>>[!DEFINITION] Definition: Maximum Frequency
>>
>>The **maximum frequency** of $S(t)$ is the [infimum](../../../Mathematics/Set%20Theory/Orderings/Infimum.md) of all these $f_{\text{max}}$.
>>
>

[Bandlimited](./Bandlimited%20Signals.md) [continuous-time signals](../Continuous-Time%20Signals.md) are interesting because they form one broad class of [signals](../Continuous-Time%20Signals.md) which can in theory be reconstructed perfectly after being [sampled](../Sampling/Sampling%20(Signal%20Theory).md) under specific conditions. 