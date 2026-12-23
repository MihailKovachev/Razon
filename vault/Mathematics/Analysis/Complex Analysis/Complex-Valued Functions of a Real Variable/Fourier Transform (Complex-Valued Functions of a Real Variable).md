---
tags:
    - complex-analysis
    - real-analysis
    - analysis
    - mathematics
---

# Fourier Transform (Complex-Valued Functions of a Real Variable)

>[!DEFINITION] Definition: Fourier Transform (Complex-Valued Functions of a Real Variable)
>
>Let $h: \mathbb{R} \to \mathbb{C}$ be a [complex-valued function of a real variable](./Complex-Valued%20Function%20of%20a%20Real%20Variable.md).
>
>If the [complex-valued function of a real variable](./Complex-Valued%20Function%20of%20a%20Real%20Variable.md) $\hat{h}: \mathbb{R} \to \mathbb{C}$ defined using the [Lebesgue integral](./Lebesgue%20Integrals%20(Complex-Valued%20Functions%20of%20a%20Real%20Variable).md) as
>
>$$\hat{h}(f) \overset{\text{def}}{=} \int_{\mathbb{R}} h(t) \mathrm{e}^{-\mathrm{i} 2\uppi f t}\,\mathrm{d}t$$
>
>exists, then it is known as the **Fourier transform** of $g$.
>

>[!THEOREM] Theorem: Linearity of the Fourier Transform
>
>Let $f,g: \mathcal{D} \subseteq \mathbb{R} \to \mathbb{C}$ be [complex-valued functions of a real variable](./Complex-Valued%20Function%20of%20a%20Real%20Variable.md) and let $\mathcal{F}\{f\}: \mathcal{D}_{\hat{f}} \subseteq \mathbb{R} \to \mathbb{C}$ and $\mathcal{F}\{g\}: \mathcal{D}_{\hat{g}} \subseteq \mathbb{R} \to \mathbb{C}$ be their [Fourier transforms](./Fourier%20Transform%20(Complex-Valued%20Functions%20of%20a%20Real%20Variable).md).
>
>For each $\xi \in \mathcal{D}_{\hat{f}} \cap \mathcal{D}_{\hat{g}}$ and all $\alpha, \beta \in \mathbb{C}$, we have:
>
>$$\mathcal{F}\{\alpha f + \beta g\}(\xi) = \alpha \mathcal{F}\{f\}(\xi) + \beta \mathcal{F}\{g\}(\xi)$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM] Parseval's Theorem
>
>Let $g: \mathbb{R} \to \mathbb{C}$ and $h: \mathbb{R} \to \mathbb{C}$ be [complex-valued functions of a real variable](./Complex-Valued%20Function%20of%20a%20Real%20Variable.md) with [frequency Fourier Transforms](./Fourier%20Transform%20(Complex-Valued%20Functions%20of%20a%20Real%20Variable).md) $\hat{h}: \mathbb{R} \to \mathbb{C}$ and $\hat{g}: \mathbb{R} \to \mathbb{C}$.
>
>If the [integrals](./Lebesgue%20Integrals%20(Complex-Valued%20Functions%20of%20a%20Real%20Variable).md) $\int_{\mathbb{R}} g(t) \overline{h(t)}\,\mathrm{d}t$ and $\int_{\mathbb{R}} \hat{g}(f) \overline{\hat{h}(f)}\,\mathrm{d}f$ exist, then they are equal:
>
>$$\int_{\mathbb{R}} g(t) \overline{h(t)}\,\mathrm{d}t = \int_{\mathbb{R}} \hat{g}(f) \overline{\hat{h}(f)}\,\mathrm{d}f$$
>
>>[!PROOF]-
>>
>>TODO
>>
>