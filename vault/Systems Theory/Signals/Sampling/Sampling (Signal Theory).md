---
tags:
    - signal-theory
---

# Sampling (Signal Theory)

**Sampling** is the process of converting a [continuous-time signal](../Continuous-Time%20Signals.md) into a [discrete-time signal](../Discrete-Time%20Signal.md) and is essential, since storing [continuous-time signals](../Continuous-Time%20Signals.md) is practically impossible. The process of sampling essentially takes a [continuous-time signal](../Continuous-Time%20Signals.md) $S(t)$ and measures its values $s_k = S(t_k)$ at specific moments in time $t_k$:

![Signal_Sampling](../res/Signal_Sampling.svg)

## Periodic Sampling

Typical [sampling](./Sampling%20(Signal%20Theory).md) is a process which requires enough storage for two separate [sequences](../../../Mathematics/Analysis/Functional%20Analysis/Sequences/Sequences.md): one for the sampling moments $t_k$ and one for the corresponding values $s_k$ of $S(t)$. To save space, [sampling](./Sampling%20(Signal%20Theory).md) is often done periodically: the sampling moments are fixed at a specific, predetermined **sampling period** $T_S$:

![Periodic_Sampling](../res/Periodic_Sampling.svg)