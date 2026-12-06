# Medieval Europe Dashboard

**How are recorded events, population and grain prices spread across ten medieval kingdoms?**

An interactive single-page dashboard built with HTML, CSS and Chart.js from a 900-row practice dataset of chronicle entries: treaties, coronations, royal marriages, battles, harvests and plague outbreaks.

**[Live dashboard](https://mgonella-alt.github.io/medieval_europe/)**

![Medieval Europe dashboard](images/dashboard.png)

## What it does

- **Filters** by region and event type. Every KPI, chart and the record table update together.
- **4 KPIs:** records, regions, average population and average grain price.
- **4 charts:** events by region, event-type distribution (doughnut), average grain price by century, and estimated population by region.
- **Chronicle records table** showing the filtered entries.

## What the data shows

| | |
|---|---|
| **Most recorded regions** | Castile and Bohemia (99 entries each) and France (97). Sweden (79) and Scotland (82) have the fewest. |
| **Event mix** | Treaties are the most common event (169), battles the least (140). |
| **Grain prices** | The average rises from 7.10 silver in the 900s to a peak of 7.60 in the 1300s. |

## Data quality notes

- The dashboard subtitle says 1001–1400, but the data runs **900–1499**: 132 records fall before 1001. The subtitle should be corrected, or the data filtered to match it.
- This is a **synthetic practice dataset**. For example, grain prices are the same in plague years (7.39) as in other years (7.41), where real records show sharp price shocks. The dashboard demonstrates design and interactivity, so its figures shouldn't be quoted as history.

## Files

```
index.html             the dashboard (Chart.js 4.4 from cdnjs, data embedded)
medieval_europe.csv    the dataset: event_id, region, year, event_type,
                       population_estimate, grain_price_silver
images/dashboard.png   screenshot
```

**Tools:** HTML, CSS, JavaScript, Chart.js, Excel (data preparation)

---
Michael Gonella · [GitHub](https://github.com/mgonella-alt) · [LinkedIn](https://www.linkedin.com/in/michael-gonella-37326a42)
