To perform an analysis with GAUS, first, you must click on the item of the toolbox corresponding to the type of analysis you want to execute. Here, we will explain the analysis details for systems composed of only lines (for the explanation of systems composed of points and lines, you can click [here](https://github.com/gkdalcin/GAUS/wiki/Executing-an-Analysis-with-GAUS-(Points-and-Lines))).

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/analysis-06.png" width="650">
</p>

As a result, the GAUS parameter setting window will open.

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/analysis-07.png" width="650">
</p>

Before running the analysis, you must fill in the parameters in this window as defined below.

In the **Lines** field, you must indicate the shapefile that contains the geometry of the lines of the system to be analysed.

The **Analysis Type** field indicates how the distance between lines will be computed. In topological analyses, the distance is considered equal to one unit of distance between each pair of neighbouring lines. In geodetic analysis, the actual distances measured in QGIS between the centroids of adjacent lines are used.

In the **Metrics to be Computed** field, you must select at least one of the metrics that GAUS calculates.

In the **Rule for Connecting Lines**, you must select if lines are connected when their ends are overlapping or when they cross each other, as described in the [Preparing Input Shapefiles](https://github.com/gkdalcin/GAUS/wiki/Preparing-Input-Shapefiles) section.

In the **Analysis Radius** field, you can indicate the maximum distance that a pair of lines can present for them to be considered in the analysis. Using the default value (0.0), all pairs of points are considered regardless of their distance.

In the **Impedance of Lines** field - which is optional - you can select a field from the Lines shapefile containing a numerical value for each line that will multiply its distance (regardless if the analysis is topological or geodetic). If you leave this field blank, all impedances will be defined as 1.

In the **Load, Supply and Demand in Lines** fields, you can select a field from the Lines shapefile to act as a weighting for the metrics calculation.

The **Create New Shapefile for Results?** enables you to choose a directory inside your computer where a new shapefile will be saved containing the analysis results. If you leave this field blank, the results will be inserted in the input Lines shapefile attributes table.

After filling in the required fields, you should click on the Execute button at the bottom-right of the window. This will cause it to change to the log indicating the progress status of the analysis.

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/analysis-08.png" width="650">
</p>

When the analysis is finished, you can close the execution window and open the attributes table of the Lines Shapefile to visualise the results. A new column is added for each of the metrics selected in the _Metrics to be Computed_ field (regarding the names given to each of these columns, you can read about it in the Understanding the Output Fields Name Section).

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/analysis-09.png" width="650">
</p>

By changing the symbology configuration of the Lines shapefile, you can visualise the spatial representation of the analysis output.

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/analysis-10.png" width="650">
</p>

<p align="center">
Previous Section: <a href="https://github.com/gkdalcin/GAUS/wiki/Executing-an-Analysis-with-GAUS-(Points-and-Lines)">Executing an Analysis (Points and Lines)</a>
</p>
<p align="center">
Next Section: <a href="https://github.com/gkdalcin/GAUS/wiki/Executing-an-Analysis-with-GAUS-(Only-Lines)">Executing an Analysis (Only Lines)</a>
</p>