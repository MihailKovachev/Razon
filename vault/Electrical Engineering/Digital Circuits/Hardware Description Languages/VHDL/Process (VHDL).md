---
tags:
    - electrical-engineering
---

# Process (VHDL)

<pre>process_statement ::=
    [ <i>process</i>_label : ]
        [ <b>postponed</b> ] <b>process</b> [ ( process_sensitivity_list ) ] [ <b>is</b> ]
            process_declarative_part
        <b>begin</b>
            process_statement_part
        <b>end</b> [ <b>postponed</b> ] <b>process</b> [ <i>process</i>_label ] ;
</pre>

```vhdl
architecture ExampleArchitecture of ExampleMux2To1 is
begin
    process (a, b, s)
    begin
        if s = '0' then
            y <= a;
        else
            y <= b;
        end if
    end process;
end architecture ExampleArchitecture;
```
