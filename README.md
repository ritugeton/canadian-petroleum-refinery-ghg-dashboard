# Canadian Petroleum Refinery GHG Dashboard

A Power BI report on greenhouse gas (GHG) emissions reported by Canadian petroleum refineries to Environment and Climate Change Canada's (ECCC) Greenhouse Gas Reporting Program (GHGRP), 2004–2024.

> Independent personal project built on public data. It is not affiliated with, and does not represent, any employer or company named in the data.

## Screenshots

**Overview**

<img width="939" height="533" alt="Overview page" src="https://github.com/user-attachments/assets/07d3625f-2f6a-46ab-98f0-5f58a875db96" />

**Facility Drilldown**

<img width="929" height="539" alt="Facility Drilldown page" src="https://github.com/user-attachments/assets/f571be39-97dc-4957-87ba-2893caf9a69e" />

**Methodology**

<img width="928" height="535" alt="Methodology page" src="https://github.com/user-attachments/assets/60548a40-542c-4366-9d03-150a89e22848" />

**Parent Company Analysis**

<img width="927" height="538" alt="Parent Company Analysis page" src="https://github.com/user-attachments/assets/148589c8-2d93-49b7-a420-f8706575b0ed" />

## Key findings

- Reported emissions from these facilities fell **19.1%**, from 20.54 Mt CO₂e in 2004 to 16.62 Mt in 2024 (the set of reporting facilities changed over the period).
- 2024 vs 2017 (the index base year): **-4.0%**.
- In 2024, the largest parent groups were **Imperial Oil (4.03 Mt)**, **Suncor Energy (3.46 Mt)** and **Irving Oil (2.96 Mt)**.
- The top three facilities (Irving Oil Refinery, Co-op Refinery Complex, Imperial Oil Strathcona) made up **38.3%** of 2024 emissions.

## Coverage

| Metric | Value |
|---|---|
| Years | 2004–2024 (21) |
| Facilities (unique GHGRP IDs) | 23 (18 reported in 2024) |
| Parent groups | 19 |
| Facility-year records | 342 |
| Total emissions, all years | 370.72 Mt CO₂e |
| Scope | NAICS 324110, Petroleum Refineries, as classified by ECCC |

## Report pages

1. **Overview**: total emissions, emissions by facility, emissions by reporting year, and emissions by province.
2. **Facility Drilldown**: slicers for parent group and facility; cards for total emissions, latest emission index, facility rank and facility share; trend lines for emissions and the emission index; facility comparison bar chart.
3. **Methodology**: source, scope, ownership-mapping rule, data-quality checks, limitations, and the reconciliation to ECCC's published figures.
4. **Parent Company Analysis**: parent-group ranking, emissions trend by parent group, treemap of contribution, and cards for total emissions, facility count, 2024 emissions and parent-company count.

## Data model

Star schema with one fact table and four dimensions. All relationships are one-to-many with single-direction filtering.

```
  Dim_Year ───────┐
  Dim_Province ───┤
  Dim_Facility ───┼──►  Fact_Emissions
  Dim_Company ────┘
```

| Dimension | Key | Fact column |
|---|---|---|
| Dim_Year | Year | Reference Year |
| Dim_Province | Province | Facility Province or Territory |
| Dim_Facility | GHGRP ID | GHGRP ID |
| Dim_Company | Parent Group | Parent Group |

Measures live in a dedicated `_Measures` table.

## Data issues found and how they were handled

| Issue | Handling |
|---|---|
| 33 facility names across only 23 GHGRP IDs (8 facilities were renamed over time) | Facilities are keyed on **GHGRP ID**; `Dim_Facility` shows the most recent reported name, so a renamed refinery appears once. |
| Name-based ownership mapping misattributed some facilities (for example, several Sarnia refineries) | Ownership is derived from each record's **Reporting Company**, mapped to a parent group through `Map_ReportingCompany.xlsx`, not from facility names. |
| Some reporting companies could not be confidently attributed to a larger group | They are kept as **standalone parent groups** rather than guessed. |
| Parent group reflects the company reporting in that year | A facility can move between groups when it is sold (for example, Burnaby). |
| A few small entries under NAICS 324110 are not conventional refineries (for example, Kerrobert Crude Oil Processing Facility) | Kept, because ECCC classifies them under this NAICS code. The report is scoped to that code. |
| Basic integrity checks | 342 records, no duplicate facility-years, no blank parent groups, 21 years of coverage. |

