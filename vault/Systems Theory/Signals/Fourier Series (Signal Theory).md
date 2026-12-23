---
tags:
    - signal-theory
---

# Fourier Series (Signal Theory)

Most [periodic signals](./Periodicity%20(Signal%20Theory).md) $S(t)$ can be decomposed into an infinite sum of [sinusoidal signals](./Sinusoidal%20Signals.md), whose [frequencies](./Periodicity%20(Signal%20Theory).md) are positive integer multiples of the [fundamental frequency](./Periodicity%20(Signal%20Theory).md) of $S(t)$. These frequencies are known as the **harmonics** of $S(t)$.

## Cosine-Sine Form

$$\begin{aligned} S(t) & = a_0 + \sum_{n = 1}^{\infty} a_n \cos \left(2\uppi f n t\right) + b_n \sin \left(2\uppi f  n t\right) \\ & = a_0 + \sum_{n = 1}^{\infty} a_n \cos \left(n \omega t\right) + b_n \sin \left(n \omega t\right)\\ & = a_0 + \sum_{n = 1}^{\infty} a_n \cos \left(\frac{2\uppi}{T} n t\right) + b_n \sin \left(\frac{2\uppi}{T}  n t\right) \end{aligned}$$

|Coefficient|Period|Frequency|Angular Frequency|
|:--:|:--:|:--:|:--:|
|$a_0$|$$\frac{1}{T} \int_{t_0}^{t_0 + T} S(t)\,\mathrm{d}t$$|$$f \int_{t_0}^{t_0 + 1/f} S(t)\,\mathrm{d}t$$|$$\frac{\omega}{2\pi} \int_{t_0}^{t_0 + 2\pi/\omega} S(t)\,\mathrm{d}t$$|
|$a_n$ ($n \ge 1$)|$$\frac{2}{T} \int_{t_0}^{t_0 + T} S(t) \cos\left(\frac{2\pi}{T} n t\right)\,\mathrm{d}t$$|$$2f \int_{t_0}^{t_0 + 1/f} S(t) \cos(2\pi f n t)\,\mathrm{d}t$$|$$\frac{\omega}{\pi} \int_{t_0}^{t_0 + 2\pi/\omega} S(t) \cos(n \omega t)\,\mathrm{d}t$$|
|$b_n$ ($n \ge 1$)|$$\frac{2}{T} \int_{t_0}^{t_0 + T} S(t) \sin\left(\frac{2\pi}{T} n t\right)\,\mathrm{d}t$$|$$2f \int_{t_0}^{t_0 + 1/f} S(t) \sin(2\pi f n t)\,\mathrm{d}t$$|$$\frac{\omega}{\pi} \int_{t_0}^{t_0 + 2\pi/\omega} S(t) \sin(n \omega t)\,\mathrm{d}t$$|

