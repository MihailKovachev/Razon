---
tags:
    - computer-science
---

# Deterministic Finite-State Transducer

>[!DEFINITION] Definition: Deterministic Finite-State Transducer
>
>A **deterministic finite-state transducer** is a 6-[tuple](../Mathematics/Set%20Theory/Tuples.md) $(Q, \Sigma, \Gamma, I, F, \delta)$ consisting of:
>
>    - a [finite](../Mathematics/Set%20Theory/Cardinality.md) [set](../Mathematics/Set%20Theory/Sets.md) $Q$ of **states**;
>    - a [finite](../Mathematics/Set%20Theory/Cardinality.md) [set](../Mathematics/Set%20Theory/Sets.md) $\Sigma$ known as the **input alphabet**;
>    - a [finite](../Mathematics/Set%20Theory/Cardinality.md) [set](../Mathematics/Set%20Theory/Sets.md) $\Gamma$ known as the **output alphabet**;
>    - a [subset](../Mathematics/Set%20Theory/Subsets.md) $I \subseteq Q$ of **initial states**;
>    - a a [subset](../Mathematics/Set%20Theory/Subsets.md) $F \subseteq Q$ of **final states**;
>    - a [function](../Mathematics/Analysis/Functions/Functions.md) $\delta: Q  \times \Sigma \to Q$ known as the **state-transition function**;
>