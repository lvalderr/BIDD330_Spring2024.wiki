Luis Valderrama  
April 4, 2024  
BIDD 330 A Sp 24  
HW1  
[GitHub/Wiki Link: Module 1](https://github.com/lvalderr/BIDD330_Spring2024/wiki/Module-1:-Intro-to-Power-BI,-Tableau,-&-Jupyter-Notebook)  
[Link to Published BIDD330 HW1 lvalde - Power BI Report](https://app.powerbi.com/groups/777f92d5-bef3-4145-92de-7ca2a66d192b/reports/8242aaf0-114f-4544-8dd3-48ebf0facb8c/ReportSection?experience=power-bi)

# Introduction to Power BI

## Intro
This technical manual document describes the process of creating a Power BI dashboard report for Black_Unemployment database. The steps covered in this document are 1) Identifying the Database, 2) Power BI File Setup, 3) Dashboard Development, and 4) Publishing the Report.

## Identifying the Database
The first step in this project is to identify the database, data tables and views that will need to be brought into Power BI to create visualizations. Figure 1 shows the Black_Unemployment database and its tables. 

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod1Figures/Figure1.png)

### Power BI File Set Up
1. Create the Power BI file by opening the application.
2. Name the file in accordance with the naming conventions to which in this case the file name is **BIDD330 HW1 lvalde**.
3. Sign on to Power BI using my UW student credentials.
## Dashboard Development
This step involves getting the data from SQL Server, loading the database objects to the data model, creating measures, and developing the visuals.
Getting the Data
1.	Go to **Get Data** from the top menu. 
2.	Select **SQL Server**
3.	Enter the **Server** name and optionally enter the Database name.
4.	Select the **Database Objects**.
5.	Load the data. Optionally, you could **Transform** and then load the data.  

Figure 2 shows the steps outlined above.

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod1Figures/Figure2.png)

### Data Tables
•	**DimCountry**. This table provides Country information.  
•	**DimDate**. This table provides data such as short date, day, and month name, first of the month and last of the year.  
•	**DimState**. This table provides State information.  
•	**FactCovid**. This table provides covid related information.  
•	**FactUnemployment**. This table provides information such as filed week end, reflecting week ended and state.  
•	**Project Measures**. This table stores measures created to develop metrics that are later added to the visuals.  

Figure 3 shows the collection of tables that were acquired from the Black_Unemployment database.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod1Figures/Figure3.png)

### Project Measures (DAX)
```
DimCountry Total Row Count = 
VAR total =
    CALCULATE ( COUNTROWS ( DimCountry ) )
RETURN
    IF ( total = BLANK (), 0, total )

DimDate Total Month Count = 
VAR _start =
    STARTOFYEAR ( FactCovid[Updated] ) - 1
VAR _end =
    ENDOFMONTH ( FactCovid[Updated] )
VAR MonthCount =
    DATEDIFF ( _start, _end, MONTH ) + 1
RETURN
    IF ( MonthCount = BLANK (), 0, MonthCount )

DimDate Total Row Count = 
VAR dimdaterow = COUNTROWS ( DimDate ) RETURN dimdaterow

DimState States Count = 
VAR statecount = CALCULATE ( COUNT ( DimState[State] ) ) RETURN statecount

DimState Total Row Count = 
VAR total =
    CALCULATE ( COUNTROWS ( DimState ) )
RETURN
    IF ( total = BLANK (), 0, total )

FactCovid Country Count = 
VAR countCountry =
    CALCULATE ( COUNT ( FactCovid[Country_Region] ) )
RETURN
    IF ( countCountry = BLANK (), 0, countCountry )

FactCovid Country Distinct Count = 
VAR countCountry =
    CALCULATE ( DISTINCTCOUNT ( FactCovid[Country_Region] ) )
RETURN
    IF ( countCountry = BLANK (), 0, countCountry )

FactCovid States Distinct Count = 
VAR statecount =
    CALCULATE ( DISTINCTCOUNT ( DimState[State] ) )
RETURN
    statecount

FactUnemployment Total Row Count = 
VAR unemploymentcount =
    COUNTROWS (
        FILTER (
            FactCovid,
            --when there is a match from this table
            CONTAINS (
                FactUnemployment,
                [State], FactCovid[Admin_Region_1]
            ) --otherwizard return 0
        )
    )
RETURN
    IF ( unemploymentcount = BLANK (), 0, unemploymentcount )

Total Row Count of Entrie Dashboard = 
VAR totalrowcount =
    CALCULATE (
        [FactCovid Total Row Count] + [FactUnemployment Total Row Count] + [DimDate Total Row Count] + [DimState Total Row Count] + [DimCountry Total Row Count]
    )
RETURN
    totalrowcount
```
### Data Model
The Data Model for this project as shown in figure 4 shows the dim tables joined to the fact tables. The joins are as follows:  
•	**FactCovid** is joined to **DimCountry** on **Country_Region** and **Country** respectively.  
•	**FactCovid** is joined to **DimDate** on **Updated** and **TheDate** respectively.  
•	**FactUnemployment** is joined to **DimDate** on **Filed Week Ended** and **TheDate** respectively.  
•	**FactUnemployment** is joined to **DimState** on **State** and **State** respectively.  
Note that the relationship between the dim tables and fact tables are one-to-many.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod1Figures/Figure4.png)

### Visuals
As shown in figure 5 the visuals selected for this project are donut charts, cards, and slicers.  
•	The **Donut chart** is used to compare the various count of rows to the grand total of rows which is presented in the center of the chart by way of a card visual.  
•	The **Card** visuals depict the KPIs for this project such as count of countries, state, and number of months.  
•	The **Slicers** visual elements allow to filter the data. In this project slicers were used to filter country, state, and date.  
•	Other elements such as logo (not depicted in this document), and **text box** were used in this project to identify class information, due date, and analyst name.

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod1Figures/Figure5.png)

## Publishing Dashboard Report
The last step in the process is publishing the report. To publish the report, go to Publish from the top menu and select the destination to publish the report to which in this case the destination is **BIDD 330 Spring 2024** as shown in figure 6. 

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod1Figures/Figure6.png)

Click [BIDD330 HW1 lvalde - Power BI](https://app.powerbi.com/groups/777f92d5-bef3-4145-92de-7ca2a66d192b/reports/8242aaf0-114f-4544-8dd3-48ebf0facb8c/ReportSection?experience=power-bi) link to view the published report as shown in figure 7.

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod1Figures/Figure7.png)

## Summary
To recap, this technical manual document describes the process of creating a Power BI dashboard report for Black_Unemployment database. The steps covered in this document were 1) Identifying the Database, 2) Power BI File Setup, 3) Dashboard Development, and 4) Publishing the Report.