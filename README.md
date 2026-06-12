# Big Data GPS Trajectory Classification (COMP4124)

Distributed KMeans and DBSCAN clustering pipeline on 11 million GPS trajectory points, built on PySpark + Databricks, to classify bicycle vs. walking movement patterns from the GeoLife dataset. Co-authored with a team paper submitted to COMP4124.

---

## Overview

The GeoLife GPS dataset (Microsoft Research) contains labelled GPS traces from 182 users in Beijing — over 6.3 million walk points and 4.7 million bike points across thousands of `.plt` trajectory files. The goal was to determine whether unsupervised clustering on engineered movement features could recover the walk/bike distinction without using labels.

**Feature engineering (Pre-Processing):** Raw GPS points are parsed, filtered to labelled transport-mode windows, segmented into fixed-granularity chunks, and two features are extracted per segment: `avg_speed` (metres/second) and `avg_heading_change` (mean absolute bearing change between consecutive points, in degrees). These two features capture the qualitative difference between walking (slow, curved paths) and cycling (fast, straighter paths).

**Distributed implementation:** Both algorithms were implemented as custom Spark RDD `mapPartitions` operations rather than off-the-shelf MLlib calls. KMeans uses a partition-level fit followed by a centroid aggregation step across all partition results. DBSCAN runs locally per partition using scikit-learn. A spatial partitioning strategy buckets points by geographic grid cell (`lat_bucket`, `lon_bucket`) to co-locate nearby trajectories, improving cluster quality compared to default random Spark partitioning.

**Experiments:** 200 runs per algorithm × 2 transport modes — sweeping 5 core counts (2, 4, 6, 8, 10), 2 partition strategies (Custom/Normal), 4 partition counts (10, 20, 30, 40), and 5 data fractions (0.2 – 1.0). All results are recorded in `WALK_Summary.xlsx` and `BIKE_Summary.xlsx`; plots are in `visualisation.ipynb`.

---

## Key Results

| Algorithm | Mode | Silhouette Score (sample) |
|---|---|---|
| KMeans | WALK | 0.581 |
| KMeans | BIKE | **0.705** |
| DBSCAN | WALK | — (one-cluster result) |
| DBSCAN | BIKE | 0.695 |

- Custom spatial partitioning consistently produced higher silhouette scores than random Spark partitioning
- KMeans execution time: sub-second per run (0.66–0.86 s for 40% data fraction, 4 cores)
- DBSCAN was near-instantaneous per partition but collapsed to a single cluster for WALK data under tested hyperparameters
- Speed-up analysis across 2–10 cores is in the visualisation notebook

---

## Team Contributions

| Section | Members |
|---|---|
| Pre-Processing & Feature Engineering | Rahul Ravi, Ryan Thomas, Anurag Chavan |
| Distributed KMeans | Rahul Ravi, Anurag Chavan |
| Distributed DBSCAN | Rahul Ravi, Ryan Thomas |
| Visualisations | All members |

---

## Files

```
Big_Data_Coursework_Submission_Notebook_Team_22.ipynb  — main pipeline
visualisation.ipynb                                    — result plots
WALK_Summary.xlsx                                      — experiment results (walk, all 200 runs)
BIKE_Summary.xlsx                                      — experiment results (bike, all 200 runs)
COMP4124_Team_22_Big_Data_Paper.pdf                    — co-authored academic paper
```

---

## Requirements

This notebook was developed and run on a **Databricks cluster** (Spark 3.x). It will not run in a standard Jupyter environment without a Spark installation.

Dataset: [GeoLife GPS Trajectories 1.3](https://www.microsoft.com/en-us/research/publication/geolife-gps-trajectory-dataset-user-guide/) (Microsoft Research). Place the extracted data at `geolife_trajectories_1_3/Data/` relative to the notebook.

```
pip install pandas numpy scikit-learn matplotlib seaborn openpyxl
# Plus: PySpark 3.x, running on a Databricks cluster or local Spark installation
```
