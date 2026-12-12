# Hospital Emergency Room Analysis 🏥

A one-page report on emergency room patient flow, waiting times and satisfaction, from April 2019 to October 2020.

## Questions Answered

- How many patients visit, and how does volume change by month and year?
- How long do patients wait, and how satisfied are they?
- Which age groups and departments account for most visits?
- How do weekdays compare with weekends (Friday and Saturday)?

## Report Contents

- KPI cards: total patients, average wait time, average satisfaction score, % not rated
- Shares by gender, referral status and administrative appointment
- Visits by age group, referred department, month, year and weekday/weekend
- Race × age bucket matrix, switchable between wait time and satisfaction
- AM/PM slicer

## Data

`Hospital ER.csv`: 9,216 visits with date, patient ID, gender, age, race, satisfaction score, admin flag, wait time and department referral.

## Data Model

- **Calculated columns:** `Age Buckets`, `Age Group`
- **Calendar table:** `Data` (year, month, weekday, week type)
- **Field parameter:** switches between average wait time and average satisfaction
- **Key measures:** `Total Patients`, `Average Wait Time`, `Average Satisfaction score`, `% No Rating`, referral and gender percentages

```DAX
% No Rating =
VAR _NoRatings =
    CALCULATE ( [Total Patients], 'Patients Dataset'[patient_sat_score] = BLANK () )
RETURN
    DIVIDE ( _NoRatings, [Total Patients] )
```

> About 73% of visits have no satisfaction score, so read satisfaction results with caution.

## How to Open

1. Open `analysisPatientsHospital.pbix` in Power BI Desktop.
2. Point the data source to your local copy of `Hospital ER.csv`.
3. Click **Refresh**.
