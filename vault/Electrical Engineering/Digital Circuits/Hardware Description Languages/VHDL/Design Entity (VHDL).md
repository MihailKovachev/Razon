---
tags:
    - electrical-engineering
---

# Design Entity (VHDL)

A **design entity** in [VHDL](./VHDL.md) is a description of the external interface of a [digital circuit](../../Digital%20Circuits.md), specifically its inputs and outputs.

>[!EXAMPLE]- Example: 2-to-1 Multiplexer
>
>```vhdl
>entity Mux2to1 is
>    port (
>        a, b : in std_logic;
>        s : in std_logic;
>        y : out std_logic;
>    );
>end entity Mux2to1;
>```
>