
# Bellabeat Wellness Analysis
### Google Data Analytics Capstone Project

## Project Overview

Bellabeat is a wellness technology company that develops smart products designed to help women monitor and improve their health.

This case study explores Fitbit smart-device data to identify patterns in physical activity and sleep. The goal is to translate these findings into actionable, data-driven marketing recommendations for Bellabeat's Leaf wellness tracker.

## Business Task

Analyze consumer smart-device usage to identify trends that could help Bellabeat improve its marketing strategy and better engage potential customers.

### Key Business Questions

1. What are the main trends in smart-device usage?
2. How could these trends apply to Bellabeat customers?
3. How can these insights influence Bellabeat's marketing strategy?


## Data Sources and Tools

**Dataset:** [FitBit Fitness Tracker Data](https://www.kaggle.com/datasets/arashnic/fitbit), publicly available on Kaggle through Mobius (CC0 license).

**Period:** April 12 – May 12, 2016.

**Files Analyzed:**
- `dailyActivity_merged.csv` – Daily steps, calories, and activity levels.
- `sleepDay_merged.csv` – Sleep duration and time spent in bed.

**Tools Used:**
- **Google Sheets:** Data cleaning, transformation, validation, and statistical analysis.
- **Tableau Public:** Data visualization and interactive dashboards.

## Data Preparation and Cleaning

The datasets were examined for duplicates, missing values, and inconsistencies before analysis.

- Reviewed **940 daily activity records** and **413 sleep records**.
- Identified and removed **3 duplicate sleep records**, leaving **410 unique sleep records**.
- Aligned participant IDs and dates to compare daily activity with sleep.
- Checked zero-step entries and evaluated data consistency.
- Used matched activity and sleep records for further analysis.

## Data Credibility — ROCCC Assessment

- **Reliable:** Partially reliable; limited participant sample.
- **Original:** Third-party Fitbit data, not collected directly by Bellabeat.
- **Comprehensive:** 33 activity participants and 24 sleep participants, with limited demographic information.
- **Current:** Historical data from 2016, limiting its relevance to present-day behavior.
- **Cited:** Publicly available and attributed to Mobius on Kaggle.

**Limitation:** Findings are exploratory and should not be generalized to all Bellabeat customers without additional, more representative data.
