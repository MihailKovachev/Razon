---
tags:
    - digital-circuits
    - electrical-engineering
---

# D Latch

|$Q$|$Q_{\text{next}}$|$D$|
|:--:|:--:|:--:|
|0|0|0|
|0|1|1|
|1|0|0|
|1|1|1|

|$E$|$D$|$Q$|State|
|:--:|:--:|:--:|:--:|
|0|X|$Q_{\text{old}}$|Track|
|1|X|$D$|Hold|

|$\overline{E}$|$D$|$Q$|State|
|:--:|:--:|:--:|:--:|
|0|X|$D$|Track|
|1|X|$Q_{\text{old}}$|Hold|

