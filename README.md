# Green_Logistics_Model
# 🌍 End-to-End Green Logistics & Carbon Emission Dashboard

An end-to-end data analytics and business intelligence project focused on tracking sustainable logistics metrics, carbon footprints, transport costs, and On-Time Delivery (OTD) performance across diverse vehicle fleets.

## 🚀 Project Overview
This project simulates a green supply chain dataset containing 500+ shipment records. It demonstrates the complete workflow from raw relational database validation using **SQL** to executive-level decision-making visualization using **Power BI**.

## 🛠️ Tech Stack
- **Database / Querying:** SQL (Relational data schema, `GROUP BY`, aggregations, data validation)
- **Data Visualization & BI:** Power BI Service (KPI cards, bar charts, fleet segmentation)
- **Domain:** Sustainable Supply Chain, Carbon Accounting, Logistics Cost Optimization

---

## 📊 Key Findings & Fleet Performance
The analysis evaluates three primary vehicle classes (`VEH-DSL`, `VEH-HYB`, `VEH-EV`) to measure their environmental and financial impact:
1. **Total Transport Cost:** $3.12M USD across all operational routes.
2. **Total Carbon Emissions:** ~1.50M kg CO2e.
3. **Fleet Comparison:** Diesel vehicles (`VEH-DSL`) account for the vast majority of carbon emissions, highlighting a critical optimization target for transitioning towards Electric Vehicles (`VEH-EV`).

---

## 💻 SQL Data Validation Sample
Here is a snippet of the analytical query used to aggregate emissions and transport costs by vehicle class:

```sql
SELECT 
    Vehicle_Class,
    COUNT(Shipment_ID) AS Total_Shipments,
    ROUND(SUM(Distance_km), 2) AS Total_Distance_Km,
    ROUND(SUM(Carbon_Emission_kg), 2) AS Total_Carbon_kg,
    ROUND(SUM(Transport_Cost_USD), 2) AS Total_Cost_USD,
    ROUND(AVG(On_Time_Status) * 100, 2) AS OTD_Percentage
FROM 
    Shippings_Green
GROUP BY 
    Vehicle_Class;