>[!THEOREM] Theorem: Signal Parity and Cosine-Sine Form
>
>Let $S(t)$ be a [periodic signal](./Periodicity%20(Signal%20Theory).md) with a [Fourier series decomposition](./Fourier%20Series%20(Signal%20Theory).md).
>
>If $S(t)$ is [even](../../Mathematics/Analysis/Real%20Analysis/Real%20Functions/Parity.md), then $S(t)$ has only [cosine](../../Mathematics/Analysis/Real%20Analysis/Real%20Functions/Real%20Trigonometric%20Functions/Real%20Cosine%20Function.md) components ($b_n = 0$ for all $n \ge 1$) and the coefficients $a_n$ can be obtained by integrating over half the [period](./Periodicity%20(Signal%20Theory).md) and doubling the result:
>
>|Coefficient|Period|Frequency|Angular Frequency|
>|:--:|:--:|:--:|:--:|
>|$a_0$|$$\frac{2}{T} \int_{0}^{T/2} S(t)\,\mathrm{d}t$$|$$2f \int_{0}^{1/(2f)} S(t)\,\mathrm{d}t$$|$$\frac{\omega}{\pi} \int_{0}^{\pi/\omega} S(t)\,\mathrm{d}t$$|
>|$a_n$ ($n \ge 1$)|$$\frac{4}{T} \int_{0}^{T/2} S(t) \cos\left(\frac{2\pi}{T} n t\right)\,\mathrm{d}t$$|$$4f \int_{0}^{1/(2f)} S(t) \cos(2\pi f n t)\,\mathrm{d}t$$|$$\frac{2\omega}{\pi} \int_{0}^{\pi/\omega} S(t) \cos(n \omega t)\,\mathrm{d}t$$|
>|$b_n$ ($n \ge 1$)|$$0$$|$$0$$|$$0$$|
>
>If $S(t)$ is [odd](../../Mathematics/Analysis/Real%20Analysis/Real%20Functions/Parity.md), then $S(t)$ has only [sine](../../Mathematics/Analysis/Real%20Analysis/Real%20Functions/Real%20Trigonometric%20Functions/Real%20Sine%20Function.md) components and a zero [DC component](./DC-AC%20Decomposition.md) ($a_n = 0$ for all $n \ge 0$) and the components $b_n$ can be obtained by integrating over half the [period](./Periodicity%20(Signal%20Theory).md) and doubling the result:
>
>|Coefficient|Period|Frequency|Angular Frequency|
>|:--:|:--:|:--:|:--:|
>|$a_0$|$$0$$|$$0$$|$$0$$|
>|$a_n$ ($n \ge 1$)|$$0$$|$$0$$|$$0$$|
>|$b_n$ ($n \ge 1$)|$$\frac{4}{T} \int_{0}^{T/2} S(t) \sin\left(\frac{2\pi}{T} n t\right)\,\mathrm{d}t$$|$$4f \int_{0}^{1/(2f)} S(t) \sin(2\pi f n t)\,\mathrm{d}t$$|$$\frac{2\omega}{\pi} \int_{0}^{\pi/\omega} S(t) \sin(n \omega t)\,\mathrm{d}t$$|
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM] Theorem: Half-Wave Symmetry and Cosine-Sine Form
>
>Let $S(t)$ be a [periodic signal](./Periodicity%20(Signal%20Theory).md) with a [Fourier series decomposition](./Fourier%20Series%20(Signal%20Theory).md).
>
>If $S(t)$ is [half-wave symmetric](./Half-Wave%20Symmetry.md), then $S(t)$ has no [DC component](./DC-AC%20Decomposition.md) and no even-indexed components ($a_0 = 0$ and $a_n = b_n = 0$ for $n = 2, 4, 6, \dotsc$) and the rest of the coefficients can be obtained by integrating over half the [period](./Periodicity%20(Signal%20Theory).md) and doubling the result:
>
>|Coefficient|Period|Frequency|Angular Frequency|
>|:--:|:--:|:--:|:--:|
>|$a_0$|$$0$$|$$0$$|$$0$$|
>|$a_n$ ($n$ even)|$$0$$|$$0$$|$$0$$|
>|$a_n$ ($n$ odd)|$$\frac{4}{T} \int_{t_0}^{t_0 + T/2} S(t) \cos\left(\frac{2\pi}{T} n t\right)\,\mathrm{d}t$$|$$4f \int_{t_0}^{t_0 + 1/(2f)} S(t) \cos(2\pi f n t)\,\mathrm{d}t$$|$$\frac{2\omega}{\pi} \int_{t_0}^{t_0 + \pi/\omega} S(t) \cos(n \omega t)\,\mathrm{d}t$$|
>|$b_n$ ($n$ even)|$$0$$|$$0$$|$$0$$|
>|$b_n$ ($n$ odd)|$$\frac{4}{T} \int_{t_0}^{t_0 + T/2} S(t) \sin\left(\frac{2\pi}{T} n t\right)\,\mathrm{d}t$$|$$4f \int_{t_0}^{t_0 + 1/(2f)} S(t) \sin(2\pi f n t)\,\mathrm{d}t$$|$$\frac{2\omega}{\pi} \int_{t_0}^{t_0 + \pi/\omega} S(t) \sin(n \omega t)\,\mathrm{d}t$$|
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM] Theorem: Quarter-Wave Symmetry and Cosine-Sine Form
>
>Let $S(t)$ be a [periodic signal](./Periodicity%20(Signal%20Theory).md) with a [Fourier series decomposition](./Fourier%20Series%20(Signal%20Theory).md).
>
>If $S(t)$ [quarter-wave symmetric](./Quarter-Wave%20Symmetry.md) with [even parity](../../Mathematics/Analysis/Real%20Analysis/Real%20Functions/Parity.md), the existing coefficients can be obtained by integrating over a quarter of the [period](./Periodicity%20(Signal%20Theory).md) and quadrupling the result:
>
>|Coefficient|Period|Frequency|Angular Frequency|
>|:--:|:--:|:--:|:--:|
>|$a_0$|$$0$$|$$0$$|$$0$$|
>|$a_n$ ($n$ even)|$$0$$|$$0$$|$$0$$|
>|$a_n$ ($n$ odd)|$$\frac{8}{T} \int_{0}^{T/4} S(t) \cos\left(\frac{2\pi}{T} n t\right)\,\mathrm{d}t$$|$$8f \int_{0}^{1/(4f)} S(t) \cos(2\pi f n t)\,\mathrm{d}t$$|$$\frac{4\omega}{\pi} \int_{0}^{\pi/(2\omega)} S(t) \cos(n \omega t)\,\mathrm{d}t$$|
>|$b_n$ ($n \ge 1$)|$$0$$|$$0$$|$$0$$|
>
>If $S(t)$ [quarter-wave symmetric](./Quarter-Wave%20Symmetry.md) with [odd parity](../../Mathematics/Analysis/Real%20Analysis/Real%20Functions/Parity.md), the existing coefficients can be obtained by integrating over a quarter of the [period](./Periodicity%20(Signal%20Theory).md) and quadrupling the result:
>
>|Coefficient|Period|Frequency|Angular Frequency|
>|:--:|:--:|:--:|:--:|
>|$a_0$|$$0$$|$$0$$|$$0$$|
>|$a_n$ ($n \ge 1$)|$$0$$|$$0$$|$$0$$|
>|$b_n$ ($n$ even)|$$0$$|$$0$$|$$0$$|
>|$b_n$ ($n$ odd)|$$\frac{8}{T} \int_{0}^{T/4} S(t) \sin\left(\frac{2\pi}{T} n t\right)\,\mathrm{d}t$$|$$8f \int_{0}^{1/(4f)} S(t) \sin(2\pi f n t)\,\mathrm{d}t$$|$$\frac{4\omega}{\pi} \int_{0}^{\pi/(2\omega)} S(t) \sin(n \omega t)\,\mathrm{d}t$$|
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM] Theorem: Amplitude-Phase $\to$ Cosine-Sine Form
>
>$$\begin{aligned} a_0 & = A_0 \\ a_n & = A_n \sin \varphi_n, & n \ge 1 \\ b_n & = A_n \cos \varphi_n, & n \ge 1 \end{aligned}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM] Theorem: Complex Exponential $\to$ Cosine-Sine Form
>
>$$\begin{aligned} a_0 & = c_0 \\ a_n & = 2\operatorname{Re} c_n, & n \ge 1 \\ b_n & = \mathrm{i}(c_n - c_{-n}) = -2\operatorname{Im} c_n, & n \ge 1 \end{aligned}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

