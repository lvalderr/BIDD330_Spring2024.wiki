Luis Valderrama  
May 8, 2024  
BIDD 330 A Sp 24  
HW6  

# Advanced Tableau

## Intro
Creating an effective dashboard involves more than just visualizing data; it’s about telling a compelling story. A well-designed dashboard provides actionable insights, facilitates decision-making, and enhances user experience. This document covers the components of an intermediate dashboard designed in Tableau, including connection, and building the data model, visualization of the data by utilizing table calculations, trend charts and benchmarking with level of detail expressions (LOD), as well as dynamic Parameters and Filtering.  

## Creating the Tableau Desktop Application Dashboard
### Establishing the Connection
The first step is to set up a connection to the MS SQL Server and the database to which in this case is Black_Unemployment. Enter the required general information as shown in **figure 1**. Also shown in **figure 1** is the type of connection which is extract and it will update the data every time it is refreshed.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod6Figures/Figure1.png)

### Building the Relationship Data Model
Once the connection is established then the dimension tables and fact table are added to the Tableau canvas to form the Multi-table Data Model as shown in **figure 2**. This Multi-table Data Model will be utilized to develop the dashboard. Note that there will be three extraction methods that will be covered later in this document. The extraction layers will be Relationship Extract, Physical Extract and Logical Extract. 

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod6Figures/Figure2.png)

## Data Visualization
In this assignment I created a series of measures, filters and parameters to better slice and dice the data.  

### Compound Filter
In this example I applied filters for State (Admin_Region_1) and County (Admin Region 2), followed by a parameter filter for distance from the benchmark which in this case is King County and compounded the filter with a State Parameter to elect Washington State in this case. **Figure 3** shows the filters including parameter filters.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod6Figures/Figure3.png)

The filter set up applies to the three visuals shown in **figure 4**. The name of the visuals are: Farthest Counties to King County, Cumulative Cases and Death Rates, Deth Rate Farthest Counties to Parameter County. The three visuals are integrated into one dashboard named HW6_Compound_Filter.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod6Figures/Figure4.png)

### Parameters
There are two primary parameters in this project, one is the Display Level parameter which targets State and County levels while the State parameter is a freeform parameter where the user can enter the name of any state as shown in **figure 5**.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod6Figures/Figure5.png)

The State Parameter is applied to the visual under Actions. **Figure 6** shows the Action for State Parameter which displays the name of the dashboard, sheet, source field among other items  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod6Figures/Figure6.png)

The **Display Level Parameter** is applied to the visual under Actions. **Figure 7** shows the Action for **Display Level Parameter** which displays the name of the dashboard, sheet, source field among other items.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod6Figures/Figure7.png)

After all drill down filters, parameters and actions are set, the user can select one of the states form the **Confirmed Cases by State** visual to drill to county level on the **Worst 5 Quarters by State** as well as the map visuals as these three visuals are interconnected in the dashboard named **HW6_Parameters **as shown below in **figure 8**.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod6Figures/Figure8.png)

## Summary
To recap, effective dashboard development involves more than just visualizing data; it’s about telling a compelling story that provides actionable insights, facilitates decision-making, and enhances user experience. As seen in this document, the visuals elected for this project include trend charts, bar charts, maps, and line charts as well as benchmarking with level of detail expressions (LOD). The dashboard employs the use of dynamic Parameters and Filtering.
