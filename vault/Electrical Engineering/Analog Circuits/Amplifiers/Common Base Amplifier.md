---
tags:
    - analog-circuits
    - electrical-engineering
---

# Common Base Amplifier

A **common base amplifier** is 

![Common_Base_Amplifier](./res/Common_Base_Amplifier.svg)

![CBE_AC](./res/CBE_AC.svg)

>[!THEOREM] Theorem:
>
>![CBE_AC_R2](./res/CBE_AC_R2.svg)
>
>$$R_{\text{in}} = (\beta r_{\text{m}}) \parallel \left( \frac{r_{\text{CE}} + R_2}{1 + g_{\text{m}} r_{\text{CE}}} \right) = \frac{\beta r_{\text{m}} (r_{\text{CE}} + R_2)}{\beta r_{\text{m}} (1 + g_{\text{m}} r_{\text{CE}}) + r_{\text{CE}} + R_2}$$
>
>>[!TIP]
>>
>>For $R_2 \ll r_{\text{CE}}$:
>>
>>$$r_{\text{in}} \approx r_{\text{m}}$$
>>
>>For $R_2 \to \infty$:
>>
>>$$r_{\text{in}} \approx \beta r_{\text{m}}$$
>>
>
>$$A_{v} = \frac{1 + g_{\text{m}} r_{\text{CE}}}{1+\frac{r_{\text{CE}}}{R_2}}$$
>
>>[!TIP]
>>
>>Since $g_\text{m} r_{\text{CE}} \gg 1$:
>>
>>$$A_v \approx g_{\text{m}} (r_{\text{CE}} \parallel R_2)$$
>>
>>For $R_2 \ll r_{\text{CE}}$:
>>
>>$$A_v \approx g_{\text{m}} R_2$$
>>
>
>$$A_{i} = -\frac{\beta r_{\text{m}} (1 + g_{\text{m}} r_{\text{CE}})}{\beta r_{\text{m}} (1 + g_{\text{m}} r_{\text{CE}}) + r_{\text{CE}} + R_2}$$
>
>>[!TIP]
>>
>>Since $g_{\text{m}} r_{\text{CE}} \gg 1$
>>
>>$$A_i \approx -\frac{\beta}{\beta + \frac{R_2}{r_{\text{CE}}}}$$
>>
>>For $R_2 \ll r_{\text{CE}}$:
>>
>>$$A_i \approx -1$$
>>
>
>>[!PROOF]-
>>
>>The load $R_2$ imposes the following condition for $i_2$:
>>
>>$$i_2 = -\frac{v_2}{R_2}$$
>>
>>By applying a fixed test voltage to port 1, we can fix $i_b$:
>>
>>TODO image
>>
>>$$i_b = -\frac{v_1}{\beta r_{\text{m}}}$$
>>
>>We move from back to front. Apply [KCL](TODO) at the collector node:
>>
>>$$i_2 = \beta i_b + i_{r_{\text{CE}}}$$
>>
>>$$-\frac{v_2}{R_2} = -\frac{v_1}{r_{\text{m}}} + \frac{1}{r_{\text{CE}}}(v_2 - v_1)$$
>>
>>We move the $v_2$ terms on one side and the $v_1$ terms to the other:
>>
>>$$v_2 \left( \frac{1}{r_{\text{CE}}} + \frac{1}{R_2} \right) = v_1 \left(\frac{1}{r_{\text{m}}} + \frac{1}{r_{\text{CE}}}\right)$$
>>
>>This immediately allows us to determine $A_v$:
>>
>>$$\begin{aligned}A_v = \frac{v_2}{v_1} & = \left(\frac{1}{r_{\text{m}}} + \frac{1}{r_{\text{CE}}}\right)\frac{1}{\frac{1}{r_{\text{CE}}} + \frac{1}{R_2}} \\ & = \frac{r_{\text{m}}+r_{\text{CE}}}{r_{\text{m}} r_{\text{CE}}} \cdot \frac{r_{\text{CE}} R_2}{r_{\text{CE}}+R_2} \\ & = \frac{r_{\text{m}}+r_{\text{CE}}}{r_{\text{m}}} \cdot \frac{R_2}{r_{\text{CE}} + R_2} \\ & = (1+ g_{\text{m}}r_{\text{CE}}) \frac{R_2}{r_{\text{CE}} + R_2} \\ & = \frac{1+ g_{\text{m}}r_{\text{CE}}}{1+\frac{r_{\text{CE}}}{R_2}}\end{aligned}$$
>>
>>We now write $v_2$ in terms of $v_1$ directly:
>>
>>$$v_2 = \frac{\frac{1}{r_{\text{CE}}} + \frac{1}{r_{\text{m}}}}{\frac{1}{R_2} + \frac{1}{R_{\text{CE}}}} v_1 = \frac{R_2(r_{\text{CE}}+r_{\text{m}})}{r_{\text{m}}(r_{\text{CE}}+R_2)}v_1$$
>>
>>We now keep moving backwards by applying [Kirchhoff's current law](../../Network%20Analysis/Kirchhoff's%20Current%20Law.md) at the emitter node:
>>
>>$$\begin{aligned}i_1 & = -i_b - i_2 \\ & = \frac{v_1}{\beta r_{\text{m}}} + \frac{v_2}{R_2} \\ & = \frac{v_1}{\beta r_{\text{m}}} + \frac{1}{R_2} \frac{R_2(r_{\text{CE}}+r_{\text{m}})}{r_{\text{m}}(r_{\text{CE}}+R_2)}v_1 \\ & = \left(\frac{1}{\beta r_{\text{m}}} + \frac{r_{\text{CE}}+r_{\text{m}}}{r_{\text{m}}(r_{\text{CE}}+R_2)}\right)v_1\end{aligned}$$
>>
>>We can now find $R_{\text{in}}$:
>>
>>$$\begin{aligned}R_2 & = \frac{v_1}{i_1} \\ & = \frac{1}{\frac{1}{\beta r_{\text{m}}} + \frac{r_{\text{CE}}+r_{\text{m}}}{r_{\text{m}}(r_{\text{CE}}+R_2)}} \\ & = (\beta r_{\text{m}}) \parallel \left( \frac{r_{\text{CE}} + R_2}{1 + g_{\text{m}} r_{\text{CE}}} \right)\end{aligned}$$
>>
>>By knowing $A_v$ and $R_{\text{in}}$, we can easily find $A_i$:
>>
>>$$\begin{aligned}A_i & = \frac{i_2}{i_1} \\ & = \frac{\frac{-v_2}{R_2}}{\frac{v_1}{R_{\text{in}}}} \\ & = -\frac{v_2}{v_1} \frac{R_{\text{in}}}{R_2}\end{aligned}$$
>>
>>To find $R_{\text{out}}$
>>
>

>[!THEOREM] Theorem:
>
>![CBE_AC_R1](./res/CBE_AC_R1.svg)
>
>$$R_{\text{out}} = r_{\text{CE}} + ((\beta r_{\text{m}}) || R_1) (1 + g_{\text{m}} r_{\text{CE}})$$
>
>>[!TIP]
>>
>>For $R_1 \ll \beta r_{\text{m}}$:
>>
>>$$R_{\text{out}} \approx r_{\text{CE}}\left( 1 + \frac{R_1}{r_{\text{m}}} \right)$$
>>
>
>>[!PROOF]-
>>
>>TODO
>>
>