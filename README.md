# Road Traffic Accidents in Egypt (2022 to 2025)

An end-to-end data analytics and business intelligence project that turns raw road-accident statistics into a clean dimensional model, a SQL analysis layer and interactive dashboards.

> **Team project** built during the NTI Data Analytics training (in collaboration with ITIDA, Summer 2026). **My part: the SQL analysis** (database design and analysis queries in [`sql/road_accident_analysis.sql`](sql/road_accident_analysis.sql)). The rest of the pipeline was built by the team, credited below. The original team repository is [R0zanAmr/NTI-Road-Traffic-Accidents](https://github.com/R0zanAmr/NTI-Road-Traffic-Accidents).

![Power BI landing page](dashboards/powerbi_landing_page.png)

## The question

Road accidents are a public-safety problem, but the numbers sit in separate tables with different levels of detail: accidents by month, by age, by gender, by road user, by vehicle, plus population and ambulance coverage. The goal was to put them in one model so that any of them can be compared across **governorates and years**.

## At a glance

| | 2024 | 2025 | Change |
|---|---:|---:|---:|
| Injuries | 76,362 | 84,553 | +10.7% |
| Deaths | 5,260 | 5,829 | +10.8% |

Over 2022 to 2025 the dashboard shows about **288K injuries** and **25K deaths**.

## Key findings (as reported by the team)

- **Dakahlia** had the most injuries of any governorate in 2025: **17,975**. Across 2022 to 2025 it also has the highest total, about 60K.
- **October 2025** had the most injuries (**8,245**). **March 2025** had the most deaths (**583**).
- Men account for roughly **81%** of injuries.
- Outcomes differ clearly by age group, road-user type and vehicle type, which the dashboard lets you filter and compare.

## Data

- **Source:** official statistics from the Central Agency for Public Mobilization and Statistics (**CAPMAS**): accident reports for 2022 to 2025 and population data. The model also includes ambulance coverage by governorate.
- The raw files are PDFs published by CAPMAS and are not included here because of their size. [`data/DIRTY_Data.xlsx`](data/DIRTY_Data.xlsx) is the raw extract before cleaning and [`data/Cleaning_Data_and_Excel_Dashboard.xlsx`](data/Cleaning_Data_and_Excel_Dashboard.xlsx) is the cleaned workbook with the Excel dashboard.

## Workflow

1. **Collect and organize** the accident, population and ambulance data.
2. **Clean and standardize** in Power Query and Python: column names, data types, governorate names and categories, missing or inconsistent values, unnecessary fields.
3. **Model** the data as a **Galaxy Schema (fact constellation)**, because several fact tables share the same dimensions at different grains.
4. **Analyze** with SQL (MySQL).
5. **Visualize** in Excel and Power BI.

## Data model

Seven dimensions shared by seven fact tables:

| Dimensions | Facts |
|---|---|
| `Dim_Governorate`, `Dim_Year`, `Dim_Month`, `Dim_Gender`, `Dim_Age`, `Dim_Road_User`, `Dim_Vehicle` | `Fact_Monthly`, `Fact_Age`, `Fact_Gender`, `Fact_RoadUser`, `Fact_Vehicle` (injuries and deaths), `Fact_Population`, `Fact_Ambulance` |

Every accident fact is keyed by governorate and year, so the tables can be filtered together.

## SQL analysis

[`sql/road_accident_analysis.sql`](sql/road_accident_analysis.sql) creates the schema and runs the analysis in MySQL:

- Creates the database, the dimension tables and the fact tables, then checks row counts on every table.
- **17 analysis queries**: total injuries and deaths and total casualties; by year; by month, including the highest and lowest month; by governorate, and by governorate and year; the top governorates; population by governorate and year; **death rate and injury rate per 100,000 people**; by age group; by gender; by road user; by vehicle type; ambulances and ambulance points by governorate.

## Python cleaning

[`python/python_cleaning.ipynb`](python/python_cleaning.ipynb) (written for Google Colab) loads the Excel sheets (age group, months, gender, road user, vehicle and others), then checks data types, null values and unique category values, standardizes column names, trims text columns, validates the numeric columns, and exports a cleaned workbook.

## Dashboards

**Excel dashboard** (cleaning, Power Pivot model and slicers)

![Excel dashboard](dashboards/excel_dashboard.png)

**Power BI dashboard** (4 pages, file: [`powerbi/Traffic_Pulse_report.pbix`](powerbi/Traffic_Pulse_report.pbix))

![Power BI dashboard](dashboards/powerbi_dashboard.png)

## Tools

| Tool | Used for |
|---|---|
| Excel, Power Query, Power Pivot | Storage, cleaning, modeling and the Excel dashboard |
| Python (Pandas) | Data cleaning |
| MySQL | Database design and SQL analysis |
| Power BI | Interactive dashboards |

## Repository structure

```text
├── sql/          road_accident_analysis.sql
├── python/       python_cleaning.ipynb
├── powerbi/      Traffic_Pulse_report.pbix
├── data/         DIRTY_Data.xlsx, Cleaning_Data_and_Excel_Dashboard.xlsx
├── dashboards/   screenshots of the Excel and Power BI dashboards
└── docs/         project_documentation.docx, final_presentation.pptx
```

## Team

Fares Mohamed · Veny Joseph · Rozan Amr · **Ahmed Samir** · Mohamed Khaled
Instructor: Eng. Shahd Ezzat · NTI Data Analytics training, with ITIDA.
