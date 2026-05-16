In this module assignment a large CSV file was uploaded into a local SQL Server instance using the SQL Server Import Data feature.

The data from the local instance was then exported to a bacpac file, and uploaded into Azure.

The file data was imported into Bronze level tables in the database Grey_Bal.

The Bronze tables are part of the medallion architecture. This is a feature used to characterize the data as:
-Bronze: Raw
-Silver: Filtered, Transformed
-Gold: Production level quality data, ready for business use

In the Bronze level the data is raw, and is straight from the OLTP database.
The Silver layer is the stage where raw data is cleaned, validated, standardized, and enriched.
The Gold layer is the business-ready, highly curated data layer.

The Gold layer stores data that is:

-Optimized for business reporting
-Aggregated into KPIs and metrics
-Structured for dashboards, BI tools, and analytics

An intermediate Tableau dashboard was created containing a trend report, and two different moving average reports.

