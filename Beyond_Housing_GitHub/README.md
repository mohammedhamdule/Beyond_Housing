# Beyond Housing
### Are we building homes and community amenities together?

**Mohammed Hamdule · Computer Science, Dalhousie University · Side Quest: Data Insight**

## Why this project matters

Housing growth is only one part of building a sustainable community. As new homes are proposed, planners also need to consider healthcare, education, recreation, emergency services and everyday commercial services. I investigated how recorded amenity construction activity compares with proposed housing growth across Halifax between 2021 and 2025. The analysis is intended to flag questions for further planning, not to diagnose service shortages.

## What I built

A reproducible [Jupyter notebook](Beyond_Housing.ipynb) that cleans municipal building permit records, preserves mixed-use occupancy classifications, computes annual and district-level indicators, and tests whether findings change under alternative amenity definitions. The [refined dataset](data/cleaned_building_permits.csv) is one row per permit; the [category table](data/permit_amenity_categories.csv) preserves the one-to-many relationships. [Written demo](DEMO.md) · [AI prompt log](AI_PROMPT_LOG.md).

## Key findings

| Indicator | Result |
|---|---:|
| Unique issued permits, 2021–2025 | 12,771 |
| Proposed additional housing units | 28,460 |
| Selected amenity permits | 1,285 |
| Housing proposal growth, 2021–2025 | +52.1% |
| Amenity permit growth, 2021–2025 | +8.4% |
| Amenity permits involving renovations | 81.4% |

Annual proposed housing increased from 4,102 to 6,240 units while selected amenity permits increased from 237 to 257. Housing growth was faster than each of the four amenity definitions tested. District-level rankings were less robust: District 14 had 18.1 amenity permits per 1,000 proposed homes versus 116.7 in District 12 under the broad definition, but rankings changed when renovations and retail were excluded.

![Indexed growth across four amenity definitions](figures/chart_07.png)

*Index: 2021 = 100. Housing is measured in proposed units; amenities are measured in permits, not facility counts.*

## Before and after: cleaning real records

The original snapshot contains 19,588 rows and 17,073 unique permit IDs. I consolidated 2,515 repeated rows without dropping distinct occupancy labels. After selecting the five complete calendar years, 12,771 permits remain. For example, permit `BP-2021-00812` appears twice because it has residential and recreation occupancies.

**Before**

| Permit ID | Occupancy | Net new units | District |
|---|---|---:|---|
| BP-2021-00812 | Residential Use | 1 | District 06 |
| BP-2021-00812 | Recreation Use | 1 | District 06 |

**After**

| Permit ID | Occupancy labels | Proposed units | Amenity category |
|---|---|---:|---|
| BP-2021-00812 | Recreation Use; Residential Use | 1 | Recreation and culture |

The two rows are legitimate occupancy records, not two homes. Consolidation avoids a naive double count while retaining both uses.

## Methodology

1. Inspect missing values and repeated IDs; parse dates and numeric fields.
2. Verify that key permit-level fields agree before aggregating; retain all distinct occupancy labels.
3. Filter to issuance years 2021–2025; use positive net new units for housing. Exclude 38 permits with ambiguous or missing districts only from geographic analysis.
4. Classify selected amenities using exact occupancy labels: retail and food, health and care, recreation and culture, education, emergency services. See the notebook for the complete mapping and exclusions.
5. Compare trends, district ratios, work types and four sensitivity definitions (all selected, new buildings/additions only, non-retail, and non-retail new buildings/additions).
6. Validate unique IDs, reconciled totals and nested definitions using assertions; include sample descriptions as a classification review aid.

![Amenity permits by category and work type](figures/chart_05.png)

## Impact and limitations

The findings can help housing researchers and municipal planners identify places and sectors worth investigating. They do **not** prove inadequate services: permit counts are not service capacity, existing facility inventories, accessibility, or actual completed and occupied homes. Renovations can increase capacity; districts can share services. Classification choices, small denominators and historical district boundaries also affect comparisons. No causal claim is made.

## My role and technical skills

I selected and refined the research question, set the analysis scope and worked with AI-assisted Python code and documentation. The project applies pandas data cleaning and aggregation, relational data modelling, feature engineering, descriptive statistics, Matplotlib visualization, sensitivity analysis and reproducible validation. The analysis notebook includes the checks and code used to generate the figures. No ML model was trained; a future extension could combine population forecasts, facility capacity and GIS travel times to model infrastructure demand.

## Run locally

Use Python 3 with JupyterLab. Install the dependencies:

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Place the original course-provided `PPLC_Issued_Building_Permits*.csv` alongside `Beyond_Housing.ipynb` (exactly one matching file). Open the notebook and choose **Kernel → Restart Kernel and Run All Cells**. The final cell exports the cleaned CSV and summaries to `data/`. A newer live download may produce different results than the course snapshot. The processing-times file is not needed.

## Data source and attribution

Halifax Regional Municipality, Planning and Development, [PPL&C Building Permits](https://data-hrm.hub.arcgis.com/datasets/HRM::pplc-building-permits) (course-supplied snapshot). The [Canadian Urban Data Catalogue](https://data.urbandatacentre.ca/en/catalogue/halifax-data-mapping-and-analytics-hub-18260e-ppl-c-building-permits) identifies this dataset as open data. [Open Government Licence – Halifax](https://data-hrm.hub.arcgis.com/pages/open-data-licence). Contains information licensed under the Open Government Licence – Halifax. The licence page was located but its full text was not readable through the research interface; check its terms before public redistribution. The refined data omits civic addresses, parcel IDs and free-text descriptions; keep the original course snapshot locally. This is an independent student project, not an official HRM report.
