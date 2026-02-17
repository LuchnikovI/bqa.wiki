For simplicity of the complexity analysis, we consider quantum annealing on a $d$-regular graph, where $d \geq 2$, although the method applies to arbitrary graph topologies. Let $N$ denote the number of qubits, $E$ the number of edges in the graph, $M$ the number of gates layers, and $\chi$ the bond dimension. We further assume that, at the end of the simulation, measurement outcomes are sampled. In the worst case, this requires rerunning belief propagation from scratch after each individual measurement.

The most computationally expensive subroutines of the simulation are:

- Belief propagation step, with complexity
$O=\left(E \chi^{d+1}\right)$;

- Canonicalization step, with complexity
$O=\left(E \left(\chi^3 + \chi^{d+1}\right)\right)=\left(E \chi^{d+1}\right)$.

Therefore, the overall complexity of the simulation can be estimated as $O=\left(ME \chi^{d+1} + NE \chi^{d+1}\right)$, where the first term estimates complexity of the dynamics simulation and the second one estimates the complexity of measurements sampling. Taking into account that $E = \frac{dN}{2}$ for $d$-regular graphs, one has complexity $O=\left(dMN \chi^{d+1} + dN^2 \chi^{d+1}\right)$. The fact that the first term in the complexity scales linearly with the qubits number allows one to scale simulation to $10^6$ qubits for certain cases with low bond dimension and without measurements sampling. Note that the overall complexity also depends on the typical number of belief propagation iterations required for convergence. This number is instance-dependent and strongly influenced by the structural properties of the graph. In particular, more complex instances, characterized by a higher density of short loops or stronger entanglement, typically exhibit slower convergence of belief propagation.

The memory required for the simulation can be simply estimated as the memory necessary to store all tensors of the tensor networks, which is $O\left(N \chi^d\right)$.
