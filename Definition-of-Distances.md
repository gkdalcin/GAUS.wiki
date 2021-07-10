In GAUS, distances between entities are always measured on the system geometry. In addition, the distance value is modified by the impedance of the lines that are part of the path between the entities. Considering such issues, the distance between two neighbouring entities is defined according to the diagram below.

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/metrics-01a.png" width="650">
</p>

The distance between non-neighbouring entities is equal to the sum of the distances between all pairs of neighbouring entities that are part of the path between them.

The path connecting two entities with the lowest distance value is defined as the shortest path of that pair of entities. To compute the shortest paths of all pairs of entities in a system, GAUS uses the Dijkstra Algorithm with a binary heap as priority queue. The computation of the shortest paths is a fundamental part of the calculation of every one of the [output metrics available in GAUS](https://github.com/gkdalcin/GAUS/wiki/Definition-of-GAUS-Output-Metrics).

<p align="center">
Previous Section: <a href="https://github.com/gkdalcin/GAUS/wiki/Definition-of-GAUS-Output-Metrics">Definition of GAUS Output Metrics</a>
</p>
<p align="center">
Next Section: <a href="https://github.com/gkdalcin/GAUS/wiki/How-the-Analysis-Radius-Works">How the Analysis Radius Works</a>
</p>