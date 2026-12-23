---
tags:
    - complex-analysis
    - analysis
    - mathematics
---

# Discrete Fourier Transform (Complex Sequences)

>[!DEFINITION] Definition: Discrete Fourier Transform (Complex Sequences)
>
>The **discrete Fourier transform** of a [complex sequence](./Complex%20Sequences.md) $x_0, x_1, \dotsc, x_{N-1}$ is the [bi-infinite complex sequence](./Complex%20Sequences.md) $(X_k)_{k \in \mathbb{Z}}$ defined using the [complex exponential function](./Complex%20Functions/Complex%20Exponential%20Function.md) as follows:
>
>$$X_k = \sum_{n=0}^{N-1} x_n \exp\left(-\frac{2\uppi \mathrm{i}kn}{N}\right)$$
>

>[!DEFINITION] Definition: Inverse Discrete Fourier Transform
>
>The **inverse discrete Fourier transform** of a [complex sequence](./Complex%20Sequences.md) $X_0, X_1, \dotsc, X_{N-1}$ is the [complex sequence](./Complex%20Sequences.md) $x_0, x_1, \dotsc, x_{N-1}$ defined using the [complex exponential function](./Complex%20Functions/Complex%20Exponential%20Function.md) as follows:
>
>$$x_k = \frac{1}{N}\sum_{n=0}^{N-1} X_n \exp\left(\frac{2\uppi \mathrm{i}kn}{N}\right)$$
>

>[!THEOREM] Theorem: Periodicity of the Discrete Fourier Transform
>
>The [discrete Fourier transform](./Discrete%20Fourier%20Transform%20(Complex%20Sequences).md) $(X_k)_{k \in \mathbb{Z}}$ of a [complex sequence](./Complex%20Sequences.md) $(x_k)_{k \in \{0,1, \dotsc, N-1\}}$ is $N$-[periodic](TODO):
>
>$$X_{k \pm N} = X_k \qquad \forall k \in \mathbb{Z}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM] Theorem: Conjugacy of Reflection
>
>Let $(x_k)_{k \in \{0,1, \dotsc, N-1\}}$ be a [complex sequence](./Complex%20Sequences.md) and let $(X_k)_{k \in \mathbb{Z}}$ be its [discrete Fourier transform](./Discrete%20Fourier%20Transform%20(Complex%20Sequences).md).
>
>Then $X_k = X_{-k}^{\ast}$ for all $k \in \mathbb{Z}$ if and only if $\operatorname{Im}\{x_k\} = 0$ for all $k \in \{0,1, \dotsc, N-1\}$.
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM] Periodic Nyquist-Shannon Sampling Theorem
>
>Let $x: \mathbb{R} \to \mathbb{C}$ be a [periodic](TODO) [complex-valued function of a real variable](./Complex-Valued%20Functions%20of%20a%20Real%20Variable/Complex-Valued%20Function%20of%20a%20Real%20Variable.md) with [fundamental period](TODO) $T \gt 0$ and [fundamental frequency](TODO) $f$. Suppose that $x(t)$ has a [Fourier series](./Complex-Valued%20Functions%20of%20a%20Real%20Variable/Fourier%20Series%20(Complex-Valued%20Functions%20of%20a%20Real%20Variable).md) with the following [complex exponential form](./Complex-Valued%20Functions%20of%20a%20Real%20Variable/Fourier%20Series%20(Complex-Valued%20Functions%20of%20a%20Real%20Variable).md):
>
>$$x(t) = \sum_{n = -\infty}^{+\infty} c_n \mathrm{e}^{2\uppi \mathrm{i} f n t}$$
>
>Let $N \ge 1$, let $T_S = \frac{T}{N}$ and let $t_0, t_1, \dotsc, t_{N-1} \in \mathbb{R}$ be such that $t_j - t_{j-1} = T_S$ for all $j \in \{1, \dotsc, N-1\}$.
>
>If there exists some $M \in \mathbb{N}_0$ such that $2M + 1 \le N$ and $c_n = 0$ for all $n \in \mathbb{Z}$ with $|n| \gt M$, then the coefficients $c_n$ are determined by the [discrete Fourier transform](./Discrete%20Fourier%20Transform%20(Complex%20Sequences).md) $(X_k)_{k \in \mathbb{Z}}$ of the [sequence](./Complex%20Sequences.md) $x(t_0), x(t_1), \dotsc, x(t_{N-1})$ as follows:
>
>$$c_n = \begin{cases} \displaystyle \frac{1}{N} \mathrm{e}^{-2\uppi \mathrm{i} f n t_0} X_n & \text{if } n \in \{-M, \dotsc, 0, \dotsc, M\}\\ 0 & \text{otherwise}\end{cases}$$
>
>>[!TIP]
>>
>>The condition $2M + 1 \le N$ can alternatively be expressed as $f_S \gt 2 f_{\text{max}}$, where $f_S = \frac{1}{T_S}$ and $f_{\text{max}}$ is the highest frequency [harmonic](./Complex-Valued%20Functions%20of%20a%20Real%20Variable/Fourier%20Series%20(Complex-Valued%20Functions%20of%20a%20Real%20Variable).md) present in $x(t)$.
>>
>
>>[!PROOF]-
>>
>>TODO
>>
>