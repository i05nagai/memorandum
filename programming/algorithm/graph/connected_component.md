---
title: Connected Component
---

## Connected Component


## Distributed Algorithm
https://dl.acm.org/doi/pdf/10.1145/2670979.2670997

* $G := (V, E)$
    * graph
* $\Gamma(v)$
    * neighbar nodes of graph
* $\Gamma(v)^{+}$
    * neighbar nodes of graph and $v$ itself.
* $\el_{v} \in \mathbb{R}$
    * real number label


$$
    m(u)
    :=
    \argmin_{v \in \Gamma^{+}(u)} \el_{v}
    .
$$

Small star neighbor

$$
    N
    :=
    \{
        v \in \Gamma(v)
        \mid
        \el_{v} \le \el_{u}
    \}
    ,
$$

Large star neighbor

$$
    N
    :=
    \{
        v \in \Gamma(v)
        \mid
        \el_{v} > \el_{u}
    \}
    ,
$$

## Reference

