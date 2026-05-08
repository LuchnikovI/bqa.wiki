BQA provides multiple CLI tools allowing fast experimentation. To see the brief documentation for all the CLI tools one can run the following command from the terminal:
```
list_qa_clis
```
It outputs the following information:
```
There are following quantum annealing oriented CLI tools:

run_qa:
	Runs quantum annealing simulation using given config.

validate:
	Checks correctness of the config. If it does not fail and returns the config, the config is correct.

canonicalize:
	Runs validation and desugaring, outputs a desugared config if the input config was correct.

full_preprocess:
	Runs validation, desugaring and problem sparsification, outputs a
	desugared config of sparsified problem if the input config was correct.

random_regular_graph:
	Generates a json config for an optimization problem on a random regular graph with
	random magnetic fields and couplings sampled uniformly from a fixed interval.
	An example of an input json config:
	     {
	         "degree" : 4,  # degree of a graph (default 3)
	         "nodes_number" : 1500,  # number of nodes in a graph (default 100)
	         "seed" :   42,   # random seed (default 42)
	         "j_max" :  1.0,  # maximal coupling value (default 1.0)
	         "j_min" : -1.0,  # minimal coupling value (default 1.0)
	         "h_max" :  1.0,  # maximal magnetic field value (default 0.0)
	         "h_min" : -1.0   # minimal magnetic field value (default 0.0)
	     },
	All the fields in json are optional and set to default values if not present.

2d_grid:
	Generates a json config for an optimization problem on a 2d grid with
	random magnetic fields and couplings sampled uniformly from a fixed interval.
	An example of an input json config:
	     {
	         "rows" : 50,  # number of rows in a grid (default 10)
	         "cols" : 60,  # number of columns in a grid (default 10)
	         "seed" :   42,   # random seed (default 42)
	         "j_max" :  1.0,  # maximal coupling value (default 1.0)
	         "j_min" : -1.0,  # minimal coupling value (default 1.0)
	         "h_max" :  1.0,  # maximal magnetic field value (default 0.0)
	         "h_min" : -1.0   # minimal magnetic field value (default 0.0)
	    },
	All the fields in json are optional and set to default values if not present.

cupy:
	Sets backend to `cupy`.

sparsify:
	Sets default sparsification strategy.

metrics:
	Returns some metrics of a problem after sparsification.

adjust_schedule:
	Sets linear quantum annealing schedule according the metrics of a given optimization problem
	after full preprocessing (validation -> desugaring -> sparsification).

x2_bond_dim:
	Sets `max_bond_dim` twice larger.

inc_damping:
	Sets new value of damping as follows `damping <- 0.5 * damping + 0.5`,
	i.e. 0 -> 0.5, 0.5 -> 0.75, etc.

x2_bp_iters:
	Sets `max_bp_iter_number` twice larger.

x2_total_time:
	Sets `total_time` twice larger.

```
All the CLI tools have the same interface: by default they take config from `stdin` and send result to `stdout`, however, there are parameters that can configure their behavior. For instance, let us see the documentation for `run_qa` that we can get by executing `run_qa --help`:
```
Runs quantum annealing simulation using given config.
    
usage: run_qa [options]
            
options:
 -i | --input  [PATH]         relative to `/home/ilia/science/bqa` (current working directory) path to `*.json` config,
                              stdin is used if not provided
 -o | --output [PATH]         relative to `/home/ilia/science/bqa` (current working directory) path to `*.json` where results are saved,
                              stdout is used if not provided
 -l | --log-level [LOG_LEVEL] logging level, the argument may take value from DEBUG, INFO, WARNING, ERROR,
                              INFO is used if not provided
 -h | --help:                 show this message and exit

```
All the CLI tools, except `random_regular_graph` and `2d_grid`, that are used to instantiate configs for optimization problems, use `*.json` config as an input, that closely resembles the dictionary config from [BQA as a python library](https://github.com/LuchnikovI/bqa/wiki/BQA-as-a-python-library) and [Schedule of the quantum annealing](https://github.com/LuchnikovI/bqa/wiki/Schedule-of-the-quantum-annealing) sections. For instance, here is a valid config:
```
{
    "edges" : [[[0, 1], 1.0], [[1, 2], -1.0], [[2, 3], 1.0], [[3, 0], 0.5]],
    "nodes" : [[0, 1.0], [1, -1.0], [2, 0.5], [3, -0.5]],
    "default_field" : 0.7,
    "max_bond_dim" : 8,
    "bp_eps" : 1e-8,
    "pinv_eps" : 1e-8,
    "max_bp_iters_number" : 150,
    "measurement_threshold" : 0.99,
    "damping" : 0.6,
    "seed" : 100,
    "backend" : "numpy",
    "schedule" : {
        "total_time" : 20.0,
        "starting_mixing" : 1.0,
        "actions" : [
            {
                "weight" : 0.3,
                "steps_number" : 100,
                "final_mixing" : 0.5
            },
            {
                "weight" : 0.7,
                "steps_number" : 150,
                "final_mixing" : 0.0
            },
            "get_bloch_vectors",
            "measure"
        ]
    }
}
```
The only major difference lies in the format of the `edges` and `nodes` fields: since `*.json` does not support non-string keys, we use nested lists to represent `edges` and `nodes` instead.

The whole idea is that we can pipe CLI tools building quick experiments. For instance:
```
echo '{"degree" : 5, "nodes_number" : 800}' \
| random_regular_graph \
| cupy \
| sparsify \
| adjust_schedule \
| x2_total_time \
| run_qa
```
This experiment creates an optimization problem on a random regular graph with degree 5 and 800 nodes, selects `cupy` as the backend, enables the sparsification flag to transform the optimization problem into a form best suited for the emulator, automatically adjusts the quantum annealing schedule to better match the problem, then doubles the total annealing time to further improve the solution quality, and finally runs the quantum annealing simulation. Every CLI does some config transformation that sums into the final desirable config that is being executed. One can also validate, canonicalize and sparsify the config without execution to see that it is correct and how it looks right before the execution, for instance:
```
echo '{"degree" : 5, "nodes_number" : 800}' \
| random_regular_graph \
| cupy \
| sparsify \
| adjust_schedule \
| x2_total_time \
| canonicalize
```
will returns a desugared config with all the missing fields substituted but before the sparsification step.