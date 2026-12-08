---
title: TF-IDF
---

## TF-IDF
Term Frequency and Inverse Docment Frequency.


## Symbols
* $D$,
    * a set of documents
* $d \in D$
    * document
* $N := |D|$,
    * the number of documents
* $t$
    * term
* $f_{t,d}$
    * raw count of term $t$ in document $d$
* $$\sum_{t \in d} f_{t, d}$$,
    * cout of all terms in given document $d$

## Term Frequency

$$
\mathrm{tf}(t, d)
:=
\frac{
    f_{t, d}
}{
    \sum_{t^{\prime} \in d} f_{t^{\prime}, d}
}z
.
$$

<div class="end-of-statement" style="text-align: right">■</div>

## Inverse Term Frequency

$$
    n_{t}
    :=
    |
    \{
        d \in D
        \mid
        t \in d
    \}
$$

is the number of documents containing term $t$.


$$
\mathrm{idf}(t, D)
:=
\log
\frac{
    N
}{
    n_{t}
}
.
$$

<div class="end-of-statement" style="text-align: right">■</div>

## Reference
- https://en.wikipedia.org/wiki/Tf%E2%80%93idf
