Luis Valderrama  
April 11, 2024  
BIDD 330 A Sp 24  
HW2  

# Introduction to Tableau

## Intro
In the dynamic world of business intelligence, choosing the right tool can significantly impact data analysis and decision-making. **Power BI** and **Tableau** stand out as two prominent players, each with its unique strengths. This document addresses some of the basic differences between Power BI and Tableau in addition to some interesting subjects regarding visualization I recently explored in [StoryTellingWithData.com](https://www.storytellingwithdata.com/blog) blog.

## What I Learned from Developing Tableau Dashboard
### Connection
The first step is to set up a connection to the MS SQL Server and the database to which in this case is Black_Unemployment. Enter the required general information as shown in **figure 1**. Also shown in figure 1 is the type of connection which is extract and it will update the data every time it is refreshed.

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod2Figures/Figure1.png)

### Data Model
Once the connection is established then the dimension tables are joined with fact tables as shown in **figure 2**.

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod2Figures/Figure2.png)

### Measures
There were two measures created for this project. One is count of FactCovidKey and count of FactUnemploymentKey. The syntax is shown in **figure 3**.

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod2Figures/Figure3.png)

### Deployment
As shown in **figure 4**, go to file/Export Packaged Workbook and save in the Deploy folder. The file will have a file type .twbx which is a zipped archive that bundles together the following:  
1.	The original .twb file (with selections and layout).
2.	The data source(s) used by the workbook (extracts or live connections).
3.	Any other external files associated with the workbook (such as background images).

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod2Figures/Figure4.png)

## Questions for Guest Speaker
1.	Why is data visualization important?
2.	What is the primary difference between Tableau and traditional BI tools?
3.	What criteria should be considered when selecting a visualization solution? 
4.	In your experience, which formula expression language, DAX/MDX is user-friendly, and efficient?
5.	Between Power BI and Tableau, which performs better with large data size, and complex measures?

## Blog Overview
The three topics reviewed in [StoryTellingWithData.com](https://www.storytellingwithdata.com/blog) blog include: _It’s Okay to Use Multiple Graphs, Order In The Sort,_ and _Use Color To Focus or To Compete for Attention_.  

### It’s Okay to Use Multiple Graphs
Blog topic by Alex Velez, posted April 09, 2024. Highlights:
1.	Use multiple graphs instead of packing several series into a single chart.
2.	Removing visual clutter such as multiple colors, data labels, legends, gridlines, and lack of alignment.
3.	Having fewer series makes each graph simpler to understand.
4.	An important consideration when multiple graphs are shown together is to visually connect them, so the reader understands how they relate.  

In my opinion, using multiple graphs instead of compiling everything into a single or few charts offers clarity and focus, narrative structure, easier  processing, and design flexibility.

### Order In the Sort
Blog topic by Mike Cisneros, posted March 19, 2024. Highlights:
“Although it’s often suggested that categorical data can be sorted and displayed in any order, it’s worth taking the time to think through the chosen layout. By considering any natural or commonly understood ordered relationships among our categories, and weighing those against the message we want our audience to come away with, we’ll be able to select the ideal sort order for our chart and avoid any unnecessary or unintentional confusion”.   

In my opinion, sorting data in charts offers valuable insight and benefits such as clarity and comparison, helping identify trends over time, highlight top and bottom performers, compare categories or groups, enhance readability, and identify outliers.

### Use Color to Focus or to Compete for Attention
Blog topic by Mike Cisneros, posted March4, 2024. Highlights:
There are several ways to capture attention, the two techniques found to be most effective are to **employ words more thoughtfully, and more liberally, in support of our graphs**; and **apply color more sparingly but intentionally to make the important elements of the visual stand out**.

In my opinion, color plays a pivotal role in data visualization. Colors evoke emotion, build connections with the audience, create a story, highlight important aspects of the data, influences perception and depth, makes the data stand out. Note that colors can also be a limitation for individuals with color blindness. It is important to take this into consideration and consider using shapes as an alternative.  

## Differences between Power BI and Tableau
**Table 1** below shows a contrast of the basic differences between Power BI and Tableau.

![](https://github.com/lvalderr/BIDD330_Spring2024/blob/main/BIDD330Mod2Figures/Table1.png)

## Summary
To recap, these insights highlight the power of data visualization. Using multiple graphs enhances clarity, sorting data aids in identifying trends, and color choices can either focus attention or compete for it. As we explore these concepts, we gain valuable tools for effective communication through visual storytelling. In the dynamic world of business intelligence, choosing the right tool can significantly impact data analysis and decision-making. Power BI and Tableau stand out as two prominent players, each with their unique strengths.