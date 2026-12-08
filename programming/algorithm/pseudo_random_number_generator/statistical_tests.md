---
title: Statistical Tests
---

## Statistical Tests


## Knuth test family

- $U_{i} \in [0, 1]$,
    - $i \in \mathbb{N}$
    - random sequence
- $Y_{i} \in \{0, \ldots, d-1\}$

$$
    Y_{i}
    :=
    \lfloor d U_{i} \rfloor 
$$


### Chi-square test

### Kolmogorov-Sminov test

### Equidistribution test

### Serial test

### Gap test
- $0 \le \alpha < \beta < 1$,
- $p := \beta - \alpha$,

For a sequence $\langle U_{n} \rangle$, a Gap of consequctive sequence starting from $j$ is $r \in \mathbb{N}$

$$
\begin{eqnarray}
    i = 0, \ldots, r,
    \
    & &
        U_{j + i}
        \notin
        [\alpha, \beta)
        .
    \\
    & &
        U_{j + r}
        \in 
        [\alpha, \beta)
    .
\end{eqnarray}
$$

Let $G$ be a random variable of such gap.

$$
    P(G = r)
    =
    (1 - p)^{r} p
$$

### Poker test/Partition test

### Coupon collector's test

### Permutation test

### Run test

### Maximum-of-t test

### Collision test

### Tests on subsequence


## Reference

