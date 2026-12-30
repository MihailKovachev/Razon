---
tags:
    - digital-circuits
    - electrical-engineering
---

# Programmable Logic Element (PLE)

A **programmable logic element** (**PLE**) is a [programmable logic device](./Programmable%20Logic%20Device%20(PLD).md) which computes a [Boolean function](../../../Mathematics/Algebra/Boolean%20Algebra/Boolean%20Functions.md) $f(x_{m-1}, \dotsc, x_0) = (y_{n-1}, \dotsc, y_0)$ using a [canonical two-level logic representation](../Logic%20Gates/Two-Level%20Logic.md) where the first level is manufactured to be immutable, while the second level is made programmable.

The textbook example is a [PLE](./Programmable%20Logic%20Element%20(PLE).md) where the first stage uses a fixed layer of [NOT gates](../Logic%20Gates/Inverters.md) and [AND gates](../Logic%20Gates/AND%20Gates.md) to generate all possible [minterms](../../../Mathematics/Algebra/Boolean%20Algebra/Minterm.md) from the [PLE](./Programmable%20Logic%20Element%20(PLE).md)'s inputs. The second stage consists of a layer of [OR gates](../Logic%20Gates/OR%20Gates.md) whose inputs are programmable. By programming which inputs of the [OR gates](../Logic%20Gates/OR%20Gates.md) connect to which outputs from the first stage, one can generate any [full disjunctive normal form](../../../Mathematics/Algebra/Boolean%20Algebra/Disjunctive%20Normal%20Form.md) and thus any [Boolean function](../../../Mathematics/Algebra/Boolean%20Algebra/Boolean%20Functions.md).

![Programmable_Logic_Element](./res/Programmable_Logic_Element.svg)

In practice, the [canonical two-level logic representation](../Logic%20Gates/Two-Level%20Logic.md) which is actually used is either [NAND-NAND](../Logic%20Gates/Two-Level%20Logic.md) or [NOR-NOR](../Logic%20Gates/Two-Level%20Logic.md), since [CMOS](../Complementary%20Metal-Oxide-Semiconductor%20(CMOS).md) is the most common manufacturing technology and it is naturally inverting.

Depending on the manufacturing process, the second layer may be programmable only once or multiple times.

The primary advantage of [programmable logic elements](./Programmable%20Logic%20Element%20(PLE).md) is their simplicity and the low technological requirements for their manufacturing. The main disadvantage is that constructing all possible terms in the first stage requires many unnecessary [logic gates](../Logic%20Gates/Logic%20Gates.md). The total number of [logic gates](../Logic%20Gates/Logic%20Gates.md) and the necessary surface area grow exponentially with the number of inpurs.


