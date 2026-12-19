# TechStore RD: sales and anomaly dashboard in Power BI

**Is the company meeting its sales target, and which transactions need a second look?** A three-page Power BI report built on a star schema with 72 DAX measures.

*Resumen en español: dashboard de Power BI para seguir ventas y metas, comparar cajeros y sucursales, y detectar transacciones fuera de lo normal. El informe está en español.*

![Executive view with sales, target progress and top products](images/vista_ejecutiva.png)

> Course project with the practice dataset provided in class. TechStore RD is a practice case, not a real client.

## What the data shows

- Sales reached **22.6%** of the target: RD$4.39 million of RD$19.39 million.
- **15 of 500 transactions** are above the anomaly threshold (mean + 3 standard deviations), yet they add up to **50.3%** of the recorded sales.
- Those amounts are higher than quantity × price, in some cases by more than 100 times. That points to data entry or loading errors, so they should be reviewed before anyone relies on the total.

An anomaly is a signal to review, not proof of fraud or misconduct.

## The three pages

| Page | For | Question |
|---|---|---|
| Vista Ejecutiva | Management | Are we meeting the sales target? |
| Vista Operativa | Supervisors | Which cashiers and stores need attention? |
| Vista Anomalías | Analysts and auditors | Which transactions need review? |

### Operations

![Operations view with cashier productivity and returns by store](images/vista_operativa.png)

### Anomalies

![Anomaly view with the transactions above the threshold](images/vista_anomalias.png)

## Data model

![Star schema with sales at the center](images/modelo.png)

`ventas` is the fact table. `productos`, `regiones`, `sucursales` and `calendario` are its dimensions. The monthly target is looked up from `kpis_metas`.

## Assumptions to keep in mind

- **Stores are estimated.** The sales data only includes the region, so each sale is assigned to a store with a fixed rule based on target share. Store results should not be used to judge a team.
- **Cashier means salesperson.** The dataset has no cashier column.
- **Channel replaces payment method,** which the dataset does not include.
- **Group comparisons use 2 standard deviations.** With only six cashiers, a cutoff of 3 could never flag anyone.

## Open it

You need [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (2026 or later).

- **To explore the report:** open `dashboard_techstore.pbix`.
- **To read or edit the source:** open `powerbi/dashboard_techstore.pbip`. The model and report are plain text files.

To refresh the data, change the `Ruta` parameter to the full path of your `data` folder, ending in `\`.

## Author

**Bryan Abreu** · Technical Program in Data Science, Talendig · October 2026
