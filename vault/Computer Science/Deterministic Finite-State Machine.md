---
tags:
    - computer-science
---

# Deterministic Finite-State Machine

>[!DEFINITION] Definition: Deterministic Finite-State Machine
>
>A **deterministic finite-state machine** is a 5-[tuple](../Mathematics/Set%20Theory/Tuples.md) $(S, \Sigma, s_0, \delta, F)$ consisting of:
>
>    - a [finite](../Mathematics/Set%20Theory/Cardinality.md) non-[empty](TODO) [set](../Mathematics/Set%20Theory/Sets.md) $S$ whose elements are called **states**;
>    - a [finite](../Mathematics/Set%20Theory/Cardinality.md) non-[empty](TODO) [set](../Mathematics/Set%20Theory/Sets.md) $S$ known as the **input alphabet**;
>    - an element $s_0 \in S$ known as the **initial state**;
>    - a [function](../Mathematics/Analysis/Functions/Functions.md) $\delta: S \times \Sigma \to S$ known as the **state-transition function**
>    - a (possibly [empty](TODO)) [subset](../Mathematics/Set%20Theory/Subsets.md) $F \subseteq S$ of **final states**.
>