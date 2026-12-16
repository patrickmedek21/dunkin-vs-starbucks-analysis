# Dunkin' vs. Starbucks: Who Wins Which Neighborhood, and Where Dunkin' Should Grow

![Title slide](images/title.png)

## Overview

This project looks at where Dunkin' and Starbucks put their stores and what that says about each brand's positioning. We matched **4,307 stores** to the Census income and population profile of their ZIP code across **10 U.S. cities** (1,295 neighborhoods, 41.5 million residents). Then we used regression, income elasticity and k-means segmentation to see how each brand's footprint follows neighborhood income, and turned the results into a growth plan for Dunkin'.

This was a team project for MKTG 6428 Data-Driven Marketing at Northeastern University (Fall 2026), with Carlos Melgar, Govind Alagappan and Sairaj V Khandare.

## Business Question

Does Dunkin' have a stronger presence than Starbucks in lower-income neighborhoods, and where should Dunkin' grow?

- **H1 (share):** Dunkin's share of the two brands' stores is higher in lower-income ZIPs than in higher-income ZIPs of the same city.
- **H2 (format):** A larger share of Dunkin' stores have a drive-thru in lower-income ZIPs than in higher-income ZIPs of the same city.

## Data

- **All The Places** (CC0): every U.S. Dunkin' and Starbucks store, with address, ZIP and drive-thru tag
- **U.S. Census Bureau, ACS 2020–2024 5-year estimates** by ZIP: median household income, population, transit commuting
- **U.S. Census Bureau, 2024 ZIP Gazetteer:** land area, for population density

The 10 city areas are Boston, New York, Philadelphia, Washington DC, Chicago, Detroit, Atlanta, Tampa, Miami and Los Angeles. Income groups are thirds (and fifths) of ZIP income **within each city**, so every city is compared with itself.

## Methods

The analysis was done in base R:

- OLS regression on 0/1 outcomes, with city fixed effects, so each coefficient is a difference in share
- Post-hoc pairwise comparisons with a Bonferroni adjustment
- Log-log regression for the income elasticity of store presence
- K-means segmentation (k = 4) on log income and log population density
- Segment attractiveness (size, competition, fit) and density benchmarks for market sizing

## Key Findings

- **H1 supported:** Dunkin' is 58% of stores in low-income ZIPs, 50% in middle and 39% in high. Within the same city, high-income ZIPs are **16 points** less Dunkin' (p < 0.001).
- **Starbucks follows income; Dunkin' doesn't:** income elasticity of store presence is **1.40 for Starbucks** (a luxury) and **0.26 for Dunkin'** (a necessity).
- **H2 supported:** with transit use and city held fixed, the drive-thru share is **24 points** lower in high-income ZIPs (p < 0.001).
- **Middle-income suburbs fit Dunkin' best:** it's the largest segment (13.2M people), coffee demand is already proven (5.4 Starbucks vs. 4.4 Dunkin' stores per 100k), and it has the highest drive-thru share (67%).
- **Where to grow:** **100 suburban ZIPs** have a Starbucks but no Dunkin' (3.5M people, 70 of them in Los Angeles).

**Recommendation:** Own everyday convenience instead of chasing Starbucks upmarket. Make drive-thru the default format outside transit-heavy cities, and open first in the 100 target ZIPs, backed by geo-targeted app offers.

## Selected Slides

### Starbucks follows income; Dunkin' doesn't
![Insight 1](images/insight1_income.png)

### Drive-thrus follow lower- and middle-income areas
![Insight 2](images/insight2_drive_thru.png)

### Four segments; middle-income suburbs fit Dunkin' best
![Insight 3](images/insight3_segments.png)

### Where to grow
![Insight 4](images/insight4_where_to_grow.png)

### Recommendations
![Recommendations](images/recommendations.png)

## Project Files

- `final-report.pdf`: full written report
- `final-presentation.pdf` / `final-presentation.pptx`: final team presentation
- `analysis.R`: full analysis (base R, nothing to install)
- `data/`: cleaned store and neighborhood data, the Census ZIP land-area file, and the Excel data workbook
- `outputs/`: every table (CSV) and chart (PNG) the script produces

To reproduce, run `Rscript analysis.R` from the repo root. The last line checks every result against the numbers in the deck and should read **"26 of 26 checks match"**.

## Limitations

Store locations stand in for demand, because store-level sales aren't public. The data is a single snapshot, and a ZIP code can mix rich and poor blocks. The regressions show patterns, not causes.

## Tools

**R** | Regression | Income Elasticity | K-Means Segmentation | STP / Targeting | Census Data | Data Visualization
