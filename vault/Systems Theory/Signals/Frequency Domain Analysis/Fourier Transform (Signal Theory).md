---
tags:
    - signal-theory
---

# Fourier Transform (Signal Theory)

>[!DEFINITION] Definition: Fourier Transform (Frequency)
>
>The **Fourier transform** of a [continuous-time signal](../Continuous-Time%20Signals.md) $S(t)$ is the [function](../../../Mathematics/Analysis/Complex%20Analysis/Complex-Valued%20Functions%20of%20a%20Real%20Variable/Complex-Valued%20Function%20of%20a%20Real%20Variable.md) $\mathcal{F}\{S\}$ defined as follows:
>
>$$\mathcal{F}\{S\}(f) \overset{\text{def}}{=} \int_{-\infty}^{+\infty} S(t) \cdot \mathrm{e}^{-\mathrm{i}2\uppi f t}\,\mathrm{d}t$$
>
>>[!NOTATION]
>>
>>$$\mathcal{F}\{S\}(f) \qquad \hat{S}(f)$$
>>
>

>[!DEFINITION] Definition: Fourier Transform (Angular Frequency)
>
>The **Fourier transform** of a [continuous-time signal](../Continuous-Time%20Signals.md) $S(t)$ is the [function](../../../Mathematics/Analysis/Complex%20Analysis/Complex-Valued%20Functions%20of%20a%20Real%20Variable/Complex-Valued%20Function%20of%20a%20Real%20Variable.md) $\mathcal{F}\{S\}$ defined as follows:
>
>$$\mathcal{F}\{S\}(\omega) \overset{\text{def}}{=} \int_{-\infty}^{+\infty} S(t) \cdot \mathrm{e}^{-\mathrm{i} \omega t}\,\mathrm{d}t$$
>
>>[!NOTATION]
>>
>>$$\mathcal{F}\{S\}(\omega) \qquad \hat{S}(\omega)$$
>>
>

The **Fourier transform** is an extension of the [Fourier series](../Fourier%20Series%20(Signal%20Theory).md) to non-[periodic](../Periodicity%20(Signal%20Theory).md) [continuous-time signals](../Continuous-Time%20Signals.md) $S(t)$. The core idea is to treat $S(t)$ as [periodic](../Periodicity%20(Signal%20Theory).md) with an "infinitely long" [fundamental period](../Periodicity%20(Signal%20Theory).md). We can express $S(t)$ using the [complex Fourier series](../Fourier%20Series%20(Signal%20Theory).md)

$$S(t) = \sum_{n = -\infty}^{n = +\infty} c_n \mathrm{e}^{\mathrm{i} \frac{2\uppi}{T} n t}$$

with the following coefficients:

$$c_n = \frac{1}{T} \int_{-T/2}^{+T/2} S(t) \mathrm{e}^{-\mathrm{i} \frac{2\uppi}{T} n t}\,\mathrm{d}t$$

By substituting this directly into the [complex Fourier series](../Fourier%20Series%20(Signal%20Theory).md) for $S(t)$, we get the following:

$$S(t) = \sum_{n = -\infty}^{n = +\infty} \left( \frac{1}{T} \int_{-T/2}^{+T/2} S(\tau) \mathrm{e}^{-\mathrm{i} \frac{2\uppi}{T} n \tau}\,\mathrm{d}\tau \right) \mathrm{e}^{\mathrm{i} \frac{2\uppi}{T} n t}$$

The [frequency](../Periodicity%20(Signal%20Theory).md) of the $n$-th [harmonic](../Fourier%20Series%20(Signal%20Theory).md) is $f_n = n f = \frac{n}{T}$. The "distance" $\Delta f$ between two consecutive [harmonics](../Fourier%20Series%20(Signal%20Theory).md) is therefore equal to the [fundamental frequency](../Periodicity%20(Signal%20Theory).md) $f$ and so $\Delta f = \frac{1}{T}$:

$$S(t) = \sum_{n=-\infty}^{n=+\infty} \left( \int_{-T/2}^{+T/2} S(\tau) \mathrm{e}^{-\mathrm{i}2\uppi f_n \tau}\,\mathrm{d}\tau \right) \mathrm{e}^{\mathrm{i}2\uppi f_n t}\,\Delta f$$

We now see what happens for $T \to \infty$:

- The integration limits $\pm T/2$ become $\pm \infty$.
- The spacing $\Delta f = \frac{1}{T}$ becomes the infinitesimally small $\mathrm{d}f$.
- The discrete [harmonics](../Fourier%20Series%20(Signal%20Theory).md) frequencies $f_n = n \Delta f$ become the continuous frequency variable $f$, completely absorbing the integer index $n$.
- The sum $\sum_{n=-\infty}^{+\infty} (\cdots)\,\Delta f$ becomes the integral $\int_{-\infty}^{+\infty} (\cdots)\,\mathrm{d}f$.

We therefore get the following:

$$S(t) = \int_{-\infty}^{+\infty} \left( \int_{-\infty}^{+\infty} S(\tau) \mathrm{e}^{-\mathrm{i} 2\uppi f \tau}\,\mathrm{d}\tau \right) \mathrm{e}^{\mathrm{i} 2\uppi f t} \,\mathrm{d}f$$

We can compare this expression with the original [Fourier series](../Fourier%20Series%20(Signal%20Theory).md) side by side:

