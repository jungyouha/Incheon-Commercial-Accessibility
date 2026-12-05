# Commercial Density and Public Transit Accessibility in Incheon

### A K-Means Spatial Clustering Analysis of Songdo International City and Urban Incheon

**English** | [한국어](README_KR.md)

> CDS 230 · Exam 2 Extra Credit #2
> Algorithm: K-Means Clustering (scikit-learn) · Environment: Google Colab (Python 3)

---

## Table of Contents

1. [Background](#1-background)
2. [Research Objective](#2-research-objective)
3. [Research Questions](#3-research-questions)
4. [Datasets](#4-datasets)
5. [Methodology](#5-methodology)
6. [Key Parameters](#6-key-parameters)
7. [Key Results](#7-key-results)
8. [Implications](#8-implications)
9. [Limitations](#9-limitations)
10. [How to Run](#10-how-to-run)
11. [Repository Structure](#11-repository-structure)

---

## 1. Background

Songdo, Cheongna, and Yeongjong form the Incheon Free Economic Zone (IFEZ). In 2023, the IFEZ Authority announced a transportation task force to address commuting congestion and public transit inconvenience in these districts ([Kyeonggi Ilbo, 2023](https://www.kyeonggi.com/article/20230508580243)).

Public transit accessibility shapes where people can easily reach businesses, so a spatial mismatch between commercial clusters and transit supply is both a transportation issue and an issue for Incheon's local economy. This project uses public data to measure that mismatch objectively, **without assuming in advance** that poor transit access causes commercial decline.

## 2. Research Objective

- Identify areas in urban Incheon where **commercial density is high but public transit accessibility is low**.
- Examine how **Songdo** differs from other parts of Incheon, including the other IFEZ districts (Cheongna and Yeongjong).
- Translate the results into a **priority list** that could support bus route planning and transit investment decisions.

> **Note on interpretation:** In this project, *commercial density* means the number of businesses in an area. It is **not** a measure of sales, revenue, or economic vitality.

## 3. Research Questions

| | Question |
|---|---|
| **RQ1 (main)** | Does a type of area with high commercial density but low public transit accessibility exist in Incheon? How does Songdo compare with other parts of Incheon? |
| **RQ2 (supporting)** | Does rail accessibility differ by business category? Is the pattern different in Songdo? |

## 4. Datasets

Raw data files are **not included** in this repository. Download them from the official sources below and upload them to Colab before running the notebook.

| # | Dataset | Provider | Reference date | Download |
|---|---|---|---|---|
| 1 | Small Business Commercial District Information (Incheon) | Small Enterprise and Market Service | 2026-09 | [data.go.kr/data/15083033](https://www.data.go.kr/data/15083033/fileData.do) |
| 2 | Incheon Ridership by Bus Stop | Incheon Metropolitan City | 2026-09-30 | [data.go.kr/data/15048264](https://www.data.go.kr/data/15048264/fileData.do) |
| 3 | National Bus Stop Location Information | Ministry of Land, Infrastructure and Transport | 2026-11-09 | [data.go.kr/data/15067528](https://www.data.go.kr/data/15067528/fileData.do) |
| 4 | National Urban Railway Station Standard Data | Korea National Railway | 2026-06-30 | [data.go.kr/data/15013205](https://www.data.go.kr/data/15013205/standard.do) → download from the [KRIC Railway Data Portal](https://data.kric.go.kr) |

**Link verification**

| # | Check against the file used |
|---|---|
| 1 | Same dataset (Small Enterprise and Market Service, quarterly CSV). The portal page lists only a partial column list and does not show regional file names, so the Incheon file name could not be confirmed on the page itself. |
| 2 | Matches exactly: the portal lists the `_20260930` file with 6,856 rows and the same 8 columns. |
| 3 | Matches: same 9 columns; the portal page was last modified on 2026-11-09, the same date as the file used. |
| 4 | Same schema (station number, station name, line, coordinates, operator, etc.), but the data.go.kr page shows an older file (`_20241231`) and redirects downloads to the provider's own site. The file used (1,099 rows, reference date 2026-06-30) is a newer version, so download it through the railway data portal linked above. |

The files used in this analysis were named as follows (the portal may provide newer versions):

```
소상공인시장진흥공단_상가(상권)정보_인천_202609.csv
인천광역시_정류장별 이용승객 현황_20260930.csv
국토교통부_전국 버스정류장 위치정보_20261109.csv
전체_도시철도역사정보_20260630.xlsx
```

### Dataset summary

| Dataset | Rows × Columns | Role in analysis | Key variables |
|---|---|---|---|
| Commercial district info | 136,379 × 39 | Commercial density, business mix | Business category, district, coordinates |
| Ridership by bus stop | 6,856 × 8 | Bus ridership (interpretation) | Stop ID, boardings, alightings, daily average |
| Bus stop locations | 227,102 × 9 (Incheon: 9,657) | Coordinates for bus stops | Mobile short ID, latitude, longitude |
| Urban railway stations | 1,099 × 15 | Rail accessibility | Station name, line, latitude, longitude |

### Data preparation

| Step | Result |
|---|---|
| Commercial data: exclude Ganghwa-gun and Ongjin-gun (rural/island areas) | −7,286 businesses |
| Commercial data: remove suspected duplicate registrations (same name, address, floor) | −1,228 businesses |
| **Final businesses** | **127,865** (Songdo: 9,218) |
| Bus stops: keep Incheon BIS records only | 7,197 stops with a join key |
| Ridership ↔ bus stop coordinates (join on mobile short ID) | **6,835 / 6,856 matched (99.69%)**, stop name agreement 97.5%, unmatched ridership share 0.025% |
| Railway: exclude Incheon Airport Maglev (converted in Oct 2025 from urban railway to a tourism/airport-access guideway facility) | −6 records |
| Railway: keep stations within ~3 km of the study area, merge transfer stations (same name within 500 m) | **134 stations** (20 transfer stations merged) |

Yeongjong is included because it is an urban area connected by bridges and the Airport Railroad, and it is part of IFEZ. Mac-uploaded Korean file names (NFD normalization) are handled in the notebook.

## 5. Methodology

```
Data cleaning & joining
        ↓
500 m × 500 m grid (cells with ≥ 5 businesses)
        ↓
Feature engineering → EDA (skewness, correlation, outliers)
        ↓
Standardization → K selection (Elbow, Silhouette, Davies-Bouldin, ARI)
        ↓
K-Means (K = 5) → cluster profiling → regional comparison (χ² test) → maps
        ↓
RQ2: business-level analysis (Kruskal-Wallis, ε²)
        ↓
Sensitivity analysis (7 scenarios)
```

### 5-1. Unit of analysis

- Urban Incheon (excluding Ganghwa and Ongjin) divided into **500 m × 500 m grid cells**, approximately a 5–7 minute walk.
- Cells with fewer than 5 businesses are excluded as non-commercial: 1,390 → **1,055 cells**, which still contain **127,144 businesses (99.4%)**.
- Grid cells by region: Other Incheon 813, Yeongjong 135, **Songdo 66**, Cheongna 41.

### 5-2. Indicators

| Concept | Indicator | Used in K-Means |
|---|---|---|
| Commercial density | Number of businesses in the cell | ✅ log(1 + x) |
| Bus accessibility | Number of bus stops within 500 m | ✅ no transform |
| Rail accessibility | Distance to the nearest railway station (m) | ✅ floored at 100 m, then log |
| Bus ridership | Sum of daily boardings and alightings within 500 m | ❌ interpretation only |
| Business diversity | Normalized Shannon entropy (10 categories) | ❌ interpretation only |

The cell center is the **mean location of businesses in the cell**, which represents where commercial activity actually occurs.

### 5-3. Evidence-based feature selection (EDA)

| Decision | Evidence |
|---|---|
| Log transform for business count | Skewness 3.46 → 0.23 |
| **No** transform for bus stop count | Raw skewness 0.41; log transform worsened it to −1.24 |
| Log transform for station distance | Skewness 2.34 → −0.24 (with 100 m floor) |
| 100 m floor for station distance | Differences below 100 m are not meaningful ("at the station"); applied to 15 cells; removes all \|z\| > 3 values |
| Bus ridership moved to interpretation | Spearman r = 0.80 with bus stop count, meeting the **pre-defined** redundancy rule (\|r\| ≥ 0.8) |
| Business diversity moved to interpretation | Rises monotonically with business count (median 0.47 → 0.81 across size bins; r = 0.75), so it largely re-measures density |
| Outliers kept | Top cells are real commercial hubs (e.g., Bupyeong, Guwol, Songdo-1-dong); low-ridership cells are real rural areas in Yeongjong |

### 5-4. Why K-Means

| Reason | Explanation |
|---|---|
| **No labels exist** | There is no official classification of "transit-poor commercial areas". The task is to *discover* area types, which calls for unsupervised learning rather than classification or regression. |
| **Interpretable centroids** | Each K-Means centroid is the average profile of a cluster in standardized units (e.g., "density +1.05, station distance −1.30"). These profiles translate directly into named area types that policymakers can read. |
| **Fits the feature design** | After EDA, the model uses three continuous, standardized features. K-Means relies on Euclidean distance, which suits this low-dimensional, same-scale setting. |
| **Stable and reproducible** | With `k-means++` initialization and 50 restarts, results were identical across random seeds (ARI = 1.000 at K = 5). |
| **Comparable across scenarios** | The same pipeline could be rerun quickly for every sensitivity scenario (different K, grid sizes, radii). |
| **Covered in the course** | K-Means is one of the algorithms covered in CDS 230, as required by the assignment. |

**Known weaknesses and how they were addressed:** K-Means assumes roughly spherical clusters, requires choosing K, and is sensitive to outliers and feature scale. These were handled with log transforms, a 100 m distance floor, standardization, multiple K-selection metrics, stability checks, and sensitivity analysis. The weak Silhouette (0.284) is reported as a limitation.

### 5-5. Choosing K

| K | WCSS | Silhouette | Davies-Bouldin | Min. cluster (%) | Stability (ARI) |
|---|---|---|---|---|---|
| 2 | 1644.6 | **0.410** | **0.957** | 46.6 | 0.999 |
| 3 | 1337.7 | 0.348 | 1.183 | 24.6 | 0.999 |
| 4 | 1092.2 | 0.280 | 1.221 | 20.2 | 0.999 |
| **5** | **939.3** | **0.284** | **1.139** | **16.4** | **1.000** |
| 6 | 852.3 | 0.275 | 1.129 | 12.1 | 0.937 |
| 7 | 764.5 | 0.264 | 1.167 | 9.2 | 0.995 |
| 8 | 701.5 | 0.265 | 1.066 | 7.0 | 0.958 |
| 9 | 649.3 | 0.254 | 1.093 | 7.5 | 0.949 |
| 10 | 612.5 | 0.248 | 1.067 | 6.8 | 0.845 ❌ |

WCSS reduction when adding one cluster:

| K → K + 1 | 2→3 | 3→4 | 4→5 | 5→6 | 6→7 | 7→8 | 8→9 | 9→10 |
|---|---|---|---|---|---|---|---|---|
| Reduction (% of WCSS at K = 2) | 18.7 | 14.9 | 9.3 | 5.3 | 5.3 | 3.8 | 3.2 | 2.2 |
| Reduction (% of WCSS at K) | 18.7 | 18.4 | 14.0 | 9.3 | 10.3 | 8.2 | 7.4 | 5.7 |

Measured against WCSS at K = 2, the gain from one more cluster drops from 9.3% (4→5) to 5.3% (5→6), roughly halving, and stays at or below 5.3% afterwards. Measured against the previous K, however, the reduction falls from 14.0% to 9.3% and then rises to 10.3% (6→7). **The elbow is therefore not sharp**, and the Elbow Method was treated as supporting evidence only.

**K = 5 was selected** because several criteria point to it together: the WCSS gain roughly halves after K = 5 (relative to K = 2), K = 5 is the local Silhouette maximum among K ≥ 4, its Davies-Bouldin index is better than K = 3 or K = 4, and it is perfectly stable (ARI = 1.000). K = 2 has the highest Silhouette but only separates "core vs. periphery", which cannot distinguish bus-oriented from rail-oriented accessibility. Selection rules were defined **before** the results were seen.

## 6. Key Parameters

| Parameter | Value | Meaning |
|---|---|---|
| `n_clusters` | 5 | Number of clusters |
| `init` | `'k-means++'` | Spreads initial centroids apart for better convergence |
| `n_init` | 50 | Runs 50 initializations and keeps the lowest-WCSS result |
| `random_state` | 42 | Reproducibility |
| Scaler | `StandardScaler` | Puts features with different units on the same scale |
| Grid size | 500 m | Unit of analysis |
| Bus stop radius | 500 m | Walking catchment for bus stops |
| Minimum businesses per cell | 5 | Defines a commercial cell |
| Station distance floor | 100 m | Treats distances < 100 m as equivalent |
| Stability seeds | 0–4 | Used to compute ARI across reruns |

## 7. Key Results

### 7-1. Cluster profiles (K = 5)

Cluster centroids (z-scores). For `log_station_dist`, higher means **farther** from a station.

| Cluster | Name | log_businesses | bus_stops_500m | log_station_dist |
|---|---|---|---|---|
| 1 | Low density · Transit-poor | −0.90 | −1.01 | +0.97 |
| 2 | Low density · Near station | −0.86 | −0.36 | −0.46 |
| 3 | Medium density · Far from rail | +0.18 | +0.08 | +0.43 |
| 4 | High density · Bus-oriented | +0.96 | +1.50 | −0.03 |
| 5 | High density · Near station | +1.05 | +0.40 | −1.30 |

Cluster medians in original units (bus ridership and diversity were **not** used for clustering):

| Cluster | Cells | Businesses | Bus stops (500 m) | Station distance (m) | Bus ridership (500 m) | Diversity |
|---|---|---|---|---|---|---|
| 1 Low density · Transit-poor | 291 | 11 | 6 | 1,972.5 | 309.3 | 0.6 |
| 2 Low density · Near station | 187 | 14 | 10 | 632.0 | 1,798.7 | 0.6 |
| 3 Medium density · Far from rail | 194 | 65 | 14 | 1,226.4 | 3,063.0 | 0.7 |
| 4 High density · Bus-oriented | 173 | 195 | 25 | 883.6 | 8,463.5 | 0.8 |
| 5 High density · Near station | 210 | 218.5 | 17 | 309.3 | 6,689.4 | 0.8 |

The two PCA components explain 88.0% of the variance. Bus ridership, which was not used for clustering, is lowest in the low-density clusters (1–2) and highest in the high-density clusters (4–5), and it peaks in **Cluster 4** (8,463.5), the bus-oriented cluster with the most bus stops, rather than in Cluster 5 (6,689.4). This pattern is consistent with the cluster characteristics and supports the validity of the segmentation, but ridership does **not** follow the cluster numbering exactly.

### 7-2. RQ1: Is there a high-density, low-accessibility type?

- At the 500 m scale, **no cluster combines high commercial density with low bus *and* low rail accessibility.** Every high-density cluster has strong access by at least one mode.
- The mismatch appears in two forms instead: **Cluster 3** (medium density, far from rail, average bus supply) and **Cluster 4** (high density, relying on buses rather than rail).

### 7-3. Songdo vs. the rest of Incheon

Share of grid cells by cluster (%):

| Region | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Songdo | 13.6 | 27.3 | 21.2 | 12.1 | 25.8 |
| Cheongna | 22.0 | 7.3 | 39.0 | 31.7 | 0.0 |
| Yeongjong | 66.7 | 11.9 | 14.1 | 2.2 | 5.2 |
| Other Incheon | 22.5 | 18.5 | 17.8 | 18.3 | 22.9 |

Share of businesses by cluster (%):

| Region | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Songdo | 1.1 | 3.3 | **17.4** | 28.8 | 49.4 |
| Cheongna | 2.1 | 1.0 | 21.7 | **75.2** | **0.0** |
| Yeongjong | 29.5 | 3.3 | 25.3 | 20.0 | 22.0 |
| Other Incheon | 2.7 | 2.4 | 11.6 | 32.6 | 50.7 |

- **Songdo's cluster distribution differs significantly from the rest of Incheon** (χ² = 10.89, df = 4, p = 0.0279; no expected count below 5).
- About half of Songdo's businesses are in station-area cells (49.4%, similar to Other Incheon's 50.7%), but the share in **far-from-rail** cells is higher (17.4% vs. 11.6%).
- On the map, station-area cells follow the **Incheon Line 1 corridor**, while far-from-rail cells sit on the corridor's eastern and southern edges.
- **Cheongna:** 0% of businesses are in high-density station-area cells; 75.2% are in the bus-oriented cluster.
- **Yeongjong:** 66.7% of grid cells are low-density and transit-poor.

### 7-4. RQ2: Rail accessibility by business category

- Across Incheon, differences between categories are statistically significant but **practically very small**: Kruskal-Wallis H = 766.5, p = 3.47 × 10⁻¹⁵⁹, **ε² = 0.006**. Median station distance ranges from 467 m (health care) to 664 m (education).
- In **Songdo**, everyday service categories are located farther from stations than elsewhere in Incheon:

| Category | Songdo median distance | Other Incheon | Within 500 m of a station (Songdo − Other) |
|---|---|---|---|
| Health care | 873 m | 459 m | −12.0 %p |
| Education | 1,003 m | 627 m | −10.3 %p |
| Arts & sports | 846 m | 500 m | −9.9 %p |

- Songdo's business mix leans toward science & technology (20.2% vs. 8.5%) and education (12.9% vs. 7.1%).

### 7-5. Sensitivity analysis

| Scenario | Cells | Silhouette | High-density, dual-low clusters | Songdo χ² p | Songdo / Other businesses in dual-low cluster (%) | Cheongna: high-density station area (%) | Cheongna: high-density non-station area (%) |
|---|---|---|---|---|---|---|---|
| Baseline (500 m, K = 5) | 1,055 | 0.284 | 0 | 0.0279 | 0.0 / 0.0 | 0.0 | 75.2 |
| K = 3 | 1,055 | 0.348 | 0 | 0.0308 | 0.0 / 0.0 | 0.0 | 85.1 |
| K = 4 | 1,055 | 0.280 | 0 | 0.0015 | 0.0 / 0.0 | 0.0 | 82.6 |
| K = 6 | 1,055 | 0.275 | 0 | 0.0493 | 0.0 / 0.0 | 0.0 | 75.2 |
| 250 m grid | 2,349 | 0.272 | **1** | 0.0247 | **35.5 / 19.5** | 0.0 | 47.6 |
| Min. 10 businesses | 882 | 0.280 | 0 | 0.0067 | 0.0 / 0.0 | 0.0 | 79.1 |
| Bus radius 300 m | 1,055 | 0.272 | **1** | 0.0951 | 21.0 / 15.8 | 0.0 | 95.6 |

| Conclusion | Robustness |
|---|---|
| Cheongna has no high-density station-area commerce | ✅ Very robust (0.0% in all 7 scenarios) |
| Songdo's distribution differs from the rest of Incheon | ✅ Mostly robust (p < 0.05 in 6 of 7 scenarios) |
| No high-density, dual-low-accessibility type exists | ⚠️ **Scale-dependent:** absent at 500 m, present at the 250 m grid and 300 m radius |

At the **250 m grid**, 35.5% of Songdo's businesses fall into a high-density, relatively low-accessibility cluster, about 1.8 times the share in Other Incheon (19.5%). Within Songdo, these cells are concentrated in **Songdo-3-dong (12 cells, 1,467 businesses)** and **Songdo-2-dong (8 cells, 1,094 businesses)**. This is an example of the **Modifiable Areal Unit Problem (MAUP)**. The cluster's median is still 15 bus stops within 500 m, so it indicates **relatively** lower accessibility given commercial density, **not** an absolute transit gap.

### 7-6. Priority list: commercial cells with a rail gap

Criteria: grid cells in **Cluster 3 or Cluster 4** whose nearest railway station is **at least 1 km** away, sorted by number of businesses.

**198 cells, 28,532 businesses (22.4% of all analyzed businesses).**

| Region | Cells | Businesses | Median station distance (m) |
|---|---|---|---|
| Other Incheon | 137 | 17,581 | 1,326 |
| Cheongna | 29 | 5,580 | 2,475 |
| Songdo | 12 | 2,711 | 1,155 |
| Yeongjong | 20 | 2,660 | 2,654 |

Top 10 cells by number of businesses (full list in `priority_rail_gap.csv`):

| Rank | Region | Administrative dong | Cluster | Businesses | Bus stops (500 m) | Bus ridership (500 m) | Station distance (m) | Nearest station |
|---|---|---|---|---|---|---|---|---|
| 1 | Songdo | Songdo-1-dong | 4 | 1,314 | 26 | 13,332 | 1,362 | Campus Town |
| 2 | Cheongna | Cheongna-1-dong | 4 | 952 | 27 | 10,876 | 2,318 | Gajeong (Luwon City) |
| 3 | Cheongna | Cheongna-2-dong | 4 | 805 | 24 | 8,140 | 2,752 | Gajeong (Luwon City) |
| 4 | Yeongjong | Yeongjong-1-dong | 4 | 662 | 21 | 4,917 | 4,171 | Yeongjong |
| 5 | Other Incheon | Gyesan-4-dong | 4 | 645 | 26 | 10,963 | 1,045 | Imhak |
| 6 | Cheongna | Cheongna-2-dong | 4 | 612 | 21 | 4,359 | 2,871 | Cheongna International City |
| 7 | Songdo | Songdo-3-dong | 3 | 566 | **5** | 893 | 1,239 | Knowledge Information Industry Complex |
| 8 | Other Incheon | Hagik-2-dong | 4 | 553 | 29 | 9,685 | 1,760 | Songdo (Suin Line) |
| 9 | Cheongna | Cheongna-3-dong | 4 | 517 | 19 | 4,140 | 2,627 | Cheongna International City |
| 10 | Yeongjong | Yeongjong-2-dong | 4 | 494 | 26 | 6,978 | 4,076 | Yeongjong |

- The largest single cell in the list is in **Songdo-1-dong** (1,314 businesses, 1,362 m from the nearest station).
- A **Songdo-3-dong** cell (rank 7) combines 566 businesses with only 5 bus stops within 500 m and a station 1,239 m away, making it a notable case for local review.
- Four of the top 10 cells are in **Cheongna**, each 2.3–2.9 km from the nearest station.

## 8. Implications

1. **Prioritizing bus routes and demand-responsive transit (DRT):** The priority list identifies 198 commercial cells (28,532 businesses) in Clusters 3–4 that are at least 1 km from a station (`priority_rail_gap.csv`). It can serve as a starting point for route adjustment and DRT placement.
2. **Connecting Songdo's off-corridor neighborhoods:** Areas away from the Line 1 corridor, such as Songdo-2-dong and Songdo-3-dong, are candidates for feeder or shuttle links to stations.
3. **Bridging Cheongna's rail gap:** Cheongna's commerce relies on buses rather than rail in every scenario. The Seoul Line 7 Cheongna extension is reported to be delayed to the first half of 2031 ([Kyeonggi Ilbo, 2026](https://kyeonggi.com/article/20260702580286)), so the bus service level for these commercial areas is worth reviewing in the interim.
4. **Interpreting well-served areas with care:** For high-density areas that already have good access by at least one mode, transit supply as measured here (stop counts and station distance) is less likely to be the main constraint, so other factors such as rents or competition should also be examined. Transit effects **cannot be ruled out**, however: this analysis does not measure service frequency, crowding, transfer burden, or travel time, any of which could still affect these commercial areas.

**Without this analysis**, transit budgets could be allocated by intuition or complaint volume rather than by where commercial activity and transit supply actually diverge, and relative gaps visible only at finer scales (such as those in Songdo) could go unnoticed. These results are a screening tool for where to look more closely, not proof of where transit causes commercial problems.

## 9. Limitations

- **Business count is not economic performance.** The analysis measures concentration of businesses, not sales or decline.
- **No causal inference.** This is a cross-sectional analysis; it cannot tell whether transit attracts commerce or commerce attracts transit.
- **Simplified accessibility measures.** Only bus stop counts and straight-line station distances were used; service frequency, number of routes, and walking networks were not included.
- **Scale dependence (MAUP).** One conclusion changed with grid size and radius.
- **Weak cluster structure.** A Silhouette of 0.284 indicates that area types lie on a continuous spectrum rather than in sharply separated groups.
- **Single month of ridership.** Bus ridership covers September 2026 only and may include the Chuseok holiday.
- **Station distance is not transit dependence.** Actual travel modes by business category would require travel survey data.
- **Bus coverage.** Ridership comes from Incheon city buses; 21 stops (0.025% of ridership) could not be matched to coordinates.

## 10. How to Run

1. Download the four datasets from the links in [Section 4](#4-datasets).
2. Open `Incheon_Analysis.ipynb` in [Google Colab](https://colab.research.google.com/).
3. Upload the four files using the **📁 Files** panel (they go to `/content/`).
4. Run the font installation cell, then select **Runtime → Restart session**.
5. Select **Runtime → Run all**.

Files are located by keyword, so minor file name differences and Mac (NFD) Korean file names are handled automatically.

**Requirements** (preinstalled in Colab): `pandas`, `numpy`, `scipy`, `scikit-learn`, `matplotlib`, `seaborn`, `openpyxl`, plus the Nanum Gothic font for Korean labels.

**Outputs generated by the notebook:**

| File | Description |
|---|---|
| `grid_500m.csv` | Grid-level indicators |
| `grid_500m_clustered.csv` | Grid-level indicators with cluster labels |
| `priority_rail_gap.csv` | Commercial cells in Clusters 3–4 located ≥ 1 km from a station |

## 11. Repository Structure

```
.
├── Mini_Reprot_Jungyou_Ha.pdf        #Report   
├── README.md            # English
├── README_KR.md         # Korean
└── Incheon_Analysis.ipynb   # Full analysis (Google Colab)
```
