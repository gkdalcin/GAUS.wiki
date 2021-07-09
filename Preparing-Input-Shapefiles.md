GAUS receives as input one or two shapefiles containing the geometry of a network. This geometry can be drawn in two ways: a network composed of points and lines - in which two shapefiles are required, one for the points and another for the lines - or a network composed only of lines, for which only a single shapefile containing such lines is required.

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/diagramas_site-01.png" width="650">
</p>

For **Point + Lines Networks**, the points must be drawn over the ends of the lines. Even though lines can have more than two vertices, only the ends will be considered for defining connections.

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/diagramas_site-06.png" width="650">
</p>

Occasional offsets between the shapefiles can be ignored by using the precision parameter of the GAUS execution window (see [Executing an Analysis](https://github.com/gkdalcin/GAUS/wiki/Executing-an-Analysis-with-GAUS-(Points-and-Lines))).

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/diagramas_site-07.png" width="650">
</p>

For **networks composed only of lines**, the user must draw the system bearing in mind that one of the following connection rules will have to be defined in GAUS execution window: 
* only lines with coincident ends are connected;
* only lines that cross are connected;
* or both of the above cases being considered simultaneously.

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/diagramas_site-08.png" width="650">
</p>

When choosing the overlapping ends alternative, one must be aware that line crossings are not recognized as connections. In the same way, when choosing the crossing lines alternative, two lines with overlapping ends are not considered to be connected.

<p align="center">
Next Section: <a href="https://github.com/gkdalcin/GAUS/wiki/Installing-GAUS-in-QGIS">Installing GAUS in QGIS</a>
</p>
<p align="center">
Previous Section: <a href="https://github.com/gkdalcin/GAUS/wiki">Home</a>
</p>