|Finite Period|Infinite Period|
|:--:|:--:|
|$$\sum_{n = -\infty}^{n = +\infty} \underset{c_n}{\underbrace{\left( \frac{1}{T} \int_{-T/2}^{+T/2} S(\tau) \mathrm{e}^{-\mathrm{i} 2\uppi f_n \tau}\,\mathrm{d}\tau \right)}} \mathrm{e}^{\mathrm{i} 2\uppi f_n t}$$|$$\int_{-\infty}^{+\infty} \underset{\mathcal{F}\{S\}(f)}{\underbrace{\left( \int_{-\infty}^{+\infty} S(\tau) \mathrm{e}^{-\mathrm{i} 2\uppi f \tau}\,\mathrm{d}\tau \right)}} \mathrm{e}^{\mathrm{i} 2\uppi f t} \,\mathrm{d}f$$|

We see that the two are very similar. Specifically, the inner integral in the case of an infinite [period](../Periodicity%20(Signal%20Theory).md), denoted here by $\mathcal{F}\{S\}(f)$, plays a role analogous to the role of $c_n$ in the case of a finite [period](../Periodicity%20(Signal%20Theory).md). However, $c_n$ contains a factor of $\frac{1}{T}$, while $\mathcal{F}\{S\}(f)$ does not, since $\frac{1}{T}$ becomes the infinitesimal $\mathrm{d}f$ when the [period](../Periodicity%20(Signal%20Theory).md) approaches infinity. In the case of a finite [period](../Periodicity%20(Signal%20Theory).md), the coefficient $c_n$ serves as a measure of the presence of a specific [harmonic](../Fourier%20Series%20(Signal%20Theory).md) in the [signal](../Continuous-Time%20Signals.md) $S(t)$. Since the distance between the [harmonics](../Fourier%20Series%20(Signal%20Theory).md) becomes infinitely small in the case of an infinite [period](../Periodicity%20(Signal%20Theory).md), $\mathcal{F}\{S\}(f)$ measures how much the "harmonic content" of $S(t)$ is concentrated around the frequency $f$, i.e. it is a form of "frequency density". This entire process is precisely what we mean by "Fourier transform".

The [Fourier transform](./Fourier%20Transform%20(Signal%20Theory).md) of a [signal](../Continuous-Time%20Signals.md) $S(t)$ is therefore just a function which takes a specific frequency value ($f$ or $\omega$) as an input and outputs how much densely packed the harmonics around it are.

Just like not every [periodic](../Periodicity%20(Signal%20Theory).md) [continuous-time signal](../Continuous-Time%20Signals.md) has a [Fourier series](../Fourier%20Series%20(Signal%20Theory).md), not every [continuous-time signal](../Continuous-Time%20Signals.md) has a [Fourier transform](./Fourier%20Transform%20(Signal%20Theory).md) defined for every frequency. In fact, [DC signals](../DC%20Signal.md) and [periodic](../Periodicity%20(Signal%20Theory).md) [continuous-time signal](../Continuous-Time%20Signals.md) are amongst the most common lacking [Fourier transforms](./Fourier%20Transform%20(Signal%20Theory).md) in the traditional sense.

>[!THEOREM] Theorem: Absolute Integrability Condition for Fourier Transform
>
>If a [continuous-time signal](../Continuous-Time%20Signals.md) $S(t)$ is [Lebesgue absolutely integrable](TODO), then $S(t)$ has a [Fourier transform](./Fourier%20Transform%20(Signal%20Theory).md):
>
>$$\int_{-\infty}^{+\infty} |S(t)|\,\mathrm{d}t \lt \infty \implies \exists \mathcal{F}\{S\}:\mathbb{R} \to \mathbb{C}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM] Theorem: Linearity of the Fourier Transform
>
>If $S_1(t)$ and $S_2(t)$ [continuous-time signals](../Continuous-Time%20Signals.md) with existing [Fourier transforms](./Fourier%20Transform%20(Signal%20Theory).md), then, for all $\alpha, \beta \in \mathbb{C}$, we have:
>
>$$\mathcal{F}\{\alpha S_1(t) + \beta S_2(t)\}(f) = \alpha \mathcal{F}\{S_1\}(f) + \beta\mathcal{F}\{S_2\}(f)$$
>
>$$\mathcal{F}\{\alpha S_1(t) + \beta S_2(t)\}(\omega) = \alpha \mathcal{F}\{S_1\}(\omega) + \beta\mathcal{F}\{S_2\}(\omega)$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM] Theorem: Time-Shifts and Fourier Transforms
>
>If $S(t)$ is a [continuous-time signal](../Continuous-Time%20Signals.md) with an existing [Fourier transform](./Fourier%20Transform%20(Signal%20Theory).md) $\mathcal{F}\{S\}$, then we have
>
>$$\begin{aligned}\mathcal{F}\{S(t + t_0)\}(f) & = \mathrm{e}^{\mathrm{i}2\uppi f t_0} \mathcal{F}\{S\}(f) \\ \mathcal{F}\{S(t + t_0)\}(\omega) & = \mathrm{e}^{\mathrm{i}\omega t_0} \mathcal{F}\{S\}(\omega)\end{aligned}$$
>
>for all $t_0$.
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM] Parseval's Theorem
>
>Let $f(t)$ and $g(t)$ be [continuous-time signals](../Continuous-Time%20Signals.md)
>
>>[!PROOF]-
>>
>>TODO
>>
>

## Inverse Fourier Transform


