# Executive Supply Chain & Financial Forecast Dashboard

An interactive Power BI dashboard designed for executive leadership to analyze financial and operational forecasts across different countries. This tool evaluates operational planning efficiency by dynamically calculating forecast accuracy and demand bias across multiple forecast horizons (Lags).

## Business Requirements & Logic

### 1. Key Performance Indicators (KPIs)
The dashboard tracks two critical operational metrics calculated dynamically via DAX measures:

* **Forecast Accuracy %**  
  Measures how close the projected quantities are to the actual numbers. Higher accuracy indicates a more reliable supply chain signal.
  $$\text{Forecast Accuracy \%} = 1 - \frac{|\text{Lags Qty} - \text{Actuals Qty}|}{\text{Actuals Qty}}$$

* **Forecast Bias %**  
  Identifies systemic over-forecasting (positive bias) or under-forecasting (negative bias) trends in sales planning.
  $$\text{Forecast Bias \%} = \frac{\text{Lags Qty} - \text{Sales Actuals Qty}}{\text{Sales Actuals Qty}}$$

### 2. Executive View Visualization
The dashboard presents critical data grouped by regional markets (`Country`) across three operational streams:
* **Revenue Forecast by Country** (Core commercial projections)
* **Non-Revenue Forecast by Country** (Internal transfers, promotional stock, or strategic allocations)
* **Capex Forecast by Country** (Capital expenditure allocations across regions)

### 3. Dynamic Lag Filtering
A localized **Lag Selection Filter** allows executives to isolate specific planning horizons:
* **Lag 0:** Immediate month-of forecasting.
* **Lag 1:** One-month-out planning horizon.
* **Resultant:** The consolidated, final consensus tracking.

*Interactivity Note:* When a user selects a specific Lag option on the slicer, all charts automatically aggregate and show the exact sum of that selected time frame (e.g., choosing `Lag 0` shifts the charts to sum `Lag 0 Revenue`, `Lag 0 Non-Revenue`, and `Lag 0 Capex Forecast`).

---

## Dashboard Layout Structure

The interface is structured for high-level scanning, organized into an analytical top row and an operational bottom row:

```text
+-----------------------------------------------------------------------------------------+
|                                    EXECUTIVE VIEW                                       |
+--------------------------+------------------------------+-------------------------------+
|  KPI 1:                  |  KPI 2:                      |  FILTER:                      |
|  Forecast Accuracy %     |  Forecast Bias %             |  [ ] Resultant [ ] Lag0 [ ]Lag1|
+--------------------------+------------------------------+-------------------------------+
|                                                                                         |
|  [Chart 1]                       [Chart 2]                      [Chart 3]               |
|  Revenue Forecast                Non-Revenue Forecast           Capex Forecast          |
|  by Country                      by Country                     by Country              |
|                                                                                         |
+-----------------------------------------------------------------------------------------+
