The emulator can be used via the CLI interface. To run it, use the following command: `poetry run bqa_cli [options]`. To see the full documentation, run: `poetry run bqa_cli --help`. In CLI mode, bqa reads `*.json` config from a file or the stdin. The format of `*.json` directly reflects the format of the input dictionary used in the [bqa library mode](https://github.com/LuchnikovI/bqa/wiki/How-to-use-the-emulator-as-a-python-library). Below is the example of `*.json` configuration that represents the same example discussed in [How to use the emulator as a python library](https://github.com/LuchnikovI/bqa/wiki/How-to-use-the-emulator-as-a-python-library) and [Schedule of the quantum annealing](https://github.com/LuchnikovI/bqa/wiki/Schedule-of-the-quantum-annealing) sections:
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
    "backend" : "cupy",
    "schedule" : {
        "total_time" : 20.0,
        "starting_mixing" : 1.0,
        "actions" : [
            {
                "weight" : 0.3,
                "steps_number" : 100,
                "final_mixing" : 0.5,
            },
            {
                "weight" : 0.7,
                "steps_number" : 150,
                "final_mixing" : 0.0,
            },
            "get_bloch_vectors",
            "measure",
        ]
    }
}
```
The only major difference lies in the format of the `edges` and `nodes` fields: since `*.json` does not support non-string keys, we use nested lists to represent `edges` and `nodes` instead.