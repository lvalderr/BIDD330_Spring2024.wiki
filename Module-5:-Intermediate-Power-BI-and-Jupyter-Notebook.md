Luis Valderrama  
May 4, 2024  
BIDD 330 A Sp 24  
HW5  
[Link to Published BIDD330 HW5 lvalderrama - Power BI Report](https://app.powerbi.com/groups/777f92d5-bef3-4145-92de-7ca2a66d192b/reports/fe9aff1b-6824-4b91-9cc7-691fa5e20820/ReportSectionb2a2a2c52f5749fabee7?experience=power-bi)  

# Intermediate Power BI & Jupyter Notebook
## Intro
This technical manual document describes the process of creating a Power BI dashboard report for Black_Unemployment database. The steps covered in this document are 1) Identifying the Database, 2) Power BI File Setup, 3) Dashboard Development including Top N, Bookmarks, and Sync Slicers.

## Identifying the Database
The first step in this project is to identify the database, data views that will need to be brought into Power BI to create visualizations. **Figure 1** shows the Black_Unemployment database and its tables. 

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod5Figures/Figure1.png)

## Dashboard Development
This step involves getting the data from SQL Server, loading the extraction layers to the data model, creating measures, and developing the visuals. 

### Getting the Data
1.	Go to Get Data from the top menu.   
2.	Select SQL Server.  
3.	Enter the Server name and optionally enter the Database name.  
4.	Select the Database Objects.  
5.	Load the data. Optionally, you could Transform and then load the data.  
**Figure 2** shows the steps outlined above.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod5Figures/Figure2.png)

### Data Views
•	**vDimCountry**. Provides Country information.  
•	**vDimDate**. Provides data such as short date, day, and month name, first of the month and last of the year.   
•	**vDimState**. Provides State information.  
•	**vFactCovid**. Provides covid related information.  
•	**vFactUnemployment**. This table provides information such as filed week end, reflecting week ended and state.  
•	**Project_Measures**. This table stores measures created for the admin section of this dashboard.  
•	**Top_Five_Measure**. This table stores measures created to present relevant information regarding the top 5 information.   
**Figure 3** shows the collection of tables that were acquired from the Black_Unemployment database.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod5Figures/Figure3.png)

### Data Model
The Data Model for this project as shown in figure 4 displays the dim views joined to the fact views. The joins are as follows:  
•	**vFactCovid** is joined to **vDimCountry** on **Country_Region** and **Country** respectively.  
•	**vFactCovid** is joined to **vDimDate** on **Updated** and **TheDate** respectively.  
•	**vFactUnemployment** is joined to **vDimDate** on **Filed Week Ended** and **TheDate** respectively.  
•	**vFactUnemployment** is joined to **vDimState** on **State** and **State** respectively.  
Note that the relationship between the dim views and fact views are one-to-many  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod5Figures/Figure4.png)

### Visuals
As shown in **figure 5** the visuals selected for this project are donut charts, and cards.  
•	The Donut chart is used to compare the count of rows to the grand total of rows which is presented in the center of the chart by way of a card visual.  
•	The Card visuals depict the KPIs for this project such as count of unemployment claims, deaths, and confirmed cases of covid.  
•	Top N Analysis was performed and displayed on these visuals. Top N Analysis allows you to quickly pinpoint significant data points and make informed decisions based on those insights.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod5Figures/Figure5.png)

### Bookmarks
There were two bookmarks created for this report, Home Page and Admin Page. Steps to create bookmarks:  
•	Arrange your visuals, filters, and slicers to create the desired view.  
•	Go to the View tab and enable the Bookmarks pane.  
•	Click Add in the Bookmarks pane to create a new bookmark.  
•	Customize the bookmark’s name and properties.  

**Important! to note that the bookmarks MUST be updated every time there are changes to the objects that the bookmark is connected to. Otherwise, the bookmark will not perform effectively.**  

**Figure 6** shows the bookmarks created for this report.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod5Figures/Figure6.png)

### Slicer Sync
Slicers are visual controls that allow users to filter data in a report. They provide an interactive way to narrow down information based on specific criteria. A Slicer is used when you want to ensure that when a user selects a value in a slicer on one page, it automatically affects the visuals on other related pages. Date is a common data point used in a slicer. Syn Slicer steps:  
•	Create the slicers you want to sync across multiple pages.  
•	Select the slicers by holding the Ctrl key and clicking on each one.  
•	Right-click on one of the selected slicers and choose “Sync slicers”.  
•	Now, the slicer selections will propagate to other pages where you’ve placed the same slicer.  

**Figure 7** shows the Sync Slicer applied in this report.

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod5Figures/Figure7.png)

## Published Dashboard Report
Follow [BIDD330 HW5 lvalderrama - Power BI Link](https://app.powerbi.com/groups/777f92d5-bef3-4145-92de-7ca2a66d192b/reports/fe9aff1b-6824-4b91-9cc7-691fa5e20820/ReportSectionb2a2a2c52f5749fabee7?experience=power-bi) to view the published report as shown in **figure 8**.

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod5Figures/Figure8.png)

## Data Science Workflow, Jupyter Notebook
(Courtesy of the Data Scientist guest speaker from April 30th, 2024)  
1.Frame Your Business Problem  
2.Acquire/Query Data  
3a.Clean Data / Feature Engineering  
3b.Exploratory Analysis  
4.Split Data into Train/Test or Cross validation  
5.Scale your Data (if Necessary)  
6.Train a Few Algorithms  
7.Evaluate your models  
8.Use Best Model to Make Predictions on Unlabeled/New Data    
9.Backtest and Continually Evaluate How Well Your Model does on Fresh Data  

**Figure 9** shows the updated connection to HW5  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod5Figures/Figure9.png)

## Summary
To recap, this technical manual document describes the process of creating a Power BI dashboard report for Black_Unemployment database. The steps covered in this document were 1) Identifying the Database, 2) Power BI File Setup, 3) Dashboard Development including Top N, Bookmarks, and Sync Slicers.