## Amplitude-Phase Form

$$\begin{aligned} S(t) & = A_0 + \sum_{n = 1}^{\infty} A_n \sin \left(2\uppi f n t + \varphi_n\right) \\ & = A_0 + \sum_{n = 1}^{\infty} A_n \sin \left(n \omega t + \varphi_n\right) \\ & = A_0 + \sum_{n = 1}^{\infty} A_n \sin \left(\frac{2\uppi}{T} n t + \varphi_n\right) \end{aligned}$$

For most [periodic](./Periodicity%20(Signal%20Theory).md) [continuous-time signals](./Continuous-Time%20Signals.md) $S(t)$, the amplitudes $A_n$ can be shown to be bounded in a way which depends on the form of $S(t)$:

- Usually, if $S(t)$ has [jump discontinuities](../../Mathematics/Analysis/Continuity/Continuity.md), then the amplitudes $A_n$ are [big O](../../Mathematics/Analysis/Real%20Analysis/Asymptotic%20Analysis/Big%20O%20Notation.md) of $\frac{1}{n}$.
- Usually, if $S(t)$ has [non-differentiabilities](../../Mathematics/Analysis/Real%20Analysis/Real%20Functions/Differentiability%20(Real%20Functions).md), then the amplitudes $A_n$ are [big O](../../Mathematics/Analysis/Real%20Analysis/Asymptotic%20Analysis/Big%20O%20Notation.md) of $\frac{1}{n^2}$.
- Usually, if $S(t)$ is [differentiable](../../Mathematics/Analysis/Real%20Analysis/Real%20Functions/Differentiability%20(Real%20Functions).md), then the amplitudes $A_n$ are [big O](../../Mathematics/Analysis/Real%20Analysis/Asymptotic%20Analysis/Big%20O%20Notation.md) of $\frac{1}{n^k}$ for some $k \ge 3$.

This allows a qualitative judgement of the presence of higher frequencies within $S(t)$. Specifically, the smoother $S(t)$ is locally, the lesser the proportion of higher overtones it contains.

