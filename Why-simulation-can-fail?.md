This is an approximate emulator and does not provide guarantees of accuracy or successful termination. The main limitation lies in the convergence of the belief propagation algorithm. Since belief propagation is a heuristic iterative method, it may fail to converge and, in some cases, can enter cyclic behavior without reaching a fixed point. According to our observations, this can occur in the following situations:

- the graph is too dense and contains a high concentration of short loops;

- the entanglement of the state becomes too high at some stage of the simulation;

- the bond dimension is too small;

- a single measurement removes global degeneracy.

When belief propagation struggles to converge, the emulator selects two consecutive iterations with the smallest distance between them, returns the result from the first iteration of the pair, and issues a corresponding warning message. This typically reduces the accuracy of the simulation; however, in many cases, even with several warnings of this kind, the final result remains acceptable.