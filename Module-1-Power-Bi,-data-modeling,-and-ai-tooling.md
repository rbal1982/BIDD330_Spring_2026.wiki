Welcome to the BIDD330_Spring_2026 wiki!

Name: Rick Bal 
Date: April 13, 2026 
Course: BIDD330 
Assignment: 01

This document will describe the following:
1. How the Power BI application was developed
2. How DAX code was converted to SQL
3. How a connection to a server was made and not to csv files

PowerBI Application

For this assignment a PowerBI application was developed using the Black_Unemployment database.
The following tables were imported into PowerBI:

i.	View FactCovid: [dbo].[vw_Fact_Covid_2023]
ii.	FactUnemployment: [dbo].[Fact_Unemployment]
iii.	DimState: [dbo].[Dim_US_State]
iv.	DimCountry: .[dbo].[DIM_Country]
v.	DimDate: [dbo].[DimDate]

These tables were imported into PowerBI  by establishing a connection to the source data from the database server: uwc-studentsql.continuum.uw.edu
<img width="958" height="292" alt="image" src="https://github.com/user-attachments/assets/03ad6f07-314b-48bc-bc4e-c16d00cf867b" />

 
After importing the tables relationships have to be established between the fact and dimension tables. Below is a screenshot of the relationship mapping that was created in the application:
<img width="975" height="302" alt="image" src="https://github.com/user-attachments/assets/2ad291f5-c856-4692-8d80-0abe6f9faadd" />

 
After the relationships are mapped and the DimDate table is marked as a Calendar table, you can switch to Report View to prepare the graphical elements of the report:
<img width="459" height="698" alt="image" src="https://github.com/user-attachments/assets/e4730197-891c-49d0-b064-b339eb32a7b0" />

 
For the graphical elements, pie charts, measures, and slicers were added to develop the report.

Converting DAX Code to SQL

Part of this assignment involved converting DAX code to SQL.
This was done by using ChatGPT to convert the code into SQL.

The query “Convert this Power BI DAX code to SQL” was entered into the prompt and ChatGPT proceeded to convert the code to SQL:
<img width="975" height="474" alt="image" src="https://github.com/user-attachments/assets/b9787177-616d-4e1c-b36d-82320e4c97bc" />

 
A translation of the DAX measures was then provided.

Connecting to a server and not CSV files

In this assignment a connection to a database server was made through PowerBI, relevant tables were selected, and the data model was imported into the application.
In order to connect to the database server the Big-IP Edge client was downloaded from the UW website.
This application establishes a VPN connection to the UW domain.

Next, a connection was made in PowerBI to the server.

The server name was entered in the prompt:
<img width="719" height="365" alt="image" src="https://github.com/user-attachments/assets/25beea32-b5f9-4a10-a087-86cc70c0a4e4" />

 

And the username and password for the server were entered:
<img width="780" height="370" alt="image" src="https://github.com/user-attachments/assets/5bb66cee-1aec-44ee-81db-30d9544142fd" />

 

After this the database objects were available for review and downloaded into the application.
