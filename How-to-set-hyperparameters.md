Let us consider two cases:

1. The optimization problem is MaxCut-like, with uniform couplings (i.e., without disorder), weak or zero external field, and therefore a highly degenerate minimal energy configuration;

2. The optimization problem is a QUBO with strongly disordered couplings and an external magnetic field that lifts degeneracy.

These two cases represent opposite extremes of quantum annealing (QA) simulations and require different choices of hyperparameters, which we discuss below.

Case 1. is challenging and can exhibit multiple issues. It typically involves long-range correlations that make the belief propagation algorithm unstable. In this regime, quantum annealing also generates high entanglement, which impacts the choice of bond dimension in the simulation. Here is a reasonable initial choice of hyperparameters for this case, along with explanations for each choice:

```
    "max_bond_dim" : 16,            # High entanglement requires relativelly high bond dimension
    "bp_eps" : 1e-5                 # BP struggles to converge, so the threshold is reduced
    "pinv_eps" : 1e-5,              # Due to unstable behavior in general, pinv threshold is reduced
    "max_bp_iters_number" : 250,    # Number of iterations is high, BP convergence is slow
    "measurement_threshold" : 0.99, # Due to high degeneracy one needs high accuracy of measurements
    "damping" : 0.5,                # Damping stabilizes BP behavior
```

This choice of hyperparameters leads to slow simulation with high memory requirements, so in this regime it is difficult to simulate problems with more than 10,000 qubits.

Case 2. is relatively easy to simulate, allowing for a more relaxed choice of hyperparameters:

```
    "max_bond_dim" : 4,            # High entanglement requires relativelly high bond dimension
    "bp_eps" : 1e-6                 # BP struggles to converge, so the threshold is reduced
    "pinv_eps" : 1e-6,              # Due to unstable behavior in general, pinv threshold is reduced
    "max_bp_iters_number" : 75,    # Number of iterations is high, BP convergence is slow
    "measurement_threshold" : 0.95, # Due to high degeneracy one needs high accuracy of measurements
    "damping" : 0.0,                # Damping stabilizes BP behavior
```

This choice allows one to run instances of approximatelly 1,000,000 qubits size.
