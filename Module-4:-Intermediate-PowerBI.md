In this module an intermediate level dashboard was constructed in PowerBI.

A date slicer was added, and three donut charts with intermediate level DAX queries were added as well.

The intermediate DAX queries involved getting the Top 5 rows from the FactCovid, and FactUnemployment tables.

This required the use of the TopN function, inside a Calculate function.

TopN returns a table level result, while Calculate returns a scalar value.

The scalar value of Calculate is crucial in constructing the measures used by the donut charts.

The next part of the assignment involved using Jupyter Notebook to connect to the Black_Unemployment database
and using python functions and scripts to run various queries.

The scripts and the results are saved in the assignment4_rbal.ipynb file.

Next we used Grok AI to convert SQL code to DAX script. 
With the use of Grok I was able to obtain a Dax script that obtained the top 10 Covid cases, and deaths by state and run the script in Dax Editor.