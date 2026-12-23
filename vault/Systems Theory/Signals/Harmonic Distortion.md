---
tags:
    - signal-theory
---

# Harmonic Distortion

**Harmonic distortion** is a measure of how much [overtones](./Fourier%20Series%20(Signal%20Theory).md) are present in a [periodic](./Periodicity%20(Signal%20Theory).md) [continuous-time signal](./Continuous-Time%20Signals.md).

## Total Harmonic Distortion

>[!DEFINITION] Definition: Total Harmonic Distortion
>
>Let $S(t)$ be a [continuous-time signal](./Continuous-Time%20Signals.md) with an [amplitude-phase Fourier series](./Fourier%20Series%20(Signal%20Theory).md).
>
>The **total harmonic distortion** of $S(t)$ is the ratio of the [RMS value](./Root-Mean-Square%20Value.md) of its [overtones](./Fourier%20Series%20(Signal%20Theory).md) to the [RMS value](./Root-Mean-Square%20Value.md) of its total [AC component](./DC-AC%20Decomposition.md):
>
>$$\frac{S_{\text{overtones, RMS}}}{S_{\text{AC, RMS}}}$$
>
>>[!NOTATION]
>>
>>$$\text{THD}_R$$
>>
>

>[!THEOREM] Theorem: $\text{THD}_R$ via Sums
>
>Let $S(t)$ be a [continuous-time signal](./Continuous-Time%20Signals.md) with an [amplitude-phase Fourier series](./Fourier%20Series%20(Signal%20Theory).md).
>
>The [total harmonic distortion](./Harmonic%20Distortion.md) $\text{THD}_R$ can be expressed using the [RMS values](./Root-Mean-Square%20Value.md) $S_{1, \text{RMS}}, S_{2, \text{RMS}}, \dotsc$ as follows:
>
>$$\text{THD}_R = \frac{\sqrt{\displaystyle \sum_{n=2}^{\infty} S_{n, \text{RMS}}^2}}{\sqrt{\displaystyle \sum_{n=1}^{\infty} S_{n, \text{RMS}}^2}}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM] Theorem: $\text{THD}_R$ via RMS Values and DC Component
>
>Let $S(t)$ be a [continuous-time signal](./Continuous-Time%20Signals.md) with an [amplitude-phase Fourier series](./Fourier%20Series%20(Signal%20Theory).md).
>
>The [total harmonic distortion](./Harmonic%20Distortion.md) $\text{THD}_R$ can be expressed using the [RMS value](./Root-Mean-Square%20Value.md) of $S(t)$ and its [fundamental](./Fourier%20Series%20(Signal%20Theory).md) as well its [DC component](./DC-AC%20Decomposition.md) as follows:
>
>$$\text{THD}_R = \sqrt{\frac{S_{\text{RMS}}^2 - S_{\text{DC}}^2 - S_{1, \text{RMS}}^2}{S_{\text{RMS}}^2 - S_{\text{DC}}^2}}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

## Individual Harmonic Distortion

>[!DEFINITION] Definition: Individual Harmonic Distortion
>
>Let $S(t)$ be a [continuous-time signal](./Continuous-Time%20Signals.md) with an [amplitude-phase Fourier series](./Fourier%20Series%20(Signal%20Theory).md).
>
>The **individual harmonic distortion** of the $k$-th harmonic is the ratio of its [RMS value](./Root-Mean-Square%20Value.md) to the [RMS value](./Root-Mean-Square%20Value.md) of the entire [AC component](./DC-AC%20Decomposition.md) of $S(t)$:
>
>$$\frac{S_{k,\text{RMS}}}{S_{\text{AC, RMS}}}$$
>
>>[!NOTATION]
>>
>>$$\text{THD}_{R,k}$$
>>
>
