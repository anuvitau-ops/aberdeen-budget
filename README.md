# Aberdeen Capital Budget Planning

A long-term infrastructure financial planning app for water, sewer and road assets: asset map and inventory, 30-year renewal forecast, funding scenarios (rates, reserves, borrowing, grants), and rates and affordability.

All assets and finances in the app are sample data. Real asset layers can be pasted in from ArcGIS Online or ArcGIS Pro (Esri JSON or GeoJSON) in the "Your data" section.

The whole app is the single file `index.html`, served with GitHub Pages.

## Two versions

- `index.html` (site root): the demo, with sample assets and finances.
- `plan/index.html` (`/plan/`): the working version. It starts empty, takes your ArcGIS layers and finances, and includes all funding sources (connection fees, APFO, stormwater fee, MDE Revolving Loan Fund, WIFIA, bonds, USDA Rural Development, CDBG, state and federal grants, Bay Restoration Fund, Supplemental Assistance Grant, Water Supply Grant, Highway User Revenue).
