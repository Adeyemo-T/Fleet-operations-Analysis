##  Executive Summary
**Objective:** To analyze **2,000+ operational records** for a logistics fleet to identify cost-saving opportunities and improve delivery reliability for the Operations Manager.

* **Financial Impact:** Managed a total revenue of **₦23.6M** with a revenue-per-trip of **₦11,804**.
* **Efficiency Gap:** Identified a critical **62% idle fleet rate** (only 38% asset utilization), highlighting a major opportunity to scale operations without purchasing new vehicles.
* **Operational Goal:** Aimed to improve the **71% On-Time Delivery (OTD) rate** by pinpointing zonal bottlenecks causing an average **29-minute ETA error**.

## The Business Problem
The Logistics Operations Manager faced challenges in visibility regarding fleet efficiency and zonal performance. Without a centralized view, it was difficult to determine:
* Which vehicle types (Bikes, Trucks, Vans) were most profitable.
* Why certain zones experienced higher delivery delays.
* How to optimize fuel costs per kilometer across a fleet of 25 active vehicles.

## Data Structure & Initial Checks
To ensure the dashboard provided "decision-ready" insights, I performed the following data quality steps:
* **Data Source:** A dataset of 2,000 delivery logs, vehicle records, and operational timestamps.
* **Calculated Measures:** Created custom Pivot Table calculations for **Cost per Trip**, **Revenue per Trip**, and **ETA Variance** to standardize reporting.
* **Data Integrity:** Validated "Distance Travelled" against "Fuel Cost" to identify outliers in the **Cost per KM** metric, ensuring no "messy" data skewed the efficiency reporting.

## Deep Dive Insights

### Asset Underutilization & Fleet Idle Time
> ![Place Screenshot of Active Vs Idle Fleet Chart Here]()
* **Observation:** Despite generating ₦23.6M in revenue, the fleet is only utilized at **38% capacity**.
* **So What?** This suggests the business is over-resourced or has inefficient scheduling. By increasing utilization to just 50%, the company could potentially handle 30% more volume without hiring new drivers.

### Zonal Delays and ETA Accuracy
> ![Place Screenshot of Zonal ETA Delays Chart Here]()
* **Observation:** Zones like **Gbagada** and **Yaba** show consistently higher ETA errors compared to others.
* **So What?** High ETA errors lead to poor customer satisfaction. The data shows an average 29-minute delay that needs to be addressed through route optimization or zone-specific driver training.

### Vehicle Cost-Efficiency (Cost per KM)
> ![Place Screenshot of Vehicle Cost Table Here]()
* **Observation:** Specific vehicles (e.g., VEH007, VEH009) show a **Cost per KM** as high as **₦253**, while the fleet average is lower.
* **So What?** High cost-per-km often indicates aging vehicles requiring maintenance or fuel theft. Identifying these "high-cost" assets allows the Ops Manager to prioritize specific vehicles for mechanical audits.

## Recommendations
Based on the analysis, I proposed the following actions:
1. **Consolidate Fleet:** Consider decommissioning or leasing out idle vehicles to reduce overhead, as the current 38% utilization does not justify the current fleet size.
2. **Zone-Specific Route Planning:** Implement a "buffer" for deliveries to Gbagada and Yaba to manage customer expectations and improve the OTD rate from 71% toward a 90% target.
3. **Fuel Management Audit:** Immediately audit vehicles with a Cost per KM exceeding ₦240 to identify potential fuel leakages or mechanical inefficiencies.
