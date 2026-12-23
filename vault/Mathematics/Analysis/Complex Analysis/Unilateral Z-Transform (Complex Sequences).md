---
tags:
    - complex-analysis
    - analysis
    - mathematics
---

# Unilateral Z-Transform (Complex Sequences)

>[!DEFINITION] Definition: Unilateral Z-Transform (Complex Sequences)
>
>The **unilateral Z-transform** of a [complex sequence](./Complex%20Sequences.md) $(x_n)_{n \in \mathbb{N}_{0}}$ is the [complex function](./Complex%20Functions/Complex%20Functions.md) $X: \mathcal{D}_X \to \mathbb{C}$ defined using the following [series](./Complex%20Series.md):
>
>$$X(z) \overset{\text{def}}{=} \sum_{n = 0}^{\infty} x_n z^{-n}$$
>
>>[!NOTATION]
>>
>>$$\mathcal{Z}\{x_n\}(z) \qquad \mathcal{Z}\{x\}(z) \qquad \mathcal{Z}\{x[n]\}(z)$$
>>
>

The [domain](../Functions/Functions.md) $\mathcal{D}_X$ of the [unilateral Z-transform](./Unilateral%20Z-Transform%20(Complex%20Sequences).md) is the [region of convergence](./Complex%20Series.md) of the [series](./Complex%20Series.md) $\sum_{n = 0}^{\infty} x_n z^{-n}$.

>[!THEOREM] Theorem: Linearity of the Unilateral Z-Transform
>
>Let $(a_n)_{n \in \mathbb{N}_{0}}$ and $(b_n)_{n \in \mathbb{N}_{0}}$ be [complex sequences](./Complex%20Sequences.md) with [unilateral Z-transforms](./Unilateral%20Z-Transform%20(Complex%20Sequences).md) $\mathcal{Z}\{a_n\}: \mathcal{D}_A \subseteq \mathbb{C} \to \mathbb{C}$ and $\mathcal{Z}\{b_n\}: \mathcal{D}_B \subseteq \mathbb{C} \to \mathbb{C}$ and let $\alpha, \beta \in \mathbb{C}$.
>
>The [unilateral Z-transform](./Unilateral%20Z-Transform%20(Complex%20Sequences).md) $\mathcal{Z}\{\alpha a_n + \beta b_n\}(z)$ exists for all $z \in \mathcal{D}_A \cap \mathcal{D}_B$ and is related to the [unilateral Z-transforms](./Unilateral%20Z-Transform%20(Complex%20Sequences).md) of $(a_n)_{n \in \mathbb{N}_0}$ and $(b_n)_{n\in \mathbb{N}_0}$ as follows:
>
>$$\mathcal{Z}\{\alpha a_n + \beta b_n\}(z) = \alpha \mathcal{Z}\{a_n\}(z) + \beta \mathcal{Z}\{b_n\}(z)$$
>
>>[!PROOF]-
>>
>>TODO
>>
>