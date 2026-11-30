# Beyond Housing — A short project walkthrough

**Estimated reading time: 2 minutes.** Open the [notebook](Beyond_Housing_GitHub/Beyond_Housing.ipynb) to follow along with the saved results.

### 1. The question (0:00–0:25)

I wanted to find out whether Halifax's community amenities are developing alongside housing. I used building permit data from 2021 to 2025, covering healthcare, education, recreation, emergency services, retail and food.

### 2. Cleaning the data (0:25–0:55)

Look at the cleaning section and the real before-and-after example near the end of Section 7. The raw CSV had 19,588 rows and 17,073 unique permit IDs. Permit `BP-2021-00812` appeared twice with different occupancy labels but the same proposed residential unit. The [cleaned dataset](Beyond_Housing_GitHub/data/cleaned_building_permits.csv) retains both labels in one permit record and counts that unit once.

### 3. The main finding (0:55–1:25)

Open Section 6 and look at the indexed growth chart. Annual proposed housing units rose from 4,102 to 6,240, an increase of 52.1%, while selected amenity permits increased from 237 to 257, or 8.4%. Housing proposals grew faster under every amenity definition tested.

![Annual growth under alternative definitions](Beyond_Housing_GitHub/figures/chart_07.png)

### 4. Looking beyond the overall numbers (1:25–1:55)

Sections 4 and 5 show how development varies across districts and work types. Around 81.4% of amenity permits involved renovations. Local rankings changed when I excluded retail or renovations, so the composition of construction matters when comparing places.

### 5. Where this could lead (1:55–2:20)

My analysis gives planners and researchers a way to identify locations worth exploring further. The permit data alone cannot establish actual service capacity or shortages, but adding population forecasts, existing facilities and travel times could lead to a model of future infrastructure demand. The goal is to help communities grow alongside housing.
