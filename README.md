# Geospatial Analysis Tool for Urban Health (Scalable upto Urban India)

## Quick Start for Supervisors & Testers

1. **Open the App (`index.html`)**
   - Host `index.html` on **GitHub Pages** (or open in a modern browser) alongside your ward boundary GeoJSON file (`patna_wards.geojson`).
   - All uploaded Excel/CSV files are processed locally in the browser.

2. **Test Scenarios Using Included Demo Datasets (`demo-data/`)**
   - **Scenario A — General Urban Health, Catchments & Session Sites:**
     - Step 1 (Ward Boundaries): Load your Patna Ward GeoJSON file.
     - Step 2 (Ward Data): Upload `demo-data/Patna_Ward_Data_Template_v11.xlsx`.
     - Step 3 (Facility / Point Layer): Upload `demo-data/Patna_Facility_Session_Sites_Template_v11.xlsx`.
     - Try **2. UPHC / ANM / ASHA Catchment & Overlaps** (diagonal stripes on overlapping wards + merged catchment borders), **3. Indicator Comparison**, **AI Insights & Copilot**, and **500m By-Road Service Area** on any facility pin.
   - **Scenario B — Measles-Rubella (MR) Hotspot & Containment Analysis:**
     - Step 2 (Ward Data): Upload `demo-data/Patna_MR_Hotspot_Ward_Surveillance_Template.xlsx`.
     - Step 3 (Facility / Point Layer): Upload `demo-data/Patna_MR_Cases_And_Session_Sites_Point_Template.xlsx`.
     - Compare `Lab Confirmed MR Cases` vs `MR-1 Coverage %` in Split View, run **ML Multi-Indicator Risk Clustering**, and click an Index Case pin to view the **500m By-Road Area**.
