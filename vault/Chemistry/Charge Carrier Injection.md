---
tags:
    - chemistry
    - physics
---

# Charge Carrier Injection

**Charge carrier injection** is the process of introducing 

>[!NOTATION]
>
>In the context of [charge carrier injection](./Charge%20Carrier%20Injection.md), the [charge carrier concentrations](./Semiconductor%20Doping.md) in equilibrium (i.e. without [injection](./Charge%20Carrier%20Injection.md)) are usually denoted with a $0$-subscript $p_0$ and $n_0$. The excess [charge carrier concentrations](./Semiconductor%20Doping.md) are denoted as $\delta p$ and $\delta n$.
>

## Minority Carrier Injection

**Minority carrier injection** is the process of introducing [minority charge carriers](./Semiconductor%20Doping.md) into a [doped](./Semiconductor%20Doping.md) [semiconductor](./Semiconductors.md) (introducing [electrons](TODO) into a [P-type](./P-Type%20Semiconductors.md) [semiconductor](./Semiconductors.md) or [holes](TODO) into an [N-type](./P-Type%20Semiconductors.md) [semiconductor](./Semiconductors.md)). Depending on the excess [minority carrier concentration](./Semiconductor%20Doping.md) introduced, [minority carrier injection](#Minority%20Carrier%20Injection) is split into two type:

- In **low-level** [minority carrier injection](#Minority%20Carrier%20Injection), the excess [minority carrier density](./Semiconductor%20Doping.md) is much smaller than the [equilibrium majority carrier density](./Semiconductor%20Doping.md) ($\delta n \ll p_0$ for [P-type semiconductors](./P-Type%20Semiconductors.md) and $\delta p \ll n_0$ for [N-type semiconductors](./P-Type%20Semiconductors.md)).
- In **high-level** [minority carrier injection](#Minority%20Carrier%20Injection), the excess [minority carrier density](./Semiconductor%20Doping.md) is comparable to or greater than the [equilibrium majority carrier density](./Semiconductor%20Doping.md) ($\delta n \gtrsim p_0$ for [P-type semiconductors](./P-Type%20Semiconductors.md) and $\delta p \gtrsim n_0$ for [N-type semiconductors](./P-Type%20Semiconductors.md)). 

When a [minority charge carrier](./Semiconductors.md) is injected into a [semiconductor](./Semiconductors.md), it introduces a local disturbance in the net [electric charge density](../Physics/Classical%20Electromagnetism/Electric%20Charge.md) $\rho$. This in turn causes a local [electric field](../Physics/Classical%20Electromagnetism/Electric%20Fields.md) according to [Gauss's Law](../Physics/Classical%20Electromagnetism/Gauss's%20Law.md) ($\nabla \cdot \boldsymbol{E} = \frac{\rho}{\varepsilon}$). The surrounding [majority charge carriers](./Semiconductors.md) are attracted to the [minority charge carrier](./Semiconductors.md) via this [electric field](../Physics/Classical%20Electromagnetism/Electric%20Fields.md). As they move towards the [minority charge carrier](./Semiconductors.md), they form a cloud around it which neutralizes the local disturbance in the [electric charge density](../Physics/Classical%20Electromagnetism/Electric%20Charge.md). This process is known as **dielectric relaxation** and is characterized by the **dielectric relaxation time**.

>[!DEFINITION] Definition: Dielectric Relaxation Time
>
>The **dielectric relaxation time** $\tau_d$ is the ratio of the [semiconductor](./Semiconductors.md)'s [absolute electric permittivity](../Physics/Classical%20Electromagnetism/Electric%20Permittivity.md) $\varepsilon$ to its [electrical conductivity](./Electrical%20Conductivity.md) $\sigma$:
>
>$$\tau_d \overset{\text{def}}{=} \frac{\varepsilon}{\sigma}$$
>

The [dielectric relaxation time](#Minority%20Carrier%20Injection) $\tau_d$ quantifies the timescale at which [dielectric relaxation](#Minority%20Carrier%20Injection) occurs. It is typically on the order of just a few picoseconds which means that [dielectric relaxation](#Minority%20Carrier%20Injection) happens extremely fast.

Once a [minority charge carrier](./Charge%20Carriers.md) is injected, it can recombine with a [majority charge carrier](./Charge%20Carriers.md). We are interested in the time it takes for this to happen as well as the distance the [minority charge carrier](./Semiconductors.md) travels before that.

>[!DEFINITION] Definition: Minority Carrier Lifetime
>
>The **minority carrier lifetime** is the [expectation value](../Mathematics/Probability%20Theory/Random%20Variables/Expectation%20Value.md) of how long an injected [minority charge carrier](./Charge%20Carriers.md) survives before [recombining](./Semiconductors.md) with a [majority charge carrier](./Charge%20Carriers.md).
>
>>[!NOTATION]
>>
>>Denoted by $\tau_p$ when the [minority charge carrier](./Charge%20Carriers.md) is a [hole](TODO) and $\tau_n$ when it is an [electron](TODO).
>>
>

>[!DEFINITION] Definition: Diffusion Length
>
>The **diffusion length** is the [expectation value](../Mathematics/Probability%20Theory/Random%20Variables/Expectation%20Value.md) of the distance traveled by an injected [minority charge carrier](./Charge%20Carriers.md) before [recombining](./Semiconductors.md) with a [majority charge carrier](./Charge%20Carriers.md).
>
>>[!NOTATION]
>>
>>Denoted by $L_p$ when the [minority charge carrier](./Charge%20Carriers.md) is a [hole](TODO) and $L_n$ when it is an [electron](TODO).
>>
>

The [minority carrier lifetime](#Minority%20Carrier%20Injection) is determined by how fast [recombination](./Semiconductors.md) occurs. This is quantified by the **net recombination rate** $U$ which is the difference between the total [recombination rate](./Semiconductors.md) $R$ and the [thermal equilibrium generation rate](./Semiconductors.md) $G_0$: 

$$U = R - G_0$$

Specifically, the [minority carrier lifetime](#Minority%20Carrier%20Injection) is the following:

$$\tau_p = \frac{\delta p}{U} \qquad \tau_n = \frac{\delta n}{U}$$

The [diffusion length](#Minority%20Carrier%20Injection) depends on the [diffusion coefficient](../Physics/Classical%20Electromagnetism/Diffusion%20Current.md) and the [minority carrier lifetime](#Minority%20Carrier%20Injection):

$$L_p = \sqrt{D_p \cdot \tau_p} \qquad L_n = \sqrt{D_n \cdot \tau_n}$$

>[!THEOREM] Theorem: Density Decay
>
>Once [minority carrier injection](#Minority%20Carrier%20Injection) stops, the [excess minority carrier density](#Minority%20Carrier%20Injection) decays exponentially:
>
>$$\begin{aligned}\delta p(x) & = \delta p(0) \cdot \mathrm{e}^{-\frac{t}{\tau_p}} \\ \delta n(x) & = \delta n(0) \cdot \mathrm{e}^{-\frac{t}{\tau_n}}\end{aligned}$$
>
>![Minority_Carrier_Injection_Time_Decay](./res/Minority_Carrier_Injection_Time_Decay.svg)
>
>>[!PROOF]-
>>
>>TODO
>>
>

>[!THEOREM] Theorem: Spatial Profile of Minority Carrier Density under Continuous Injection
>
>$$\begin{aligned}\delta p(x) & = \delta p(0) \cdot \mathrm{e}^{-\frac{x}{L_p}} \\ \delta n(x) & = \delta n(0) \cdot \mathrm{e}^{-\frac{x}{L_n}}\end{aligned}$$
>
>![Minority_Carrier_Continuous_Injection_Densities](./res/Minority_Carrier_Continuous_Injection_Densities.svg)
>
>>[!PROOF]-
>>
>>
>>
>