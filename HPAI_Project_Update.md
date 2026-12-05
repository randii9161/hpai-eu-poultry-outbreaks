# Project Update: HPAI Dataset and Current Challenges

## 1. Dataset Overview

We collected outbreak-level data from WOAH WAHIS, focusing on eight selected countries: France, Hungary, Poland, Germany, Italy, the UK, the Netherlands, and the Czech Republic.

- Data source: WOAH WAHIS (poultry HPAI reports)
- Study period: October 2021 – September 2026 (five complete seasons)
- Full dataset: 5,198 outbreaks, 48 variables
- Core dataset: 4,788 outbreaks from eight selected countries
- Main subtype: H5N1 (4,754 outbreaks)

### Data collection and structure

We collected the records through the public data interface of WAHIS.

In WAHIS, an event can contain multiple individual outbreaks. Each row in our dataset represents one outbreak, such as an affected farm, rather than one event.

The dataset contains several groups of variables:

- Identification: Outbreak ID, event ID, and reporting information.
- Location: Country, coordinates, and NUTS1/2/3 regions. NUTS regions were matched using Eurostat GISCO boundaries.
- Time: Outbreak onset date, event start date, and epidemic season. Each season runs from October to September.
- Disease and host: Virus subtype, epidemiological unit type, and species information.
- Outbreak size: Numbers of susceptible birds, cases, deaths, and culled birds.
- Data quality: Flags for approximate coordinates and possible duplicate records.

We use the individual outbreak onset dates, rather than event start dates, to assign outbreaks to seasons.

## 2. Known Issues and Planned Solutions

### 2.1 Uneven distribution

- France accounts for about 40% of the data, and 2021/22 accounts for almost half. Only 186 outbreaks occurred in 2023/24.
- Planned solution: Conduct spatial analyses separately for each season. For seasons with fewer outbreaks, consider using NUTS2 instead of NUTS3. For risk modeling, apply 5 km spatial thinning and run sensitivity analyses excluding France or the 2021/22 season to check the stability of the results.

### 2.2 Duck vaccination in France

- Vaccination introduced in autumn 2023 may have affected subsequent outbreak counts.
- Planned solution: Verify the policy timing and consider adding a post-vaccination indicator for France.

## 3. Chapter Plan (Chapters 2–5)

### Chapter 2 — Spatial Distribution

Question: Are outbreaks clustered? Where are the hotspots, and how do they change between seasons?

Methods: First, we will count outbreaks by NUTS3 region and season, including regions with no reported outbreaks. We will use Global Moran's I to test overall spatial clustering. Then we will use Local Moran's I to identify hotspots, cold spots, and spatial outliers. We will compare the five seasons. For 2023/24, we may use NUTS2 because there are very few outbreaks.

Results: Moran's I statistics, seasonal hotspot maps, and a comparison of hotspot changes.

### Chapter 3 — Space-Time Patterns

Question: How do outbreak locations change over time? When and where do significant clusters appear?

Methods: We will calculate standard deviational ellipses for the full period and each season. They will show the center, main direction, and spread of outbreaks. Then we will use SaTScan with outbreak coordinates and onset dates to identify significant space-time clusters. We will choose the scan settings for our study area.

Results: Seasonal ellipse maps and significant clusters with their locations and time periods.

### Chapter 4 — Outbreak Occurrence Risk

Question: Which environmental conditions are linked to outbreaks? Which areas may have higher risk?

Methods: We will use outbreak points with 5 km spatial thinning. We will collect climate, elevation, vegetation, and FAO poultry density data, and put them on a common grid. After checking correlations between variables, we will train MaxEnt to map environmental suitability. We will combine this map with poultry density to create an occurrence risk map. We will also check model performance and the main factors.

Results: Environmental suitability and occurrence risk maps, model evaluation, and key factors.

### Chapter 5 — Risk Factors and Prediction

Question: Which geographic factors are linked to outbreak risk? Could we predict outbreaks next month?

Methods: We will use Random Forest with outbreak and background points. The inputs may include roads, railways, water bodies, poultry markets, and poultry density. We will compare variable importance and create a risk map. This shows risk-related patterns, not the exact route of transmission.

Possible GNN extension: If the monthly data are sufficient, we may use NUTS2 regions as graph nodes and connect nearby regions. A GNN could use earlier outbreak counts and other features to predict whether a region reports an outbreak next month. We will first check whether there are enough usable region-month records.

Results: A Random Forest risk map and factor ranking. If feasible, we will also evaluate GNN predictions.

Our priority is the four main chapters. If time allows, we may add spatial-block cross-validation or compare MaxEnt with LightGBM. Other details can be adjusted during the project.
