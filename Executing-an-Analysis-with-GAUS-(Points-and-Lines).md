To perform an analysis with GAUS, first, you must click on the item of the toolbox corresponding to the type of analysis you want to execute. Here, we will explain the analysis details for systems composed of points and lines (for the explanation of systems consisting of lines only, you can click here).

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/analysis-01.png" width="650">
</p>

As a result, the GAUS parameter setting window will open.

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/analysis-02.png" width="650">
</p>

Before running the analysis, you must fill in the parameters in this window as defined below.

In the **Lines** field, you must indicate the shapefile that contains the geometry of the lines of the system to be analysed. Likewise, in the **Points** field, you must indicate the shapefile that contains the geometry of the network points.

The **Analysis Type** field indicates how the distance between points will be computed. In topological analyses, the distance is considered equal to one unit between each pair of neighbouring points. In geodetic analysis, the actual distances measured in QGIS are used.

In the **Metrics to be Computed** field, you must select at least one of the metrics that GAUS calculates.

In the **Analysis Radius** field, you can indicate a maximum distance that a pair of points can present to be considered in the analysis. Using the default value (0.0), all pairs of points are considered regardless of their distance.

In the **Impedance of Lines** field - which is optional - you can select a field from the Lines shapefile containing a numerical value for each line that will multiply the distance between the pair of points connected by that line (regardless of the analysis type). If you leave this field blank, all impedances will be defined as 1.

In the **Load, Supply and Demand in Points** fields, you can select a field from the Points shapefile to act as a weighting for the metrics calculation.

The **Distance Precision** field presents the maximum distance between a point and the end of a line for them to be considered connected. It helps to ignore occasional offsets that may occur between the shapefiles of Lines and Points.

The **Create New Shapefile for Results?** enables you to choose a directory inside your computer where a new shapefile will be saved containing the analysis results. If you leave this field blank, the results will be inserted in the input Points shapefile attributes table. 

After filling in the required fields, you should click on the _Execute_ button at the bottom-right of the window. This will cause it to change to the log indicating the progress status of the analysis.

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/analysis-03.png" width="650">
</p>

When the analysis is finished, you can close the execution window and open the attributes table of the Points Shapefile to visualise the result. A new column is added for each of the metrics selected in the _Metrics to be Computed_ parameter. Regarding the names given to each of these columns, you can read about it in the Understanding the Output Fields Name Section.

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