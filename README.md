# HEALTHCARE-DATA-ANALYSIS-PROJECT

## PROJECT OVERVIEW

Healthcare data plays an important role in understanding health conditions, monitoring treatment outcomes and evaluating healthcare expenditure. However, raw data can be difficult to interpret without proper analysis and visualisation.
This project involved analysing a healthcare dataset using Microsoft Power BI to develop an interactive dashboard that presents meaningful information about health conditions, patient demographics, treatment distribution, treatment costs and treatment outcomes.
The dashboard was designed to make healthcare information easier to understand through interactive charts, key performance indicators (KPIs), slicers, navigation buttons and bookmarks.
The final dashboard consists of three pages: Health Overview, Treatment and Cost Analysis, and Report Support and Contacts.

## PROJECT OBJECTIVES

The major objectives of this project includes to:
1. Analyse healthcare records and identify meaningful patterns in the dataset.
2. Examine the distribution of health conditions across different age groups, genders and regions.
3. Evaluate treatment distribution and compare treatment costs.
4. Analyse patient treatment outcomes, including improved, stable and worsened cases.
5. Develop an interactive Power BI dashboard for effective data exploration and presentation.
6. Apply appropriate visualisation techniques, slicers, bookmarks and navigation buttons to improve the user experience.

## DATASET DESCRIPTION

<a href="https://github.com/Fidenwa/HEALTHCARE-DATA-ANALYSIS-PROJECT/blob/main/Health_Dataset.csv">DATA SET USED</a>

The dataset was examined and used as the foundation for the analysis and visualisations presented in the dashboard.

<img width="826" height="529" alt="HEALTH TABLE" src="https://github.com/user-attachments/assets/cfb42f43-103e-44d1-9076-67cc350fdd30" />

Figure 1: Structure and fields of the healthcare dataset.

## TOOLS AND TECHNOLOGIES USED

The following tools and features were used in completing the project:

- Microsoft Power BI Desktop: For data preparation, analysis, visualisation and dashboard development.
- Power Query Editor: For inspecting and preparing the dataset.
- DAX (Data Analysis Expressions): For creating calculated measures and key performance indicators.
- Power BI Visualisations: For presenting information through charts, cards and other visual elements.
- Slicers: For filtering dashboard information interactively.
- Bookmarks: For creating a reset-filter experience.
- Page Navigator: For moving easily between dashboard pages.

## DATA ANALYSIS AND DAX MEASURES

DAX measures were created to calculate important performance indicators and support the analysis.

The measures included:

Total Records

Total Records = COUNTROWS('Health')

Total Treatment Cost

Total Treatment Cost = SUM('Health'[Treatment Cost])

Average Treatment Cost

Average Treatment Cost = AVERAGE('Health'[Treatment Cost])

Improved Cases

Improved Cases =
CALCULATE(
    [Total Records],
    'Health'[Outcome] = "Improved"
)

Improved Rate

Improved Rate =
DIVIDE(
    [Improved Cases],
    [Total Records],
    0
)

Additional measures were created to calculate worsened and stable cases.

These calculations provided the numerical foundation for the dashboard's KPIs and visualisations.

## DASHBOARD DESIGN AND IMPLEMENTATION

The dashboard was developed across three pages to organise the analysis and make the information easy to navigate.

### PAGE ONE: HEALTH OVERVIEW

The first page provides a general overview of the healthcare dataset and highlights key information.

It contains four KPI cards:

- Total Health Records: 100
- Total Treatment Cost: 5,138,198
- Average Treatment Cost: 51,381.98
- Improved Rate: 29%

Five visualisations were developed:

1. Cases by Health Condition – showing the distribution of recorded health conditions.
2. Cases by Age Group – showing the distribution of cases across age categories.
3. Cases by Gender – comparing male and female records.
4. Cases by Region – showing the distribution of records across geographical regions.
5. Treatment Outcomes – displaying the distribution of improved, stable and worsened cases.

Four slicers were also included: Date, Health Condition, Gender and Region.

A Reset Filters button was connected to a bookmark to allow users to restore the original dashboard view.

<img width="891" height="503" alt="Health_Overview" src="https://github.com/user-attachments/assets/d8d95b0d-22ea-46e5-bb8e-7b7663d7c9eb" />

Figure 2: Health Overview dashboard page.

