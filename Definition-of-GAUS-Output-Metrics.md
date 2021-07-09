GAUS computes eight configurational metrics: Accessibility, Betweenness, Freeman-Krafta Centrality, Spatial Opportunity, Spatial Convergence, Polarity, Reach and Connectivity. The user can define which metrics will be calculated in the _Metrics to be Computed_ field of the execution window as shown in the [Executing an Analysis](https://github.com/gkdalcin/GAUS/wiki/Executing-an-Analysis-with-GAUS-(Points-and-Lines)) section. Below, we present the definition of these metrics as they are calculated in the GAUS algorithm. This section is complemented by the section on the [definition of distances in GAUS](https://github.com/gkdalcin/GAUS/wiki/Definition-of-Distances).

**ACCESSIBILITY:** It is the sum of the inverse of the distances from an entity (line or point) to all others in the system.

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/metrics-02.png" width="650">
</p>

**BETWEENNESS:**