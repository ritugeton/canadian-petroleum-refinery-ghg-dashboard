**Canadian Petroleum Refinery GHG Dashboard**

Project Overview
This Power BI dashboard analyzes greenhouse gas (GHG) emissions reported by Canadian petroleum refineries under Environment and Climate Change Canada's Greenhouse Gas Reporting Program (GHGRP) between 2004 and 2024.

The project provides facility-level, parent-company-level, provincial, and historical emissions analysis through an interactive Power BI reporting solution.
________________________________________
**Business Objective**

The objective of this project is to:

•	Monitor refinery greenhouse gas emissions trends

•	Compare emissions across facilities and parent companies

•	Analyze geographic distribution of emissions

•	Provide transparency into ownership structures

•	Validate reported emissions through methodology and governance checks
________________________________________
**Dataset**
Source:
Environment and Climate Change Canada (ECCC) Greenhouse Gas Reporting Program (GHGRP)

**Dataset:**

GHGRP Facility Greenhouse Gas Data

Coverage

Metric	Value

Years	2004-2024

Facilities	23

Parent Groups	19

Records	342

Total Emissions	370.72 Mt CO₂e
________________________________________
**Data Model**

The report follows a star schema design.

Fact Table

•	Fact_Emissions

Dimension Tables

•	Dim_Year

•	Dim_Province

•	Dim_Facility

•	Dim_Company

Relationships

Dim_Company

      |
Dim_Facility

      |
Fact_Emissions

     /      \
Dim_Year   Dim_Province
________________________________________
**Report Pages**

1. Overview
   
Key performance indicators and sector-level emissions summary.

Features:

•	Total emissions

•	2024 emissions

•	Facility count

•	Parent company rankings

•	Provincial emissions distribution

•	Facility emissions leaderboard
________________________________________
2. Facility Drilldown
   
Facility-level emissions analysis.

Features:

•	Parent Group slicer

•	Facility ranking

•	Historical trends

•	Facility comparison analysis
________________________________________
3. Methodology & Governance
   
Documentation of project assumptions and validation checks.

Features:

•	Data quality verification

•	Ownership mapping methodology

•	Benchmark reconciliation

•	Data model documentation

•	Project limitations
________________________________________
4. Parent Company Analysis
   
Parent-company emissions performance.

Features:

•	Parent company ranking

•	Emissions trend analysis

•	Treemap contribution view

•	Dynamic visual titles using DAX
________________________________________
**DAX Highlights**

Emission Index

Emission Index =
DIVIDE(
    [Total Emissions],
    [2017 Emissions]
) * 100

2024 Facility Count

2024 Facility Count =
CALCULATE(
    [Facility Count],
    Dim_Year[Year] = 2024
)

Dynamic Parent Titles

Parent Ranking Title =
IF (
    HASONEVALUE ( Dim_Company[Parent Group] ),
    SELECTEDVALUE ( Dim_Company[Parent Group] ) & " Emissions Ranking",
    "Parent Company Emissions Ranking"
)
________________________________________
**Screenshots**
Overview
<img width="939" height="533" alt="image" src="https://github.com/user-attachments/assets/07d3625f-2f6a-46ab-98f0-5f58a875db96" />

Facility Drilldown
<img width="929" height="539" alt="image" src="https://github.com/user-attachments/assets/f571be39-97dc-4957-87ba-2893caf9a69e" />

Methodology
<img width="928" height="535" alt="image" src="https://github.com/user-attachments/assets/60548a40-542c-4366-9d03-150a89e22848" />

Parent Company Analysis
<img width="927" height="538" alt="image" src="https://github.com/user-attachments/assets/148589c8-2d93-49b7-a420-f8706575b0ed" />

________________________________________
**Files Included**

Canadian_Petroleum_Refinery_GHG.pbix

If Power BI cannot locate the source file when opening the .pbix report, update the file path in the Power Query Source step to reference the dataset stored in the data directory.

Data/ PDGES-GHGRP-GHGEmissionsGES-2004-Present.xlxs

Data/ Map_ReportingCompany.xlxs

Data Source

The original GHGRP dataset used by this report is included in the data folder.


After cloning or downloading the repository, open the PBIX file and update the Power Query Source step (or DataFolder parameter) to point to the dataset location on your local machine.
________________________________________
**Tools Used**

•	Microsoft Power BI Desktop
•	Power Query
•	DAX
•	Microsoft Excel
•	Environment and Climate Change Canada (ECCC) Data
________________________________________
**Key Learnings**

•	Dimensional data modeling
•	Star schema design
•	DAX calculations and time analysis
•	Dynamic report design
•	Ownership mapping and hierarchy management
•	Data validation and governance practices
________________________________________
Author

Ritu Khimasiya

Senior Engineer - Piping | Aspiring Data Analyst / Power BI Developer
