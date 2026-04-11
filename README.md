# Manufacturing-efficiency-analysis
Analyze machine and operation performance to identify inefficiencies in manufacturing processes.


Manufacturing Efficiency Analysis

Objective

The goal of this project was to analyze manufacturing performance across different machines and operation types in order to identify inefficiencies and potential improvement areas.

Project Overview

-This analysis focuses on key operational metrics such as processing time and energy consumption to evaluate efficiency across machine-operation combinations.

-The project follows a data-driven approach:

-Exploratory data analysis in Python KPI definition and validation Visualization and insight generation in Power BI

Key Findings

-Drilling operations consistently show lower efficiency across multiple machines 

-No significant increase in failure or delay rates was observed for drilling 

-This indicates that the issue is not related to quality or scheduling

Conclusion:

The inefficiency is likely caused by process execution issues, not by machine reliability or job outcomes.


Analytical Approach

-Data exploration and validation (Python – Pandas)

-Hypothesis testing using correlation analysis

-Identification of unreliable variables (e.g. material usage ambiguity)


Redefinition of efficiency KPI based on:

-Processing Time

-Energy Consumption


Aggregation and comparison across:

-Machines

-Operation types

-Validation using job status distribution (Completed / Delayed / Failed)
Dashboard


<img width="945" height="528" alt="image" src="https://github.com/user-attachments/assets/110439dd-344a-4759-a99a-8f9f52a12adc" />


The Power BI dashboard provides:

-Overall and segmented efficiency KPIs

-Machine performance comparison

-Efficiency by operation type

-Machine × Operation heatmap

-Job status distribution

-Delay rate analysis

 
Tools Used

-Python (Pandas, basic analysis)

-Power BI (data visualization & KPI tracking)

-DAX (calculated columns and measures)

