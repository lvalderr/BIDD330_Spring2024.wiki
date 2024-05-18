Luis Valderrama  
May 17, 2024  
BIDD 330 A Sp 24  
HW7  

# Advanced Power BI

## Intro
In this module I developed a Power BI dashboard and performed two SQL quizzes. The Power BI dashboard includes features such as Drill through, bookmarks, slicers, filters among others. The data used for the dashboard is from Black_Unemployment.

## SQL Quiz
### Restore Mod7_Quiz
1.	Right click on Databases, select Import-Data-Tier Application.
2.	Browse the location of the .bacpac file and click next.
3.	Name the Database, click next to review. 
4.	After reviewing, click finish. Once the operation is complete, a message will be shown as seen in **figure 1**. 

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod7Figures/Figure1.png)

### Data Exploration
Next step is to explore the data by looking at the tables available, reviewing the data types, whether there are views and stored procedures, primary and foreign keys, and a database diagram. **Figures 2 – 4** below show the content of the three tables available. The tables are Customers, Fact_events and Orders.    

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod7Figures/Figure2.png)
![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod7Figures/Figure3.png)
![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod7Figures/Figure4.png)

### Question 1 Percentage of Total Spent
**Figure 5** below shows the query to solve the Percentage of Total Spent question.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod7Figures/Figure5.png)

### Question 2 New and Existing Users
**Figure 6** below shows the query to solve the Percentage of Total Spent question.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod7Figures/Figure6.png)

## Power BI Dashboard
File Set Up
1. Create the Power BI file by opening the application.
2. Name the file in accordance with the naming conventions to which in this case the file name is BIDD330 HW7 lvalde.
3. Sign on to Power BI using my UW student credentials.
Getting the Data
1.	 Go to Get Data from the top menu. 
2.	Select SQL Server
3.	Enter the Server name and optionally enter the Database name.
4.	Select the Database Objects.
5.	Load the data. Optionally, you could Transform and then load the data.
Figure 7 shows the steps outlined above.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod7Figures/Figure7.png)

### Drill Through
The steps to set up HW7_Drill_Through_Unemployment **Figure 8**:
1.	**Duplicated the existing page in order to bring the navigation pane formatting:**  
o	Renamed the new page to HW7_Drill_Through_Unemployment.  
o	Added visuals (cards, matrix, map) which are relevant to the project.  
2.	**Configure Drill-through for the HW7_Drill_Through_Unemployment Page:**  
o	Under Visualizations, select Drill Through from the drop-down list.  
3.	**Drill-through Pane Figure 9:**  
o	The Drill Through pane is located on the right side of the screen under Visualization.  
o	Added the datapoints (Country, Confirmed, Fact Covid Unemployment) that are also used in the visuals that I want to drill through. The visuals are in the Worldwide tab.  
4.	**Set Up Filters:**  
o	Since the goal is to be able to drill through by county. Specifically, The United States selected Country from the Drill Through pane, expanded the filters and selected United States. This ensures that when you drill through to this page, the visuals are specific to the country I selected.  
5.	**The Back Button:**  
o	By default, Power BI creates a back button visual as shown in **figure 8** that allows users to return to the original source report page.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod7Figures/Figure8.png)

**Figure 9** shows the drill through result. When the user selects United States from Worldwide Totals Top 10 visual from Worldwide tab, then the option to Drill through and the page where the details are located which in this case is HW7_Drill_Through_Unemployment.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod7Figures/Figure9.png)

### Worldwide
**Figure 10** shows the group of visuals in the HW7_Worldwide tab of the dashboard report. The visuals include a Table depicting Worldwide Totals Top 10, two Slicers with Country and State dropdowns and Stacked Area Chart depicting the Covid Cases Confirmed with Unemployment for the United States only. The Covid Cases Confirmed with Unemployment Claims United States visual is filtered by Country = United States, and Covid Cases > 0. The Country and State slicers will not affect this visual.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod7Figures/Figure10.png)

## Summary
To recap, in this module I developed one Power BI dashboard and performed two SQL quizzes. The Power BI dashboard includes features such as Drill through, bookmarks, slicers, filters among others. The data used for the dashboard is from Black_Unemployment.