>[!THEOREM] Theorem: Cosine-Sine Form $\to$ Amplitude-Phase
>
>$$\begin{aligned} A_0 & = a_0 \\ A_n & = \sqrt{a_n^2 + b_n^2}, & n \ge 1 \end{aligned}$$
>
>$$\varphi_n = \begin{cases} \displaystyle \arctan \left( \frac{a_n}{b_n}\right) & \text{if } b_n \gt 0 \\ \displaystyle \arctan \left(\frac{a_n}{b_n}\right) + \pi & \text{if } b_n \lt 0 \text{ and } a_n \ge 0 \\ \displaystyle \arctan \left(\frac{a_n}{b_n}\right) - \pi & \text{if } b_n \lt 0 \text{ and } a_n \lt 0 \\ + \displaystyle \frac{\pi}{2} & \text{if } b_n = 0 \text{ and } a_n \gt 0 \\ -\displaystyle \frac{\pi}{2} & \text{if } b_n = 0 \text{ and } a_n \lt 0 \\ \text{undefined (conventionally 0)} & \text{if } b_n = 0 \text{ and } a_n = 0 \end{cases}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM] Theorem: Complex Exponential $\to$ Amplitude-Phase
>
>$$\begin{aligned} A_0 & = c_0 \\ A_n & = 2|c_n|, & n \ge 1 \end{aligned}$$
>
>$$\varphi_n = \begin{cases} \displaystyle \arctan \left( -\frac{\operatorname{Re} c_n}{\operatorname{Im} c_n}\right) & \text{if } \operatorname{Im} c_n \lt 0 \\ \displaystyle \arctan \left(-\frac{\operatorname{Re} c_n}{\operatorname{Im} c_n}\right) + \pi & \text{if } \operatorname{Im} c_n \gt 0 \text{ and } \operatorname{Re} c_n \ge 0 \\ \displaystyle \arctan \left(-\frac{\operatorname{Re} c_n}{\operatorname{Im} c_n}\right) - \pi & \text{if } \operatorname{Im} c_n \gt 0 \text{ and } \operatorname{Re} c_n \lt 0 \\ + \displaystyle \frac{\pi}{2} & \text{if } \operatorname{Im} c_n = 0 \text{ and } \operatorname{Re} c_n \gt 0 \\ -\displaystyle \frac{\pi}{2} & \text{if } \operatorname{Im} c_n = 0 \text{ and } \operatorname{Re} c_n \lt 0 \\ \text{undefined (conventionally 0)} & \text{if } \operatorname{Im} c_n = 0 \text{ and } \operatorname{Re} c_n = 0 \end{cases}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

## Complex Exponential Form

$$\begin{aligned} S(t) & = \sum_{n = -\infty}^{\infty} c_n \mathrm{e}^{i 2\uppi f n t} \\ & = \sum_{n = -\infty}^{\infty} c_n \mathrm{e}^{i n \omega t} \\ & = \sum_{n = -\infty}^{\infty} c_n \mathrm{e}^{i \frac{2\uppi}{T} n t} \end{aligned}$$

|Coefficient|Period|Frequency|Angular Frequency|
|:--:|:--:|:--:|:--:|
|$c_n$ ($n \in \mathbb{Z}$)|$$\frac{1}{T} \int_{t_0}^{t_0 + T} S(t) \mathrm{e}^{-\mathrm{i} \frac{2\pi}{T} n t}\,\mathrm{d}t$$|$$f \int_{t_0}^{t_0 + 1/f} S(t) \mathrm{e}^{-\mathrm{i} 2\pi f n t}\,\mathrm{d}t$$|$$\frac{\omega}{2\pi} \int_{t_0}^{t_0 + 2\pi/\omega} S(t) \mathrm{e}^{-\mathrm{i} n \omega t}\,\mathrm{d}t$$|

>[!THEOREM] Theorem:
>
>$$c_n = c_{-n}^{\ast}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM] Theorem: Cosine-Sine $\to$ Complex Exponential
>
>$$\begin{aligned} c_0 & = a_0 \\ c_n & = \frac{a_n - \mathrm{i} b_n}{2}, & n \ge 1 \\ c_{-n} & = \frac{a_n + \mathrm{i} b_n}{2}, & n \ge 1 \end{aligned}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM] Theorem: Amplitude-Phase $\to$ Complex Exponential
>
>$$\begin{aligned} c_0 & = A_0 \\ c_n & = \frac{A_n}{2} \mathrm{e}^{\mathrm{i} \left(\varphi_n - \frac{\pi}{2}\right)} = -\frac{\mathrm{i}}{2} A_n \mathrm{e}^{\mathrm{i} \varphi_n}, & n \ge 1 \\ c_{-n} & = \frac{A_n}{2} \mathrm{e}^{-\mathrm{i} \left(\varphi_n - \frac{\pi}{2}\right)} = \frac{\mathrm{i}}{2} A_n \mathrm{e}^{-\mathrm{i} \varphi_n}, & n \ge 1 \end{aligned}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>