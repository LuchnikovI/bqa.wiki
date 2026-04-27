For simplicity, we consider only a linear quantum annealing schedule with a single segment. However, it can be improved by constructing a custom piecewise-linear schedule of arbitrary shape.

There are two important parameters to choose here: `total_time` and `steps_number`.

A reasonable initial choice of `total_time` is

$$
T = \frac{20 d_{\rm av}}{J_{\rm typ}},
$$

where $J_{\rm typ}$ is the average absolute value of the couplings, $d_{\rm av}$ is the average node degree of the graph, and $T$ is `total_time`.

The `steps_number` should be chosen such that the corresponding time step is small enough. A reasonable choice is

$$
S = 10T(d_{\rm av}J_{\rm typ} + h_{\rm typ}),
$$

where $h_{\rm typ}$ is the average absolute value of the magnetic field and $S$ is `steps_number`.