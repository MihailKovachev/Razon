---
tags:
    - real-analysis
    - analysis
    - mathematics
---

# Heaviside Step Function

>[!DEFINITION] Definition: Heaviside Step Function
>
>The **Heaviside step function** is the [real function](./Real%20Functions.md) $H: \mathbb{R} \to \mathbb{R}$ defined as follows:
>
>$$H(x) = \begin{cases}0, & x \lt 0 \\ 1, & x \ge 0\end{cases}$$
>
>>[!WARNING] Warning: Conventions for $H(0)$
>>
>>Some conventions define $H(0) = 0$.
>>
>

>[!ALGORITHM] Algorithm: Piecewise Decomposition into Heaviside Step Functions
>
>We are given [real function](./Real%20Functions.md) $f: \mathbb{R} \to \mathbb{R}$ which can be expressed in a piecewise manner
>
>$$f(t) = \begin{cases} f_0(t), & t \in (-\infty, t_1) \\ f_1(t), & t \in [t_1, t_2) \\ f_2(t), & t \in [t_2, t_3) \\ \vdots \\ f_{n-1}(t), & t \in [t_{n-1}, +\infty)\end{cases}$$
>
>of $n \ge 2$ pieces and we want to express it as a sum of [Heaviside step functions](./Heaviside%20Step%20Function.md).
>
>1. For each $k \in \{0, 1, \dotsc, n - 1\}$ construct the term corresponding to $f_k(t)$:
>
>    - If $k = 0$ (the first piece), then the term is $f_0(t) (1 - H(t - t_1))$.
>    - If $0 \lt k \lt n - 1$, then the term is $f_k(t) (H(t-t_k) - H(t-t_{k+1}))$.
>    - If $k = n - 1$ (the last piece), then the term is $f_k(t) H(t-t_k)$.
>
>2. The sum of all terms from step 1 is $f(t)$.
>