### PAGE TWO: TREATMENT AND COST ANALYSIS

The second page focuses on treatment distribution and healthcare expenditure.

It contains three visualisations:

1. Average Treatment Cost by Condition – compares the average cost associated with different health conditions.
2. Treatment Distribution by Condition – uses a stacked column chart to show how the five treatment categories are distributed across health conditions.
3. Average Treatment Cost by Outcome – compares average treatment costs across different treatment outcomes.

Three dropdown slicers were included:

- Age Group
- Treatment
- Outcome

A Reset Filters button was also created using a bookmark, allowing users to clear their selections and return to the default view.

<img width="891" height="502" alt="Treatment_Cost_Analysis" src="https://github.com/user-attachments/assets/cf6efb7e-d504-4ba4-9a5d-35bbbcf369b3" />

Figure 3: Treatment and Cost Analysis dashboard page.

### PAGE THREE: REPORT SUPPORT AND CONTACTS

The third page provides contact information for users who may require assistance, clarification or technical support when using the dashboard.

The page contains:

- A clear report support heading.
- The report owner's name.
- Email address and telephone number.
- Guidance on the information users should provide when reporting an issue.
- Dataset refresh frequency, indicated as weekly.
- Dashboard navigation for easy movement between pages.

This page improves the accessibility and usability of the dashboard by providing a clear channel for enquiries and support.

<img width="890" height="502" alt="Report_support" src="https://github.com/user-attachments/assets/71a7e2fd-fb46-4192-a155-307049b794d6" />

Figure 4: Report Support and Contacts page.

## KEY FINDINGS AND INSIGHTS

The analysis produced the following findings:

1. Total Health Records: The dataset contains 100 healthcare records.
2. Gender Distribution: The records are evenly distributed, with 50 female and 50 male records.
3. Treatment Outcomes: A total of 29 cases recorded an improved outcome, representing an improvement rate of 29%.
4. Regional Distribution: The rural region accounts for 37 records.
5. Stable Outcomes: A total of 37 cases recorded a stable outcome.
6. Health Conditions: Seven distinct health conditions were identified in the dataset.
7. Diabetes Cases: Diabetes accounts for 20 records.
8. Treatment Expenditure: The total treatment cost is 5,138,198, while the average treatment cost is 51,381.98.

These findings demonstrate how data visualisation can help users identify patterns and understand the distribution of healthcare records.

## INTERACTIVE FEATURES

Several interactive features were incorporated to improve dashboard navigation and usability.

Slicers: Users can filter the information based on dates, health conditions, gender, regions, age groups, treatments and outcomes.

Bookmarks: Reset Filters buttons were created on the first and second pages to restore the default dashboard view.

Page Navigation: A Page Navigator was incorporated to enable users to move between the three dashboard pages without manually switching tabs.

Interactive Visualisations: The charts respond to user selections, allowing users to explore relationships and patterns within the dataset.

## PROJECT OUTCOME

The project successfully transformed a raw healthcare dataset into an interactive three-page Power BI dashboard.

The dashboard presents healthcare records in a structured and visually accessible format. It enables users to examine health conditions, compare demographic distributions, evaluate treatment costs and explore treatment outcomes.

The project also provided practical experience in data preparation, DAX calculations, data visualisation, dashboard design and interactive reporting using Microsoft Power BI.

## CONCLUSION

This project demonstrates the importance of data analysis and visualisation in understanding healthcare information.

By using Microsoft Power BI, the healthcare dataset was transformed into an interactive dashboard that presents meaningful findings and supports easier exploration of the available information.

The completed dashboard provides a foundation for further healthcare data analysis and demonstrates how business intelligence tools can be applied to organise, interpret and communicate data effectively.

## PROJECT FILES

The GitHub repository should contain the following materials:

- Power BI dashboard file (".pbix").
- Healthcare dataset, where sharing is permitted.
- Dashboard screenshots.
- Project documentation ("README.md").

## AUTHOR

Alozie Fidelis Onyekachi

Data Analysis | Power BI | Data Visualisation

Project: Healthcare Data Analysis and Interactive Dashboard

Tools: Microsoft Power BI, Power Query and DAX

---

_Disclaimer: This project is intended for educational and analytical purposes. The findings are based on the supplied dataset and should not be interpreted as clinical advice or as evidence of medical effectiveness._

