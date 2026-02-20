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
where `total_time` is $T$, `starting_mixing` is $m(0)$ and `actions` is the sequence of quantum annealing processes and requests to measure the state or compute density matrices. The example of the `actions` field is given below:
```
"actions" : [
    {
        "weight" : 0.3,
        "steps_number" : 100,
        "final_mixing" : 0.5,
    },
    {
        "weight" : 0.7,
        "steps_number" : 150,
        "final_mixing" : 0.,
    },
    "get_bloch_vectors",
    "measure",
]
```
It contains $4$ actions, first two actions are quantum annealing processes with linear schedule. In particular, first process lasts for `weight`$*T = 0.3T$ time, has `steps_number: 100` discrete time steps and tunes $m(t)$ from $m(0)=$ `starting_mixing: 1.` to $m(0.3 T)=$ `final_mixing: 0.5` linearly. The second process lasts for `weight`$*T = 0.7T$ time, has `steps_number: 150` discrete time steps and tunes $m(t)$ from the `final_mixing` of the previous process, i.e. $m(0.3T) = $`final_mixing: 0.5`, to the `final_mixing` of this process, i.e. $m(T)=$`final_mixing: 0.`. The final two action instructions, `get_bloch_vectors` and `measure`, request Bloch vector computation for each qubit and measurement of each qubit, respectively.