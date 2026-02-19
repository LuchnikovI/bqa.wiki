The quantum annealing is the quantum dynamics followed by measurements. The wave function $\|\psi(T)\rangle$ which is being measured can be computed as follows:

$$\|\psi(T)\rangle = {\rm Texp}\left(-i\int_{0}^{T}H_{\rm qa}(t)dt\right)\|-\rangle$$, where $$\|-\rangle = \bigotimes_{i\in V}\frac{1}{\sqrt{2}}\left(\|0\rangle - \|1\rangle\right), \quad H_{\rm qa}(t) = m(t)H_{\rm mix} + (1 - m(t)) H_{\rm problem},$$ $$H_{\rm mix} = \sum_{i\in V} h_i X_i,\quad H_{\rm problem} = \sum_{(i, j)\in E} J_{ij}Z_iZ_j + \sum_{i\in V} h_i Z_i.$$

The `schedule` field defines $$T$$, piecewise linear $m(t)$ and time discretization. It takes the following form:
```
"schedule" : {
    "total_time" : 20.,       # default is 10.
    "starting_mixing" : 1.,   # default is 1.
    "actions" : ...           # discussed below in details
}
```
where `total_time` is $T$, `starting_mixing` is $m(0)$ and `actions` is the sequence of linear quantum annealing pieces and requests to measure the state or compute density matrices. The example of the `actions` field
