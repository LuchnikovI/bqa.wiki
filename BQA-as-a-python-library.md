The BQA library exposes several functions that work with configs. The single most important one is `run_qa` function, which can be imported as follows:

`from bqa import run_qa`

This function accepts a single dictionary (a config) that fully describes the simulation task. Below is an example of how to use it:

```
config = {
    "edges" : {(0, 1) : 1., (1, 2) : -1., (2, 3) : 1., (3, 0) : 0.5},
    "nodes" : {0 : 1., 1 : -1., 2 : 0.5, 3 : -0.5}, # default is {}
    "default_field" : 0.7,                          # default is 0.
    "max_bond_dim" : 8,                             # default is 4
    "bp_eps" : 1e-8,                                # default is 1e-6
    "pinv_eps" : 1e-8,                              # default is 1e-6
    "max_bp_iters_number" : 150,                    # default is 100
    "measurement_threshold" : 0.99,                 # default 0.95
    "damping" : 0.6,                                # default 0.
    "seed" : 100,                                   # default 42
    "backend" : "cupy",                             # default "numpy"
    "schedule" : ...                                # discussed in next sections
    "sparsification" : ...                          # discussed in next sections
}
result = run_qa(config)
```

One can see that all fields in the config are optional, except `edges`, and all of them have default values. Hyperparameters `max_bond_dim`, `bp_eps`, `pinv_eps`, `max_bp_iters_number`, `measurement_threshold`, `damping` are described in detains in the hyperparameters section. Fields `edges`, `nodes` and `default_field` describe the energy function to minimize:

$$H(\mathbf{x}) = \sum_{(i, j)\in E} J_{ij} x_i x_j + \sum_{i \in V} h_i x_i,\quad \text{where} \ x\in[-1, 1],$$

`edges` defines $J_{ij}$, `nodes` defines $h_i$, `default_field` defines $h_i$ if $i$ is not present in the `nodes`. Note that `edges` must not contain duplicate keys like `(5, 6)` and `(6, 5)` it will cause a runtime error. To give a practical meaning of `edges`, `nodes` and `default_field` below we give an example of how one can compute energy of a configuration `x` given the `config`:
```
edges = config["edges"]
nodes = config["nodes"]
default_field = config["default_field"]
energy = 0.0
for (i, j), J in edges.items():
  energy += J * x[i] * x[j]
for i in range(nodes_number): # we assume that nodes_number is given
  energy += nodes.get(i, default_value) * x[i]
```

`seed` is the random seed and `backend` is the array library to use for the computations, for CPU hosted computations it is set to `"numpy"` for GPU hosted computations to `"cupy"`.

The remaining fields are `schedule` and `sparsification`, in some cases it can be omitted triggering a default values (for `sparsification` field the default value is `None`). In next sections we discuss them in details together with the quantum annealing process which is being simulated.

`run_qa` returns the quantum annealing result, which is self-explanatory.

Other functions, that are used mostly for debugging, can be imported as follows:

```
from bqa import (
    validate_config,
    canonicalize,
    full_preprocess,
    get_metrics,
)
```

`validate_config` takes a config and checks its correctness, if it is correct it returns the same config with additional field specifying that the config is validated. If it is incorrect, it returns an error message specifying the problem;

`canonicalize` takes a config and performs validation and desugaring, adding missing fields and shaping existed fields into a canonical form. If the config is wrong, it shows the error same as `validate_config`;

`full_preprocess` takes a config and performs validation, desugaring and sparsification, adding missing fields and sparsifying the graph. If the config is wrong, it shows the error same as `validate_config`;

`get_metrics` returns some statistics of the optimization problem after sparsification.