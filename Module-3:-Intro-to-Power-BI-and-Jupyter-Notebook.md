Luis Valderrama  
April 20, 2024  
BIDD 330 A Sp 24  
HW3  

# Intro to Power  BI and Jupyter Notebook
## Intro
This document covers the steps to import raw .csv files into the UW student SQL server, fill the tables with data using stored procedures, and exporting the database out of UW SQL student server as a backup (.bacpac) file. This document also covers the use of Python and Jupyter Notebook to develop assignment 3. This assignment is primarily about setting up rather than creating visualizations.  

## Importing Exporting .csv files into and out of SQL Server
1.	Right-click on the database, choose Tasks, then Import Data as shown in figure 1.
2.	Select flat file source, review update locale to English (United States), Code Page 1252 (ANSI – Latin I) as shown in figure 2.
3.	In this project there were two data files imported into my Maroon_Lvalderrama database. One was Raw_Unemployment.csv while the other was Raw_BingCovid.csv.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod3Figures/Figure1.png)
![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod3Figures/Figure2.png)

### ETL Process
Once the Raw_BingCovid and Raw_Unemployment data sets are in the Maroon_Lvalderrama database, then the next step is creating the tables leveraging the raw data. The tables are FactCovid, FactUnemployment, DimState, DimCountry and DimDate. Note that DimDate is the exception as it is not leveraged from the raw datasets. The creation of the tables and how they are filled is by utilizing stored procedures. Figure 3 shows the ETL Process Sprocs created for this project. Notice the number of rows that have been affected by the run as well as the date/time stamp of the data load. The code is not presented in this document. However, the file where the code is located is named Maroon_Lvalderrama.sql.

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod3Figures/Figure3.png)

Figure 4 shows the content of the tables while figure 5 shows the database completed with tables, and stored procedures.

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod3Figures/Figure4.png)
![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod3Figures/Figure5.png)

## Export Backup File
The steps to export Maroon_Lvalderrama database as a backup are:
1.	Right click on the database and choose Tasks.
2.	Export Data-tier Application.
3.	Select the folder where the backup file will be saved and click next. Once the operation is complete, the export wizard will show “Operation Complete” green checkmark as shown in figure 6.

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod3Figures/Figure6.png)

## Python & Jupyter Notebook
### Choosing Jupyter Notebook to Develop the Final Project
## Recommending Databricks Demo for this certificate
I would recommend a demo of Databricks as it is a powerful platform designed for managing and analyzing large datasets using Apache Spark open-source big data processing engine.  

## Summary
To recap, in this document we reviewed the steps to import raw .csv files into the UW student SQL server, fill the tables with data using stored procedures, and exported the database out of UW SQL student server as a backup (bacpac) file. Additionally, this document also reviewed the use of Python and Jupyter Notebook to develop assignment 3 which was primarily about setting up rather than creating visualizations.