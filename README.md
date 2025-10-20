# Excel-Global-Finance-Dashboard
An interactive Excel dashboard analyzing global economic indicators to identify investment risks and opportunities.

# Global Finance Interactive Dashboard in Excel

### An interactive dashboard built in Microsoft Excel to analyze and compare the economic health, investment risk, and stability of countries based on a financial snapshot from August 2024.


---

### Business Problem
This project was designed to provide strategic insights for a hypothetical investment firm. It answers key business questions by identifying high-risk nations, highlighting stable economies, and comparing regional performance to guide capital allocation decisions.

---

### Tools & Technologies
*   **Microsoft Excel:**
    *   **Power Query:** For all ETL processes (Extract, Transform, Load), including data cleaning, transformation, and merging.
    *   **Calculated Columns:** For feature engineering new metrics like a `Risk Flag` and a custom `Stability Score`.
    *   **Pivot Tables & Pivot Charts:** To aggregate data and serve as the analytical engine for the dashboard.
    *   **Interactive Dashboard:** A single-page dashboard featuring Slicers for dynamic filtering and Conditional Formatting for at-a-glance insights.

---

### Data Sourcing
The dataset is a public snapshot of global financial indicators and was sourced from Kaggle: [Global Finance Snapshot 2024](https://www.kaggle.com/datasets/minahilfatima12328/global-finance-snapshot-2024).

---

### Key Analysis Steps
1.  **Data Transformation (ETL):** Used Power Query to ingest the raw CSV, correct data types, standardize percentage values, and enrich the dataset by merging it with a custom-built region mapping table.
2.  **Feature Engineering:** Created three new data points to answer specific business questions:
    *   A `Risk Flag` to identify countries with Government Debt >80% and Unemployment >7%.
    *   A `Stability Score` to rank overall economic health based on low inflation, low unemployment, and high political stability.
3.  **Dashboard Creation:** Designed a single-page interactive dashboard summarizing all key findings. The dashboard is powered by interconnected Pivot Tables and is fully interactive using a `Region` slicer.

---

### Key Findings & Business Recommendations
1.  **Finding:** European nations like Spain and Italy are flagged as 'High Risk' due to high government debt and persistent unemployment.
    *   **Recommendation:** Apply a higher risk premium for any new sovereign bond purchases from these flagged European countries.
2.  **Finding:** Emerging Asian economies show superior GDP growth but face significant inflationary pressures.
    *   **Recommendation:** These markets are suitable for high-risk, high-reward growth equity strategies, but currency hedging is essential.
3.  **Finding:** Nations like Switzerland and Denmark consistently rank highest on the 'Stability Score'.
    *   **Recommendation:** These countries should form the core of a low-risk, capital preservation portfolio.

---

### How to Use
1.  Navigate to the `/Final_Analysis/` folder.
2.  Download the Excel project file.
3.  When prompted upon opening, click "Enable Editing" and "Enable Content".
4.  Interact with the dashboard by clicking on different regions in the slicer.
