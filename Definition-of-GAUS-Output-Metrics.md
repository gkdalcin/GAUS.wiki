GAUS computes eight configurational metrics: Accessibility, Betweenness, Freeman-Krafta Centrality, Spatial Opportunity, Spatial Convergence, Polarity, Reach and Connectivity. The user can define which metrics will be calculated in the _Metrics to be Computed_ field of the execution window as shown in the [Executing an Analysis](https://github.com/gkdalcin/GAUS/wiki/Executing-an-Analysis-with-GAUS-(Points-and-Lines)) section. Below, we present the definition of these metrics as they are calculated in GAUS algorithm.

**ACCESSIBILITY:** It is the sum of the inverse of the distances from an entity (line or point) _i_ to all others (_j_) in the system. In the formula below, _imp_ is the impedance of the connecting line(s) and _l_ is the load of the entity. 

**BETWEENNESS:**