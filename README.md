# HiveNavigator - Monitoring Honeybee Colonies

Course project for LTAT.02.002 Introduction to Data Science, University of Tartu, autumn 2026 (group F2).

Authors: Heleri Tammemägi and Annabel Jürjenson
Repository: https://github.com/htammem2gi/Project-F2-Monitoring-Honeybee-Colonies

## Motivation
When a honeybee colony swarms, the old queen and a large part of the bees leave the hive, and the beekeeper loses a lot of honey and bees. Checking every hive by hand takes a lot of time. Many hives have sensors (weight, temperatures, humidity, pressure), so we ask if the sensor data can tell the beekeeper which hives to check first.

## Goal
Predict, for every colony and every day, if the colony will swarm within the next 7 days, using only information available by the end of that day.

## Data
We use the BeeObserver citizen-science dataset:

> Senger, D., Gruber, C., Kluss, T. & Johannsen, C. (2024). Weight, temperature and humidity sensor data of honey bee colonies in Germany, 2019–2022. *Data in Brief*, 52, 110015. https://doi.org/10.1016/j.dib.2023.110015
>
> Data: https://zenodo.org/records/10407693 (file `bob_publication_data.zip`)

This is daily data from 44 honeybee colonies, from February 2020 to June 2021. It includes hive weight, five temperatures inside the hive, inside temperature, humidity, air pressure, outside temperature, and the beekeepers' log of events (swarms, feeding, treatment, honey harvest, deaths). The data is not changed by us, we only read it. <br>
From the `events` folder we use the daily files (folders ending in `_d`) in `swarming` and `not_swarming`: three-month periods before recorded swarms and matching periods from colonies that did not swarm. `died` and `not_died` are only used to count colony deaths. After preparation the table has 3,175 rows (one colony on one day) from 44 colonies at 23 locations between February 2020 and June 2021, with 17 recorded swarms in 13 colonies.

The data is **not included in this repository** (about 5 GB). Download it from Zenodo as described below.

## Method
1. We made one table where one row is one colony on one day, built the target `y` and added new features (highest inside temperature, weight change, season).
2. We use logistic regression and split the data by colony (5-fold grouped cross-validation), so a colony is never in the training and test data at the same time. We compare it with two baselines (always no swarm, and season only). Logistic regression (median filling of missing values, standardisation, L2 regularisation `C = 0.1`, balanced class weights). We also tried other `C` values, four extra trend features, a random forest and gradient boosting.
4. Main measure: how many swarms get at least one warning in the 7 days before, when 5% of ordinary days get a warning.
5. We check whether absolute air pressure acts as a stand-in for the apiary's altitude (non-parametric test), and how stable the results are over 20 random splits, grouped by colony and by location.

## Files
| File | Contents |
|---|---|
|README.md | this page |
|required_packages.txt | Python packages needed to run the notebook |
|swarm_prediction.ipynb | The whole analysis |
|figures/ | Poster figures made by the notebook |
| poster.pdf |The final project poster |

## How to repeat the analysis
1. Download this repository and the honeybee data.
2. Open IDS2026_HW10.ipynb in Google Colab (or Jupyter).
3. Set ROOT to the folder with the data and OUT to the folder where the prepared table is saved (first code cell with data preparation).
4. Make sure pandas, numpy, scikit-learn, matplotlib and pyarrow are installed.
5. Run all cells from the top. The notebook prepares the data, runs the cross-validation, and prints the tables and graphs.
