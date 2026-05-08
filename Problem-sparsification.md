If a graph contains high-degree nodes, the simulation may become significantly slower and require substantially more memory (see section about computational complexity). This issue can be addressed by transforming the original problem into an equivalent low-degree formulation using auxiliary nodes. To enable this kind of a problem sparsification one can configure `sparsification` field in the config. If the `sparsification` field is set to a value other than `None`, the emulator transforms the problem into an equivalent formulation on a 3-regular graph. Usually it is enough to set "sparsification" : {} to get the desirable effect, but optionally one can fine tune it as follows:
```
"sparsification" : {
    "eps" : 0.01,
    "cluster_coupling_amplitude" : 1.05,
}
```
where `eps` is the allowed total coupling amplitude mass to discard, and `cluster_coupling_amplitude` is a multiplicative factor used to increase the coupling within clusters of auxiliary nodes, which may improve the stability of the emulator in some cases.

Note that if `sparsification` is enabled, Bloch vectors cannot be requested during the simulation. Although the optimization problem is transformed into an equivalent one, the corresponding quantum simulation problem becomes different, and it is unclear how to reconstruct the original Bloch vectors.