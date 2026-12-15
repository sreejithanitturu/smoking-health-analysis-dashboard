# Smoking and Health Analysis Dashboard

An interactive Power BI report created as part of my AI/ML internship at Sapphire IQ. It explores smoking habits, recorded health conditions, and health indicators across patient demographics.

Built by **Sreejitha Nitturu** using **Microsoft Power BI Online on macOS**.

## View the dashboard

[Open the dashboard PDF](Smoking%20and%20Health%20Analysis%20Dashboard.pdf)

The PDF provides a static view of the three report pages. The Power BI report includes synchronized Gender, Region, and Age Group slicers.

## Dataset

The supplied project dataset contains 10,000 unique patients and 15 fields, including smoking status, daily cigarette consumption, years smoked, recorded organ category, health condition, cholesterol, and blood pressure.

## Patient KPIs

| Metric | Unfiltered total |
|---|---:|
| Total patients | 10,000 |
| Current smokers | 3,015 |
| Patients with a recorded organ category | 7,227 |
| Patients with a recorded health condition | 5,772 |

The recorded-organ KPI excludes “No Recorded Organ Condition”. The recorded-condition KPI excludes “No Diagnosed Condition”.

## Report pages

### Overview

- Four patient KPI cards
- Patient distribution by smoking status
- Average cigarettes per day by smoking status
- Gender, Region, and Age Group slicers

![Overview](Overview.png)

### Health Analysis

- Recorded health conditions by organ
- Average cholesterol by blood-pressure category

The organ chart includes patients with both a recorded organ category and a recorded health condition.

![Health Analysis](Health-Analysis.png)

### Demographics and Exposure

- Current smokers by age group
- Recorded health conditions by estimated smoking exposure
- An explanatory note about exposure estimates

![Demographics and Exposure](Demographics-and-Exposure.png)

## Calculations and assumptions

### Age groups

Patients are grouped into 18–29, 30–44, 45–59, and 60+. The DAX also handles missing ages and ages below 18. A separate numeric sort column keeps the groups in order.

### Blood-pressure categories

The dashboard uses three simplified categories based on American Heart Association thresholds.

| Category | Rule |
|---|---|
| Lower Range | Systolic below 120 and diastolic below 80 mmHg |
| Elevated | Systolic 120–129 and diastolic below 80 mmHg |
| High | Systolic at least 130 or diastolic at least 80 mmHg |

Missing readings are assigned to Unknown.

[Blood-pressure category reference](https://www.heart.org/en/health-topics/high-blood-pressure/understanding-blood-pressure-readings/)

### Estimated smoking exposure

Estimated pack-years = (cigarettes per day ÷ 20) × years smoked.

This assumes 20 cigarettes per pack and that recorded daily consumption represents average consumption over the smoking years.

Exposure groups are 0, greater than 0 to less than 10, 10 to less than 20, and 20+ pack-years. These bands were chosen for exploratory comparison.

Every former smoker in the supplied dataset has zero recorded cigarettes per day. Historical consumption is unavailable, so former smokers are assigned to Unknown exposure.

[Pack-year definition](https://www.cancer.gov/publications/dictionaries/cancer-terms/def/pack-year)

## Findings

- Current smokers account for 30.15% of patients.
- Former smokers account for 27.22%.
- Patients who never smoked account for 42.63%.
- The 60+ age group has the largest current-smoker count in the unfiltered report. Comparing smoking prevalence across age groups would also require each group’s total patient count.
- Average cholesterol values are visually similar across the three blood-pressure categories.

## Interpretation

This report is intended for educational and exploratory analysis. It does not establish medical diagnoses or prove that smoking causes specific health conditions.

The exposure chart displays counts of recorded conditions. Group sizes differ, so bar heights alone do not establish differences in health risk.

## Tools and skills

- Microsoft Power BI Online
- DAX measures and calculated columns
- Data visualization and aggregation
- Visual-level filtering
- Synchronized slicers
- Dashboard interpretation and documentation
