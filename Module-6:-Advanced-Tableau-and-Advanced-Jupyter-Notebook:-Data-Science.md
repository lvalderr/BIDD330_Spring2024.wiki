Luis Valderrama  
May 8, 2024  
BIDD 330 A Sp 24  
HW6  

# Advanced Tableau

## Intro
Creating an effective dashboard involves more than just visualizing data; it’s about telling a compelling story. A well-designed dashboard provides actionable insights, facilitates decision-making, and enhances user experience. This document covers the components of an intermediate dashboard designed in Tableau, including connection, and building the data model, visualization of the data by utilizing table calculations, trend charts and benchmarking with level of detail expressions (LOD).  

## Creating the Tableau Desktop Application Dashboard
### Establishing the Connection
The first step is to set up a connection to the MS SQL Server and the database to which in this case is Black_Unemployment. Enter the required general information as shown in **figure 1**. Also shown in **figure 1** is the type of connection which is extract and it will update the data every time it is refreshed.  

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod6Figures/Figure1.png)

### Building the Relationship Data Model
Once the connection is established then the dimension tables and fact table are added to the Tableau canvas to form the Multi-table Data Model as shown in **figure 2**. This Multi-table Data Model will be utilized to develop the dashboard. Note that there will be three extraction methods that will be covered later in this document. The extraction layers will be Relationship Extract, Physical Extract and Logical Extract. 

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod6Figures/Figure2.png)

# Summary
To recap, effective dashboard development involves more than just visualizing data; it’s about telling a compelling story that provides actionable insights, facilitates decision-making, and enhances user experience. As seen in this document, the visuals elected for this project include trend charts, bar charts, maps, and line charts as well as benchmarking with level of detail expressions (LOD).
