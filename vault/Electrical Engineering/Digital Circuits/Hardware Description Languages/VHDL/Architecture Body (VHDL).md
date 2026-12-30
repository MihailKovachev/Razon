---
tags:
    - electrical-engineering
---

# Architecture Body (VHDL)

An **architecture body** is a definition of a specific implementation of a [design entity](./Design%20Entity%20(VHDL).md):

<pre>
architecture_body ::=
    <b>architecture</b> identifier <b>of</b> <i>entity</i>_name <b>is</b>
        architecture_declarative_part
    <b>begin</b>
        architecture_statement_part
    <b>end</b> [ <b>architecture</b> ] [ <i>architecture</i>_simple_name ] ;
</pre>

```vhdl
entity Mux2To1 is
    port (
        a, b: in std_logic;
        s: in std_logic;
        y: out std_logic;
    );
end entity Mux2To1;

architecture ExampleArchitecture1 of Mux2To1 is
begin
    y <= a when s = '0' else b;
end architecture ExampleArchitecture1;

architecture ExampleArchitecture2 of Mux2To1 is
begin
    with s select
        y <= a when '0',
            b when others;
end architecture ExampleArchitecture2;

architecture ExampleArchitecture3 of Mux2To1 is
begin
    process (a, b, s)
    begin
        if s = '0' then
            y <= a;
        else
            y <= b;
        end if
    end process;
end architecture ExampleArchitecture3;
```