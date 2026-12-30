---
tags:
    - digital-circuits
    - electrical-engineering
---

# Programmable Logic Array (PLA)

A **programmable logic array** (**PLA**) is a [programmable logic device](./Programmable%20Logic%20Device%20(PLD).md) which computes a [Boolean function](../../../Mathematics/Algebra/Boolean%20Algebra/Boolean%20Functions.md) $f(x_{m-1}, \dotsc, x_0) = (y_{n-1}, \dotsc, y_0)$ using [two-level logic representations](../Logic%20Gates/Two-Level%20Logic.md) in which both stages are programmable.

All inputs are fed into a layer of a fixed layer of [NOT gates](../Logic%20Gates/Inverters.md) and [buffers](../Logic%20Gates/Buffer%20Gate.md) to split them into [negated](../../../Mathematics/Algebra/Boolean%20Algebra/Negation.md) and non-[negated](../../../Mathematics/Algebra/Boolean%20Algebra/Negation.md) lines. A programmable stage of [AND gates](../Logic%20Gates/AND%20Gates.md) then generates chosen [product terms](../../../Mathematics/Algebra/Boolean%20Algebra/Product%20Term.md) and these are fed into a programmable layer of [OR gates](../Logic%20Gates/OR%20Gates.md) which build [disjunctive normal forms](../../../Mathematics/Algebra/Boolean%20Algebra/Disjunctive%20Normal%20Form.md) for the outputs. 

![Programmable_Logic_Array](./res/Programmable_Logic_Array.svg)