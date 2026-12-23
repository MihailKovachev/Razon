---
tags:
    - signal-theory
---

# Discrete Fourier Transform (Signal Theory)

The **discrete Fourier transform** takes a [sequence of samples](../Sampling/Sampling%20(Signal%20Theory).md) $x_0, x_1, \dotsc, x_{N-1}$ of a [continuous-time signal](../Continuous-Time%20Signals.md) $x(t)$ and computes another [sequence](../../../Mathematics/Analysis/Complex%20Analysis/Complex%20Sequences.md) $(X_k)_{k \in \mathbb{Z}}$

Consider  which has been [sampled](../Sampling/Sampling%20(Signal%20Theory).md) in the following way:

- The [sampling](../Sampling/Sampling%20(Signal%20Theory).md) occurred within a time period $[t_{\text{start}}, t_{\text{end}})$ for a total duration $T = t_{\text{end}} - t_{\text{start}}$.
- The [sampling](../Sampling/Sampling%20(Signal%20Theory).md) produced $N$ samples $x_n = x(t_n)$ which are all equally spaced within $T$.
- The [sampling](../Sampling/Sampling%20(Signal%20Theory).md) occurred such that all $x_0, x_1, \dotsc, x_{N-1}$ were a [sampling period](../Sampling/Sampling%20(Signal%20Theory).md#Periodic%20Sampling) $T_S = \frac{T}{N}$ ([sampling frequency](../Sampling/Sampling%20(Signal%20Theory).md#Periodic%20Sampling) $f_S$).

The [discrete Fourier transform](../../../Mathematics/Analysis/Complex%20Analysis/Discrete%20Fourier%20Transform%20(Complex%20Sequences).md) (**DFT**) is the process of taking $x_0, x_1, \dotsc, x_{N-1}$ and computing a set of associated **DFT coefficients** $(X_k)_{k \in \mathbb{Z}}$:

$$X_k = \sum_{n=0}^{N-1} x_n \exp\left(-\frac{2\uppi \mathrm{i}kn}{N}\right)$$

Each [DFT coefficient](./Discrete%20Fourier%20Transform%20(Signal%20Theory).md) $X_k$ is associated with a frequency $f_k = k \frac{f_S}{N} = \frac{k}{T}$. 

>[!DEFINITION] Definition: Bin
>
>Each combination $(X_k, f_k)$ of a [DFT coefficient](./Discrete%20Fourier%20Transform%20(Signal%20Theory).md) $X_k$ and its associated frequency $f_k$ is known as a **bin**.
>
>>[!NOTE]
>>
>>Sometimes, the word "bin" is also used to refer to just $X_k$ or just $f_k$.
>>
>

## Discrete Fourier Transform of a Periodic Signal

>[!THEOREM] Theorem
>
>Let $x(t)$ be a [continuous-time signal](../Continuous-Time%20Signals.md) which is [[periodic]]
>
>>[!PROOF]-
>>
>>TODO
>>
>