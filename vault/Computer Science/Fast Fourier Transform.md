---
tags:
    - computer-science
    - mathematics
---

# Fast Fourier Transform

The **fast Fourier transform** are a family of algorithms for quickly computing the [discrete Fourier transform](../Mathematics/Analysis/Complex%20Analysis/Discrete%20Fourier%20Transform%20(Complex%20Sequences).md). Suppose we have a [sequence](../Mathematics/Analysis/Complex%20Analysis/Complex%20Sequences.md) $x_0, x_1, \dotsc, x_{N - 1}$ with the [discrete Fourier transform](../Mathematics/Analysis/Complex%20Analysis/Discrete%20Fourier%20Transform%20(Complex%20Sequences).md) $(X_k)_{k \in \mathbb{Z}}$:

$$X_k = \sum_{n=0}^{N-1} x_n \exp\left(-\frac{2\uppi \mathrm{i}kn}{N}\right)$$

## Radix-2 Decimation-in-Time Cooley–Tukey

