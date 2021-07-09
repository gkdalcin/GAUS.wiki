As described in the section on how to [Execute an Analysis](https://github.com/gkdalcin/GAUS/wiki/Executing-an-Analysis-with-GAUS-(Points-and-Lines)), new columns are created in the input shapefile to store the output metrics. These columns are automatically named in a way that enables you to remember the main parameters of the corresponding analysis:
* The first letter of the name is either **T** (indicating that it was a Topological Analysis) or **G** (for Geodetic Analysis);
* Next, there is either **g** (indicating that it was a Global Analysis) or a numerical value equal to the user-defined Analysis Radius;
* Then there is the abbreviation of the metric that the column represents;
* Lastly, an id number differentiates multiple analyses that were executed with the same input parameters.

<p align="center">
<img src="https://github.com/gkdalcin/images/blob/main/metrics-07.png" width="650">
</p>

<p align="center">
Previous Section: <a href="https://github.com/gkdalcin/GAUS/wiki/How-the-Analysis-Radius-Works">How Analysis Radius Works</a>
</p>
