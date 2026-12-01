---
tags:
    - analog-circuits
    - electrical-engineering
---

# Logarithmic Amplifiers

## Op-Amp Diode Logarithmic Amplifier

A [log amplifier](#Log%20Amplifiers) can be implemented using an [operational amplifier](./Amplifiers/Operational%20Amplifiers.md) in [negative feedback](./Amplifiers/Operational%20Amplifiers.md#Negative%20Feedback) together with a [P-N diode](../Diodes/P-N%20Diodes.md) and a [resistor](./Resistors.md).

![Op_Amp_Diode_Log_Amplifier](./res/Op_Amp_Diode_Log_Amplifier.svg)

Each configuration should only be used when the input [voltage](../../Physics/Voltage.md) $v_{\text{in}}$ has a specific polarity. Specifically, the [cathode](../Diodes/P-N%20Diodes.md) should be connected to the output of the [operational amplifier](./Amplifiers/Operational%20Amplifiers.md) when $v_{\text{in}} \gt 0$ and to the [inverting input](./Amplifiers/Operational%20Amplifiers.md) when $v_{\text{in}} \lt 0$. If the circuit is driven with the wrong input polarity, the [diode](../Diodes/P-N%20Diodes.md) blocks [current](../Current.md) and breaks the [negative feedback](./Amplifiers/Operational%20Amplifiers.md#Negative%20Feedback), quickly bringing the [op-amp](./Amplifiers/Operational%20Amplifiers.md) into saturation. In most cases, most [diodes](../Diodes/P-N%20Diodes.md) will physically survive a typical $\pm 15\,\mathrm{V}$ [saturation voltage](./Amplifiers/Operational%20Amplifiers.md), but the circuit will no longer function as intended.

>[!THEOREM] Theorem:
>
>$$v_{\text{out}}(t) \approx \begin{cases} -n V_{\text{T}} \ln \frac{v_{\text{in}}(t)}{R I_{\text{S}}} & \text{(Cathode at Output)}\\ +n V_{\text{T}} \ln \frac{|v_{\text{in}}(t)|}{R I_{\text{S}}} & \text{(Anode at Output)} \end{cases}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

The output is inverted due to the [negative feedback](./Amplifiers/Operational%20Amplifiers.md#Negative%20Feedback). 

## Op-Amp Transistor Logarithmic Amplifier

A [log amplifier](#Log%20Amplifiers) can be implemented using an [operational amplifier](./Amplifiers/Operational%20Amplifiers.md) in [negative feedback](./Amplifiers/Operational%20Amplifiers.md#Negative%20Feedback) together with a [bipolar junction transistor](../Transistors/Bipolar%20Junction%20Transistors.md) and a [resistor](./Resistors.md).

![Op_Amp_Transdiode_Log_Amplifier](./res/Op_Amp_Transdiode_Log_Amplifier.svg)

Each configuration should only be used when the input [voltage](../../Physics/Voltage.md) $v_{\text{in}}$ has a specific polarity: $v_{\text{in}} \gt 0$ for [NPN](../Transistors/Bipolar%20Junction%20Transistors.md) and $v_{\text{in}} \lt 0$ for [PNP](../Transistors/Bipolar%20Junction%20Transistors.md). If the circuit is driven with the wrong input polarity, the [diode](../Diodes/P-N%20Diodes.md) blocks [current](../Current.md) and breaks the [negative feedback](./Amplifiers/Operational%20Amplifiers.md#Negative%20Feedback), quickly bringing the [op-amp](./Amplifiers/Operational%20Amplifiers.md) into saturation. The [breakdown voltage](../../Chemistry/P-N%20Junctions.md) of the [base-emitter junction](../Transistors/Bipolar%20Junction%20Transistors.md) is typically only a few volts and so the [BJT](../Transistors/Bipolar%20Junction%20Transistors.md) will likely enter breakdown and be either physically degraded or destroyed.

>[!THEOREM] Theorem:
>
>$$v_{\text{out}}(t) \approx \begin{cases} - V_{\text{T}} \ln \frac{v_{\text{in}}(t)}{R I_{\text{S}}} & \text{(NPN)}\\ + V_{\text{T}} \ln \frac{|v_{\text{in}}(t)|}{R I_{\text{S}}} & \text{(PNP)} \end{cases}$$
>
>>[!PROOF]-
>>
>>TODO
>>
>

The output is inverted due to the [negative feedback](./Amplifiers/Operational%20Amplifiers.md#Negative%20Feedback). 