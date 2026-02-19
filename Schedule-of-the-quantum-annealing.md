It specifies the schedule $m(t)$ of quantum annealing which evolves an initial quantum state $\|+\rangle$ as follow:

$${\rm Texp}\left(-i\int_{0}^{T}H_{\rm qa}(t)dt\right)\|+\rangle$$
It takes the following form
```
"schedule" : {
    "total_time" : 20.,       # default is 10.
    "starting_mixing" : 1.,   # default is 1.
    "actions" : ...           # discussed below in details
}
```
Here `total_time` is the total physical time of the simulation, `starting_mixing` is the initial mixing value in the time dependent quantum annealing Hamiltonian: