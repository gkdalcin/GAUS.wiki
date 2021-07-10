To perform an analysis with GAUS, first, you must click on the item of the toolbox corresponding to the type of analysis you want to execute. Here, we will explain the analysis details for systems composed of points and lines (for the explanation of systems consisting of lines only, you can click here).

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/analysis-01.png" width="650">
</p>

As a result, the GAUS parameter setting window will open.

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/analysis-02.png" width="650">
</p>

Before running the analysis, you must fill in the parameters in this window as defined below.

In the **Lines** field, you must choose the shapefile that contains the geometry of the lines of the system to be analysed. Likewise, in the **Points** field, you must select the shapefile containing the network's points.

The **Analysis Type** field indicates how the distance between points will be computed. In topological analyses, the distance is considered equal to 1 between each pair of neighbouring points. In geodetic analysis, the actual distances measured in QGIS are used (also see [How Distances are Computed in GAUS](https://github.com/gkdalcin/GAUS/wiki/Definition-of-Distances)).

In the **Metrics to be Computed** field, you must select at least one of the metrics to be calculated in the analysis (also see the [Definition of GAUS Output Metrics](https://github.com/gkdalcin/GAUS/wiki/Definition-of-GAUS-Output-Metrics)). If you choose just a few metrics, the analysis will execute faster, and it will request less space in RAM. On the other hand, if you select all of the metrics, GAUS will only have to compute the shortest paths of the system only once, and this is the step of the analysis that takes the most time.

In the **Analysis Radius** field, you can indicate a maximum distance that a pair of points can present to be considered in the analysis. When using the default value (0.0), all pairs of points are considered regardless of their distance. Lower values of analysis radius will make the analysis run faster and request less space in RAM. Also, see [How the Analysis Radius is Computed](https://github.com/gkdalcin/GAUS/wiki/How-the-Analysis-Radius-Works).

In the **Impedance of Lines** field - which is optional - you can select a field from the Lines shapefile containing a numerical value for each line that will multiply the distance between the pair of points connected by that line (regardless of the analysis type). If you leave this field blank, all impedances will be defined as 1.

In the **Load, Supply and Demand in Points** fields, you can select one attribute (or multiples ones) from the Points shapefile to act as a weighting for the metrics calculation. When choosing multiple attributes for one of the fields, the corresponding variable will be equal to the sum of the values in all selected fields.

The **Distance Precision** field presents the maximum distance between a point and the end of a line for them to be considered connected. It helps to ignore occasional offsets that may occur between the shapefiles of Lines and Points (see [Preparing Input Shapefiles](https://github.com/gkdalcin/GAUS/wiki/Preparing-Input-Shapefiles)).

The **Create New Shapefile for Results?** enables you to choose a directory inside your computer where a new shapefile will be saved containing the analysis results. If you leave this field blank, the results will be inserted in the input Points shapefile attributes table. 

After filling in the required fields, you should click on the _Execute_ button at the bottom-right of the window. The window will then show the log indicating the progress status of the analysis.

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/analysis-03.png" width="650">
</p>

When the analysis is finished, you can close the execution window and open the attributes table of the Points Shapefile to visualise the result. A new column is added for each of the metrics selected in the _Metrics to be Computed_ parameter. Regarding the names given to each of these columns, you can read about it in [Understanding the Nomenclature of Output Fields](https://github.com/gkdalcin/GAUS/wiki/Nomenclature-of-Output-Columns).

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/analysis-04.png" width="650">
</p>

By changing the symbology configuration of the Points shapefile, you can visualise the spatial representation of the analysis output.

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/analysis-05.png" width="650">
</p>

<p align="center">
Previous Section: <a href="https://github.com/gkdalcin/GAUS/wiki/Installing-GAUS-in-QGIS">Installing GAUS in QGIS</a>
</p>
<p align="center">
Next Section: <a href="https://github.com/gkdalcin/GAUS/wiki/Executing-an-Analysis-with-GAUS-(Only-Lines)">Executing an Analysis (Only Lines)</a>
</p>