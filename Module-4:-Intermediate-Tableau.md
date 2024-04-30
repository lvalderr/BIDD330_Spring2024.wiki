Luis Valderrama  
April 27, 2024  
BIDD 330 A Sp 24  
HW4  

# Intermediate/Advanced Tableau
## Intro
Creating an effective dashboard involves more than just visualizing data; it’s about telling a compelling story. A well-designed dashboard provides actionable insights, facilitates decision-making, and enhances user experience. This document covers the components of an intermediate dashboard designed in Tableau, including connection, and building the data model, visualization of the data by utilizing table calculations, trend charts and benchmarking with level of detail expressions (LOD).  

## Creating the Tableau Desktop Application Dashboard
### Connection
The first step is to set up a connection to the MS SQL Server and the database to which in this case is Black_Unemployment. Enter the required general information as shown in **figure 1**. Also shown in figure 1 is the type of connection which is extract and it will update the data every time it is refreshed.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod4Figures/Figure1.png)

### Building the Multi-Table Relationship Data Model
Once the connection is established then the dimension tables and fact table are added to the Tableau canvas to form the Multi-table Data Model as shown in **figure 2**. This Multi-table Data Model will be utilized to develop the dashboard. Note that there will be three extraction methods that will be covered later in this document. The extraction layers will be Relationship Extract, Physical Extract and Logical Extract.   

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod4Figures/Figure2.png)

## Data Visualization
### Table Calculation
Table calculations allow computations on aggregated data within a visualization. In this project I used three calculations, Running Total, Moving Average and Percentage of Confirmed Cases as shown in **figure 3**.  
1.	**Running Total**. The line chart represents a running total of the confirmed change cases by state and quarter.
2.	**Moving Average**. The line chart represents a moving average of the confirmed change cases by state and quarter.
3.	**Percentage of Confirmed Cases Change**. The measure used in the map visual computes the current value as a percentage of the total by state and county.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod4Figures/Figure3.png)

### Trend chart
Trend charts reveal patterns, fluctuations, and seasonality in the data. The type of trend chart selected for this project is the Line chart which is ideal for showing continuous trend over time. **Figure 4** shows the trend of **Death Change** and **Confirmed Cases Change** on a month-to-month basis. Note that the lines can be combined into one chart or split into two as shown in figure 4.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod4Figures/Figure4.png)
 
### Benchmarking With Level of Detail Expression LOD
LODs allow to control the granularity of  the calculations. They are used to compare data against a fixed benchmark, analyze performance relative to specific dimensions. The two LOD calculated for this project are **Fixed Benchmark Country Death Rate** which is visualized with a map and **Find Death Rate Range** for Each State which is visualized by bar chart with added circles as shown in **figure 5**. Note that there are number of intermediate to advanced measures that were created for these visuals in the dashboard.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod4Figures/Figure5.png)

## Data Extracts
[References for this section (including Logical, Physical Extracts) are from The Tableau Data Model (external link)](https://help.tableau.com/current/pro/desktop/en-us/datasource_datamodel.htm?source=productlink)

### Relationship Extract
Relationships are a dynamic, flexible way to combine data from multiple tables for analysis. It is recommended to use relationships as the first approach to combining data because it makes data preparation and analysis easier and more intuitive.  
•	Are displayed as flexible noodles between logical tables  
•	Require you to select matching fields between two logical tables  
•	Do not require you to select join types  
•	Make all row and column data from related tables potentially available in the data source  
•	Maintain each table’s level of detail in the data source and during analysis  
•	Create independent domains at multiple levels. Tables aren’t merged together in the data source  
•	During analysis, create the appropriate joins automatically, based on the fields in use  
•	Do not duplicate aggregate values (when Performance Options are set to Many-to-Many)  
•	Keep unmatched measure values (When Performance Options are set to Some Records Match)    
**Figure 6** below shows the Relationship Extract which is the default and what was used to develop the visuals, measures in the dashboard project for this assignment.

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod4Figures/Figure6.png)

### Physical Extract
Another method is the Physical layer. The data tables in the logical layer can be combined using joins and unions. 
•	Join/Union canvas in the Data Source page  
•	Tables that you drag here are called physical tables  
•	Physical tables can be joined or unioned to other physical tables  
•	Double-click a logical table to see its physical tables  
•	Level of detail is at the row level of merged physical tables  
•	Physical tables are merged into a single, flat table that defines the logical table  
**Figure 7** below shows the Physical Layer Extract. This extract was not used in the dashboard project.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod4Figures/Figure7.png)

### Logical Extract
The default view that you first see in the Data Source page canvas is the logical layer of the data source. You combine data in the logical layer using relationships (or noodles).   
•	Relationships canvas in the Data Source page  
•	Tables that you drag here are called logical tables  
•	Logical tables can be related to other logical tables  
•	Logical tables are like containers for physical tables  
•	Level of detail is at the row level of the logical table  
•	Logical tables remain distinct (normalized), not merged in the data source  
**Figure 8** below shows the Logical Layer Extract. This extract was not used in the dashboard project.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod4Figures/Figure8.png)

## Follow up Questions for Tableau Guest Speaker
1.	Can you go over the different extracts, Relationship, logical and physical and when to use them.
2.	Hide the tabs with the visuals and only make them visible when they are expanded from the dashboard.
3.	The demo from a few weeks ago shows three datapoints that I did not see on the table and wanted to know how those datapoints were created. The data points are **Adminregion1(Text Data), Admin2(Text Data)** and **WEEK(Last Updated)**. I noticed these as I was trying to recreate the dashboard from watching the recording.

## Summary
To recap, effective dashboard development involves more than just visualizing data; it’s about telling a compelling story that provides actionable insights, facilitates decision-making, and enhances user experience. As seen in this document, the visuals elected for this project include trend charts, bar charts, maps, and line charts as well as benchmarking with level of detail expressions (LOD).