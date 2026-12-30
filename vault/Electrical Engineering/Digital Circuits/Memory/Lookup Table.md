---
tags:
    - digital-circuits
    - electrical-engineering
---

# Lookup Table

 A **lookup table** is a [digital circuit](../Digital%20Circuits.md) which implements a [Boolean function](../../../Mathematics/Algebra/Boolean%20Algebra/Boolean%20Functions.md) $f: \{0,1\}^m \to \{0,1\}^n$ by storing its entire [truth table](../../../Mathematics/Algebra/Boolean%20Algebra/Truth%20Tables.md) in a block of [memory](./Memory.md).
 
 Each bit of the [address](./Memory.md) represents one of the $m$ inputs and so the and each bit of a [memory word](./Memory.md) represents one of the $n$ outputs. The idea is to fill the [memory](./Memory.md) in such a way that reading from a specific [address](./Memory.md) directly yields the outputs of the [Boolean function](../../../Mathematics/Algebra/Boolean%20Algebra/Boolean%20Functions.md) for the corresponding input configuration.
 