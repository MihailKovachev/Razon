---
tags:
    - signal-theory
---

# Laplace Transform (Signal Theory)

The [Fourier transform](./Frequency%20Domain%20Analysis/Fourier%20Transform%20(Signal%20Theory).md) fails to exist for many [continuous-time signals](./Continuous-Time%20Signals.md) $S(t)$ because they do not decay towards zero quickly enough for $t\to -\infty$ or $t \to \infty$. To analyze such [signals](./Continuous-Time%20Signals.md), we try to find another [signal](./Continuous-Time%20Signals.md) with $\mathrm{e}^{-\sigma t}$ for some $\sigma \in \mathbb{R}$ such that the product $S(t) \cdot \mathrm{e}^{-\sigma t}$ does have a valid [Fourier transform](./Frequency%20Domain%20Analysis/Fourier%20Transform%20(Signal%20Theory).md) which we can analyze. 

>[!DEFINITION] Definition: Laplace Transform (Signal Theory)
>
>The **Laplace transform** of a
>
>$$\mathcal{L}\{S\}(s) \overset{\text{def}}{=} \int_0^{\infty} S(t)\mathrm{e}^{-st}\,\mathrm{d}t$$
>