This documentation describes the quantum annealing emulator. To become familiar with the underlying simulation method, please refer to the following papers: [[1](https://arxiv.org/abs/2409.12240), [2](https://arxiv.org/abs/2306.17837)].

The main difference of the present implementation compared to the methods described in these works is the introduction of a compilation step. Before execution, the problem graph is analyzed and transformed into parallelized subroutines, enabling GPU-friendly execution and significantly improved performance.

