# COVID-19 Analysis 🦠

A one-page Power BI report giving a worldwide view of the COVID-19 pandemic.

## Report Contents

- KPI cards: total cases, total recovered, total deaths, new cases, new deaths
- Map of total cases by country
- Table of total cases per country
- Bar chart of total cases by continent, with drill-down to country

## Data

- **Source:** [Worldometer](https://www.worldometers.info/coronavirus/), extracted with Power Query (`Web.BrowserContents`)
- **Snapshot:** April 2024
- **Main fields:** Country, Continent, TotalCases, NewCases, TotalDeaths, NewDeaths, TotalRecovered, ActiveCases, Population

## Data Preparation

- Extracted the countries table from the web page and promoted headers
- Set column data types
- Replaced `N/A` values, and filled missing case, death and recovery figures with 0

## How to Open

Open `analysisCovid19.pbix` in Power BI Desktop. Refreshing needs an internet connection and may fail if the website layout has changed.