## Reconciliation to ECCC

ECCC's [2024 overview](https://www.canada.ca/en/environment-climate-change/services/climate-change/greenhouse-gas-emissions/facility-reporting/overview-2024.html) reports 157 Mt from facilities above 1 Mt (all sectors) and gives petroleum refineries about 8% of that.

| | Value |
|---|---|
| ECCC 2024, all sectors, facilities above 1 Mt (entered as a constant measure) | 157 Mt |
| This report: refinery facilities above 1 Mt in 2024 (8 facilities) | 12.63 Mt |
| Share | 8.0% |

This matches ECCC's published refinery share. The Methodology page shows the same figures.

## Key DAX measures

Column names are shortened here for readability; the report uses the full ECCC bilingual column names.

```dax
Total Emissions =
SUM ( Fact_Emissions[Total Emissions (tonnes CO2e) - excl. CO2bio] )

2024 Emissions =
CALCULATE ( [Total Emissions], Dim_Year[Year] = 2024 )

Emission Index =
VAR BaseYear  = 2017
VAR BaseValue = CALCULATE ( [Total Emissions], ALL ( Dim_Year ), Dim_Year[Year] = BaseYear )
RETURN DIVIDE ( [Total Emissions], BaseValue, BLANK () ) * 100

Facility Rank =
RANKX ( ALL ( Dim_Facility[Facility Name] ), [Total Emissions], , DESC )

2024 Emissions, Facilities > 1 Mt =
SUMX (
    FILTER ( VALUES ( Dim_Facility[GHGRP ID] ), [2024 Emissions] > 1000000 ),
    [2024 Emissions]
)

Share of ECCC >1 Mt Total % =
DIVIDE ( [2024 Emissions, Facilities > 1 Mt] / 1000000, [ECCC Benchmark Mt] )
```

## Repository contents

| File | Description |
|---|---|
| `Canadian_Petroleum_Refinery_GHG.pbix.pbix` | The Power BI report (open in Power BI Desktop) |
| `PDGES-GHGRP-GHGEmissionsGES-2004-Present.xlsx` | ECCC GHGRP facility data, sheet "GHG Emissions GES 2004-2024" |
| `Map_ReportingCompany.xlsx` | Reporting company → parent group mapping |

## How to open

1. Download the `.pbix` and the two `.xlsx` files into one folder.
2. Open the `.pbix` in Power BI Desktop.
3. If you get a data-source error, go to **Home → Transform data → Manage parameters**, set `DataFolder` to the folder containing the two `.xlsx` files (ending in a backslash, for example `C:\Projects\ghg\`), then **Close & Apply**.

## Source and attribution

Data: Environment and Climate Change Canada, Greenhouse Gas Reporting Program, facility-reported GHG data. Dataset page: <https://open.canada.ca/data/en/dataset/a8ba14b7-7f23-462a-bdbb-83b0ef629823>. Please check that page for the licence and terms of use.

## Limitations

- Emissions are self-reported by facilities to ECCC.
- Scope is NAICS 324110 as classified by ECCC, not every facility that processes crude oil.
- Biogenic CO₂ is reported separately by ECCC and is excluded from totals.
- Parent-group assignments follow the reporting company in each year, with unresolved cases left as standalone groups.
- The 157 Mt benchmark is a constant taken from ECCC's published overview; it is not calculated from the data.
- This is a data-analysis project and does not interpret regulatory compliance.

## Tools

Power BI Desktop, Power Query, DAX, Microsoft Excel.

## Author

Ritu Khimasiya | Senior Engineer (Piping) | Data validation, Excel automation and Power BI reporting
