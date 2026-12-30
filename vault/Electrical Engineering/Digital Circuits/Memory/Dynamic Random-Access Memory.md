---
tags:
    - digital-circuits
    - electrical-engineering
---

# Dynamic Random-Access Memory

**Dynamic random-access memory** (**DRAM**) is a form of [volatile](./Memory.md) [memory](./Memory.md).

Its physical structure is rather simple and requires little surface area. As such its total storage capacity is on the order of tens to hundreds of gigabytes for a relatively cheap price and makes it the go-to for memory in PCs, servers, smartphones, etc. Its primary disadvantage is that it is not as fast as [SRAM](./Static%20Random-Access%20Memory.md) because it relies on [capacitive](../../Network%20Analysis/One-Ports/Capacitive%20One-Ports.md) processes.

## 1T1C Cell

A **1T1C cell** is one commob implementation of a [DRAM cell](#Dynamic%20Random-Access%20Memory):

![1T1C_Cell](./res/1T1C_Cell.svg)

It stores information using a single [NMOS](../../Transistors/Enhancement-Mode%20Metal-Oxide-Semiconductor%20Field-Effect%20Transistor.md) and a [capacitor](../../Capacitors.md). 