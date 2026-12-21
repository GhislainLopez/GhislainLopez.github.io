# Takougang Fossi Ghislain Lopez — Data Analyst

I spent seven years working with NGOs in Cameroon, including the French Red Cross and Action Against Hunger. Most of that work happened in Power BI and Excel. I now live in Toronto and I'm looking for a data analyst role.

This repository holds my portfolio website: the page itself, screenshots of my dashboards and a few short demo videos.

## Excel projects

**Community disease surveillance**
Community volunteers in four health districts report suspected cases of measles, yellow fever, acute flaccid paralysis and other diseases. I built this tool in 2023, without any AI tools. It holds 1,607 alerts entered between 2022 and 2024.
It has an entry form with a VBA Save button, calculated columns for the delay between notification and investigation, a Power Pivot model, and a one-page dashboard with a 24-hour investigation gauge, a district map, and alerts by disease and by month. English and French versions.

**Community cereal bank**
A community cereal bank sells millet, rice and sorghum at five sites in four municipalities. I built the original workbook in 2023, without any AI tools. It now holds 1,583 purchases dated from January to December 2023, for a total of 13,207 people. A Data source column tells real purchases apart from sample data.
It has a structured table, a settings sheet, calculated columns, a quality check on every row, and a dashboard with an age pyramid and breakdowns by municipality, household type, cereal and month.

## Power BI projects

**Multi-country program performance**
A program ran in four countries from seven field bases. The report follows 37 indicators across impact, specific objectives and outputs, and checks whether results keep pace with the time already spent.
Power Query reshapes the Excel tracking table into fact tables. The star schema covers the four project years, and 72 DAX measures apply each indicator's own aggregation rule. Eight pages, including a data quality page.

**Community feedback and complaints**
People served by the program could share feedback, complaints and requests through several channels, and staff recorded each one in a KoboToolbox form.
Power Query connects directly to the KoboToolbox export. DAX measures track feedback received, resolved and pending, plus each of the eight feedback categories. The report has an overview page and a detail page.

**Humanitarian program dashboard**
A program ran four activities at the same time: community disease surveillance, health awareness sessions, disaster risk reduction awareness and community cereal banks. I brought them together in one Power BI report.
Power Query turns five sheets of the program workbook into activity and lookup tables. The model has a calculated date table and 38 DAX measures. The report has five pages, PowerPoint-designed backgrounds with a side menu, and a correlation page with bookmarks.

## What's in this repository

```
index.html      the website
images/         my photo and dashboard screenshots
videos/         short demo videos
```

To add a project, edit the `PROJECTS` list near the end of `index.html`.

## Contact

Email: takougangfossig@gmail.com
LinkedIn: https://www.linkedin.com/in/ghislain-lopez-takougang-fossi
