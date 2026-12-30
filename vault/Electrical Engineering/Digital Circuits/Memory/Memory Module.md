---
tags:
    - digital-circuits
    - electrical-engineering
---

# Memory Module

A **memory module** is a constellation of mutliple individual memory chips organized together in a single memory structure. This can be done for many reasons such as to increase the [memory depth](./Addressable%20Memory.md) and / or the [word size](./Addressable%20Memory.md) or simply because it is more affordable than a single memory chip with the desired characteristics.

Combining memory chips with the same [word size](./Addressable%20Memory.md) increases the total [memory depth](./Addressable%20Memory.md) of the [memory module](./Memory%20Module.md), while combining memory chips with the same [memory depth](./Addressable%20Memory.md) increases the [word size](./Addressable%20Memory.md).

>[!TIP] Tip:
>
>If we have identical memory chips with [memory organization](./Addressable%20Memory.md) $\text{available memory depth} \times \text{available word size}$ and we want a [memory module](./Memory%20Module.md) with [memory organization](./Addressable%20Memory.md) $\text{desired memory depth} \times \text{desired word size}$, then the total number of chips necessary is obtained by dividing the [memory depths](./Addressable%20Memory.md) and [word sizes](./Addressable%20Memory.md) respectively, rounding up and multiplying the results:
>
>$$\left\lceil \frac{\text{desired memory depth}}{\text{available memory depth}} \right\rceil \times \left\lceil \frac{\text{desired word size}}{\text{available word size}} \right\rceil$$
>




