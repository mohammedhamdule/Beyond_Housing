# Beyond Housing — written demo (about 2 minutes)

**Open [Beyond_Housing.ipynb](Beyond_Housing.ipynb).** Its saved outputs allow you to follow the demo without running code.

### 0:00–0:25 | The question
Halifax needs homes, but communities also need amenities. My question is whether proposed housing growth and recorded amenity construction activity are moving together. I used Halifax building permits from 2021 to 2025.

### 0:25–0:55 | Before and after
Go to sections 1, 2 and 9. The raw data had 19,588 rows, but only 17,073 unique permit IDs. The same permit can represent multiple occupancies or parcels. For example, BP-2021-00812 has Residential Use and Recreation Use on separate rows, each with one net new unit. After cleaning, it is one permit with one proposed home and both occupancies preserved. See the [cleaned data](data/cleaned_building_permits.csv).

### 0:55–1:30 | Main finding
Open section 3, then section 6. Annual housing proposals rose from 4,102 to 6,240 (+52.1%), while selected amenity permits rose from 237 to 257 (+8.4%). The indexed chart shows housing growing faster under all four amenity definitions. This comparison is about permit activity, not equivalent quantities of homes and services.

![Indexed growth](figures/chart_07.png)

### 1:30–1:55 | What changes by district?
Open sections 4 and 5. District 14 has 18.1 amenity permits per 1,000 proposed homes, versus 116.7 in District 12 under the broad definition. About 81.4% of amenity permits are renovations. The district rankings change when I narrow the definition, so I do not label any district underserved.

### 1:55–2:20 | Why it matters
Go to the conclusion. This notebook offers a reproducible way to screen development patterns and identify questions for urban planners. A future version could add service inventories, population and travel times and use machine learning to forecast infrastructure demand. The current data cannot establish actual service shortages or completed housing.
