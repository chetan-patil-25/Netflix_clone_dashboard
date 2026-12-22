# Netflix Content Analysis | Power BI Dashboard

An independent data analytics portfolio project exploring Netflix content, IMDb ratings, genres, release years and country distribution using Power BI. The goal is to turn a content dataset into a concise, interactive overview for exploring catalogue patterns.

## Project overview

**Tools:** Microsoft Power BI · Microsoft Excel  
**Dataset:** 195 records, 180 distinct title labels, 10 columns  
**Deliverable:** Interactive dashboard design, available here as a PDF export

## Dashboard preview

![Netflix content analysis dashboard](https://github.com/user-attachments/assets/ba772b6a-8b53-4840-a175-028d84a9d463)

[View full dashboard (PDF)](Netflix%20Dashboard.pdf) · [View dataset (CSV)](Netflix%20Data.csv)

## Business questions

- How does the content in the sample vary by release year and genre?
- Which countries are most frequently represented?
- What is the distribution of IMDb ratings?
- Which content categories stand out when exploring the dashboard?

## Dataset and analysis

The included CSV contains title, year, IMDb rating, engagement information, directors/creators, lead actors, release date, duration, country and genre. The original project identifies Kaggle as the source; the specific source URL and licence have not yet been documented.

The dashboard uses summary KPIs, charts and filters to help investigate the dataset. A direct check of the included CSV gives these baseline findings:

| Metric | Result |
| --- | ---: |
| Content records | 195 |
| Distinct title labels | 180 |
| Mean IMDb rating | 7.70 |
| Records labelled USA | 113 |
| Records labelled UK | 23 |
| Records labelled South Korea | 20 |

These counts use the exact recorded country labels; combined-country entries, such as USA/UK, are separate labels. Repeated titles can represent different seasons or records, so record counts and distinct titles are not interchangeable.

## Repository contents

| File | Purpose |
| --- | --- |
| [Netflix Data.csv](Netflix%20Data.csv) | Source dataset included in this repository |
| [Netflix Dashboard.pdf](Netflix%20Dashboard.pdf) | Exported dashboard for quick review |

## How to review

1. Open the PDF to explore the dashboard design and reported metrics.
2. Download the CSV to inspect or reproduce the dataset-level summaries in Excel, Python or Power BI.
3. To edit filters, measures or the data model in Power BI Desktop, the original `.pbix` file is required; it is not currently included.

## Skills demonstrated

Data exploration · Data visualization · KPI reporting · Dashboard design · Business intelligence

## Limitations

This is a sample dataset rather than a complete or current Netflix catalogue. IMDb ratings and engagement measures are dataset snapshots, and the engagement field contains mixed units (views and hours). The project is not affiliated with Netflix.

## Author

**Chetan Patil** — BCA graduate, MCA student and aspiring Data Analyst.  
[LinkedIn](https://www.linkedin.com/in/chetan-patil-5090353b8/) · [GitHub portfolio](https://github.com/chetan-patil-25)
