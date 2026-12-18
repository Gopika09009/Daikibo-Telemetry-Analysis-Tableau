# Daikibo Telemetry Analysis | Tableau

Industrial machine downtime analysis developed as part of the Deloitte Australia Data Analytics Job Simulation on Forage.

## Project overview

This project explores industrial machine telemetry to compare factory performance, identify equipment downtime, and support data-driven maintenance decisions.

## Dataset and methodology

- 160,704 telemetry records across four factories and nine device types.
- Original JSON telemetry flattened into CSV for analysis.
- Each unhealthy observation represents an estimated 10 minutes of downtime.
- Tableau calculated field:

```tableau
IF [Status] = "unhealthy" THEN 10 ELSE 0 END
```

## Key findings

| Factory | Estimated downtime (minutes) |
|---|---:|
| Daikibo Factory Seiko | 480 |
| Daikibo Shenzhen | 420 |
| Daikibo Factory Meiyo | 110 |
| Daikibo Berlin | 20 |
| **Total** | **1,030** |

103 unhealthy observations were identified. Seiko contributed 46.60% of total estimated downtime, entirely attributable to the LaserWelder.

## Dashboard preview

![Daikibo downtime dashboard preview](Daikibo_Dashboard_Preview.png)

The dashboard contains factory-wise and device-type downtime bar charts with a configured factory-selection filter. This image is a reconstructed preview based on the telemetry results, not a screenshot exported from Tableau.

## Repository files

- `Daikibo_Downtime.twbx` — packaged workbook with embedded telemetry CSV, calculated field, two worksheets, dashboard and filter action configuration.
- `Daikibo_Dashboard_Preview.png` — reconstructed dashboard preview.
- `README.md` — documentation.

## How to use

Open the packaged workbook in Tableau Desktop, navigate to the dashboard, and select the Seiko factory bar. Verify that the filtered device chart shows 480 minutes for LaserWelder. The numerical results were verified against the source data; workbook compatibility and filter behavior still require validation in Tableau Desktop.

## Tools and skills

Tableau, JSON, CSV, calculated fields, data visualization, dashboard design, and operational analytics.

## Acknowledgement

Deloitte Australia Data Analytics Job Simulation on Forage. This is an educational simulation project, not employment with Deloitte.
