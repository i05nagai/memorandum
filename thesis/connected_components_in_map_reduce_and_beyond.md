---
title: Connected Components in MapReduce and Beyond
---

## Connected Components in MapReduce and Beyond

* $\Gamma(v) := \{w \mid (v, w) \in E\}$,
    * neighbor of $v$
* $\Gamma^{+}(v) := \Gamma(v) \cup \{v\}$,
    * neighbor of $v$ and $v$ itself
* $l_{v}$
    * label $v$

## large-star operation

Map

Emit $\langle u; v\rangle$ and $\langle v; u\rangle$

Reduce

* $m := \argmin_{v \in \Gamma^{+}(u)} l_{v}$
* Emit $\langle v; m \rangle$ for all $v$ where $l_{v} > l_{u}$.

## small-star operation

Map

* if $l_{v} \le l_{u}$ then emit $\langle u; v\rangle$
* else emit $\langle v; u\rangle$

Reduce

* $m := \arg\min_{v \in N \cup \{u\} l_{v}$
* Emit $\langle v; m \rangle$ for all $v \in N$.

## Two-Phase algorithm

### Algorithm

Input

* Edges $(u, v)$ as a key value pair $\langle u; v \rangle$

Step (1) Repeat large-star operation Until Convergence

Step (2) Small-star operation

Step (3) If not converged, go to Step(1)

<div class="end-of-statement" style="text-align: right">■</div>

## Alternating algorithm

### Algorithm

Input

* Edges $(u, v)$ as a key value pair $\langle u; v \rangle$

Step (1) large-star operation
Step (2) small-star operation
Step (3) If not converged, go to Step(1)

<div class="end-of-statement" style="text-align: right">■</div>



## Reference
- https://dl.acm.org/doi/pdf/10.1145/2670979.2670997
