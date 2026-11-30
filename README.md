# Beyond Housing
### Are we building homes and communities together?

**Mohammed Hamdule | Computer Science, Dalhousie University**  
Exploratory data analysis · Halifax, Nova Scotia · 2021–2025

[View the notebook](Beyond_Housing_GitHub/Beyond_Housing.ipynb) · [Explore the cleaned data](Beyond_Housing_GitHub/data/cleaned_building_permits.csv) · [Read the short demo](DEMO.md)

## Why I started this project

When a city builds new housing, it is also planning for the people who will live there. Those residents need places to shop, learn, receive healthcare and spend their free time. I wanted to understand whether construction activity for those everyday amenities was growing alongside housing in Halifax, and whether that relationship differed across districts.

Rather than looking only at the number of building permits issued, I separated proposed residential units from amenity-related construction and examined both over five complete calendar years.

## What I found

| Measure | Result |
|---|---:|
| Unique permits analyzed | 12,771 |
| Proposed additional residential units | 28,460 |
| Amenity-related permits | 1,285 |
| Growth in annual housing proposals (2021–2025) | **52.1%** |
| Growth in annual amenity permits (2021–2025) | **8.4%** |
| Amenity permits involving renovations | 81.4% |

![Indexed annual growth in housing and amenity construction activity](Beyond_Housing_GitHub/figures/chart_07.png)

*Each series starts at 100 in 2021. Housing is measured in proposed units and amenities in unique permits.*

The difference was not just a result of counting restaurant renovations or other commercial work. Housing proposals grew faster than amenity permit counts under all four definitions I tested, including a narrower definition limited to non-retail new buildings and additions.

The geographical findings were more nuanced. Districts with similar levels of housing development often recorded very different amounts of amenity construction. However, their relative rankings changed when I excluded retail or renovations. That made it clear why the type of development matters as much as its location.

![Amenity construction by category and work type](Beyond_Housing_GitHub/figures/chart_05.png)

## From raw records to reliable comparisons

The original CSV contained 19,588 rows but only 17,073 distinct permit numbers. A permit can appear multiple times because it has several occupancy types or parcel records. Removing every repeated row without examining its contents could lose important information.

Here is an actual example from the dataset:

**Before cleaning**

| Permit number | Occupancy type | Net new units |
|---|---|---:|
| BP-2021-00812 | Residential Use | 1 |
| BP-2021-00812 | Recreation Use | 1 |

**After cleaning**

| Permit number | Occupancy labels | Proposed units | Amenity category |
|---|---|---:|---|
| BP-2021-00812 | Recreation Use; Residential Use | 1 | Recreation and culture |

The same proposed home appeared twice in the raw rows. I consolidated the permit into one record while preserving both occupancy labels. The project therefore retains the mixed-use information without counting the same unit twice within this permit.

## How the analysis works

- **Clean:** Standardize dates and categories, check for conflicting values within permit IDs, consolidate repeated records and handle missing or ambiguous districts.
- **Classify:** Identify health and care, education, retail and food, recreation and culture, and emergency services from explicit occupancy labels. Preserve mixed-use permits.
- **Analyze:** Compare annual housing proposals, amenity permit counts, district-level ratios and construction work types.
- **Test the assumptions:** Repeat the comparisons with and without renovations and retail-related amenities. Check that totals reconcile and that narrower categories are valid subsets.
- **Export:** Save a permit-level dataset and a separate permit-to-amenity-category table, along with summary tables for future analysis.

The notebook documents the exact classification rules, displays the results and explains what each figure adds to the research question.

## Why the findings matter

The results provide a starting point for municipal planners, housing researchers and community organizations to investigate where housing and community construction could be better coordinated. In particular, the large share of renovations highlights the role existing facilities may play in supporting growth.

Building permits do not measure the number of operating facilities, their capacity, the population they serve or whether housing is completed and occupied. Districts may also share services. The analysis identifies differences in recorded development activity, rather than proving that any district has inadequate amenities.

I see Beyond Housing as the first stage of a larger project. Combining the refined records with population projections, school and healthcare capacity, facility locations and travel times could support geospatial analysis and, eventually, machine learning models to forecast infrastructure demand.

## My role and skills

I chose the research question, refined its scope and worked through the classification choices and interpretation of the results. I used AI-assisted Python development, with reproducible checks in the notebook to validate data transformations and calculations. The project brought together data cleaning, feature engineering, relational data modelling, descriptive statistics, sensitivity analysis, visualization and communicating evidence to a non-technical audience.

**Tools:** Python, pandas, NumPy, Matplotlib, JupyterLab and GitHub. No machine learning model is required for this exploratory stage.

## Explore or reproduce the project

The [notebook](Beyond_Housing_GitHub/Beyond_Housing.ipynb) includes saved outputs, so you can read the analysis directly on GitHub without installing anything.

To rerun it locally, clone this repository and enter the project folder:

```bash
git clone https://github.com/mohammedhamdule/Beyond_Housing.git
cd Beyond_Housing/Beyond_Housing_GitHub
python -m pip install -r requirements.txt
jupyter lab
```

Place the original course-supplied `PPLC_Issued_Building_Permits*.csv` file alongside the notebook, then select **Kernel → Restart Kernel and Run All Cells**. The notebook exports the refined data and summaries to `data/`. The course snapshot is needed to reproduce the exact results; a newer public download may differ. The processing-times dataset is not required.

| Resource | Description |
|---|---|
| [Refined building permits](Beyond_Housing_GitHub/data/cleaned_building_permits.csv) | One row per permit in the study period |
| [Amenity classifications](Beyond_Housing_GitHub/data/permit_amenity_categories.csv) | Permit-to-category relationships |
| [Annual summary](Beyond_Housing_GitHub/data/annual_summary.csv) | Yearly housing and amenity activity |
| [District summary](Beyond_Housing_GitHub/data/district_summary.csv) | Geographic comparisons |
| [Sensitivity summary](Beyond_Housing_GitHub/data/sensitivity_summary.csv) | Alternative amenity definitions |

## Data source

Halifax Regional Municipality, Planning and Development: [PPL&C Building Permits](https://data-hrm.hub.arcgis.com/datasets/HRM::pplc-building-permits), course-supplied snapshot. The [dataset catalogue](https://data.urbandatacentre.ca/en/catalogue/halifax-data-mapping-and-analytics-hub-18260e-ppl-c-building-permits) identifies it as open data. Contains information licensed under the [Open Government Licence – Halifax](https://data-hrm.hub.arcgis.com/pages/open-data-licence). This is an independent student project, not an official municipal report.
