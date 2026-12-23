---
tags:
    - signal-theory
---

# Ideal Sampling

**Ideal sampling** is a mathematical model for representing [sampling](./Sampling%20(Signal%20Theory).md). A [continuous-time signal](../Continuous-Time%20Signals.md) $f(t)$ is [periodically sampled](./Sampling%20(Signal%20Theory).md) infinitely many times with some [sampling period](./Sampling%20(Signal%20Theory).md) $T_S$ or [sampling frequency](./Sampling%20(Signal%20Theory).md) $f_S$. The $n$-th sample is modeled as a time-shifted and scaled [unit impulse](../Impulse%20Signal.md) $f(n \cdot T_S) \cdot T_S \cdot \delta (t - n \cdot T_S)$. Specifically, it is an [impulse](../Impulse%20Signal.md) which occurs at the time $n \cdot T_S$ of the sample and is "weighted" by $f(n \cdot T_S) \cdot T_S$, encoding the value $f(n \cdot T_S)$ of the sample itself. Since each sample is an [impulse](../Impulse%20Signal.md) which occurs only at the time of the sample and is zero at every other time, we define the **ideally sampled signal** $f_{\uparrow}(t)$ as follows:

$$f_{\uparrow}(t) = \sum_{n = -\infty}^{n = +\infty} f(n T_S) \cdot T_S \cdot \delta (t - n \cdot T_S)$$

![Ideally_Sampled_Signal](./res/Ideally_Sampled_Signal.svg)

>[!THEOREM] Theorem: Fourier Transform of Ideally Sampled Signal
>
>Let $x(t)$ be a [continuous-time signal](../Continuous-Time%20Signals.md) and let $x_{\uparrow}(t) = \sum_{n = -\infty}^{n = +\infty} x(n T_S) \cdot T_S \cdot \delta (t - n \cdot T_S)$ be derived by [ideal sampling](./Ideal%20Sampling.md) with [period](./Sampling%20(Signal%20Theory).md#Periodic%20Sampling) $T_S \gt 0$, [frequency](./Sampling%20(Signal%20Theory).md#Periodic%20Sampling) $f_S = \frac{1}{T_S}$ and angular frequency $\omega_S = 2\uppi f_S$.
>
>The [Fourier transforms](../Frequency%20Domain%20Analysis/Fourier%20Transform%20(Signal%20Theory).md) of the two are related as follows:
>
>$$\mathcal{F}\{x_{\uparrow}\}(f) = \sum_{k=-\infty}^{k=+\infty} \mathcal{F}\{x\}(f- k\cdot f_S)$$
>
>$$\mathcal{F}\{x_{\uparrow}\}(\omega) = \sum_{k=-\infty}^{k=+\infty} \mathcal{F}\{x\}(\omega - k\cdot \omega_S)$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

The above theorem shows us that the [frequency spectrum](../Frequency%20Domain%20Analysis/Fourier%20Transform%20(Signal%20Theory).md) of an [ideal sampling](./Ideal%20Sampling.md) is an overlaying of infinitely many copies of the [frequency spectrum](../Frequency%20Domain%20Analysis/Fourier%20Transform%20(Signal%20Theory).md) of the original [continuous-time signal](../Continuous-Time%20Signals.md) with each copy being centered at a multiple of the [sampling frequency](./Sampling%20(Signal%20Theory).md#Periodic%20Sampling):

![Ideal_Sampling_Aliasing](./res/Ideal_Sampling_Aliasing.svg)

At the [frequencies](../Frequency%20Domain%20Analysis/Fourier%20Transform%20(Signal%20Theory).md) where these copies have non-zero values and overlap, the values of their [Fourier transforms](../Frequency%20Domain%20Analysis/Fourier%20Transform%20(Signal%20Theory).md) add together and produce [aliasing](./Aliasing.md).
