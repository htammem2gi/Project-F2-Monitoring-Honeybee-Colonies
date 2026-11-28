# HiveNavigator - Monitoring Honeybee Colonies

Course project for LTAT.02.002 Introduction to Data Science, University of Tartu, autumn 2026 (group F2).

Authors: Heleri Tammemägi and Annabel Jürjenson
Repository: https://github.com/htammem2gi/Project-F2-Monitoring-Honeybee-Colonies

## Motivation
When a honeybee colony swarms, the old queen and a large part of the bees leave the hive, and the beekeeper loses a lot of honey and bees. Checking every hive by hand takes a lot of time. Many hives have sensors (weight, temperatures, humidity, pressure), so we ask if the sensor data can tell the beekeeper which hives to check first.

## Goal
Predict, for every colony and every day, if the colony swarms in the next 7 days.

## Data
Daily data from 44 honeybee colonies, from February 2020 to June 2021: hive weight, five temperatures inside the hive, inside temperature, humidity, air pressure, outside temperature, and the beekeepers' log of events (swarms, feeding, treatment, honey harvest, deaths). The data is not changed by us, we only read it. The daily files are in folders ending in _d.

## Method
We made one table where one row is one colony on one day, and added new features (highest inside temperature, weight change, season). We use logistic regression and split the data by colony (5-fold grouped cross-validation), so a colony is never in the training and test data at the same time. We compare it with two baselines (always no swarm, and season only). Main measure: how many swarms get at least one warning in the 7 days before, when 5% of ordinary days get a warning.

## Files
- README.md - this file
- 

## How to repeat the analysis
1. Download this repository and the honeybee data.
2. Open IDS2026_HW10.ipynb in Google Colab (or Jupyter).
3. Set ROOT to the folder with the data and OUT to the folder where the prepared table is saved (first code cell with data preparation).
4. Make sure pandas, numpy, scikit-learn, matplotlib and pyarrow are installed.
5. Run all cells from the top. The notebook prepares the data, runs the cross-validation, and prints the tables and graphs.
