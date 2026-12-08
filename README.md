
# Bellabeat Wellness Analysis
### Google Data Analytics Capstone Project


## Interactive Project Presentation

🚀 **[Explore the Bellabeat Interactive Dashboard & Case Study](https://grin-sky.github.io/Bellabeat-Wellness-Analysis/)**

Explore the project through an interactive, slide-based presentation featuring key findings, activity and sleep patterns, and business recommendations.

For a detailed explanation of the methodology, analysis, and conclusions, continue reading below.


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


## Analysis and Key Findings

The analysis examined 410 matched activity and sleep records to understand daily movement patterns, sleep duration, and potential relationships between the two.

### 1. Daily Activity Patterns
- Average daily steps: **8,515**.
- Median daily steps: **8,913**.
- Sunday recorded the lowest average activity, at **6,933 steps**.

**Insight:** Activity levels varied across the week, suggesting opportunities to encourage more consistent movement, particularly on Sundays.

### 2. Sleep Patterns
- Average sleep duration: **6.99 hours**.
- Median sleep duration: **7.21 hours**.
- **24.4%** of matched records showed fewer than six hours of sleep.

**Insight:** A substantial proportion of recorded nights involved relatively short sleep durations, highlighting the potential value of sleep-awareness features.

### 3. Relationship Between Steps and Sleep
- Pearson correlation: **-0.190** across 410 matched records.
- This indicates a weak negative linear relationship between daily steps and sleep duration.
- After excluding 22 records with fewer than three hours of sleep, the correlation was **-0.295** across 388 records.

**Insight:** Higher step counts were not associated with longer sleep in this sample. The relationship remained negative after the sensitivity check, but correlation does not establish causation.


## Marketing Recommendations

Based on the analysis, three strategies are proposed for Bellabeat:

### 1. Encourage Consistent Activity
- Introduce personalized movement reminders and achievable daily step goals.
- Consider weekend engagement campaigns, particularly on Sundays when average activity was lowest.

### 2. Promote Sleep Awareness
- Highlight Leaf's sleep-tracking features in wellness marketing.
- Encourage users to monitor sleep consistency alongside physical activity.
- Provide personalized insights without assuming that higher activity automatically improves sleep.

### 3. Strengthen Personalized Engagement
- Use activity and sleep trends to develop relevant wellness messages.
- Explore personalized challenges, progress summaries, and gentle reminders to encourage sustained engagement.

## Conclusion

The analysis revealed variations in daily activity, a notable proportion of short sleep records, and a weak negative relationship between steps and sleep duration.

These findings suggest opportunities for Bellabeat to support consistent movement and greater sleep awareness through personalized engagement.

However, because the dataset is historical and contains a limited participant sample, the recommendations should be validated using more recent and representative customer data.

## Future Research Opportunities

- Validate findings using a larger, more recent dataset.
- Explore additional behavioral patterns and user segments.
- Evaluate the effectiveness of proposed engagement strategies through controlled testing.

  
## Spreadsheet Analysis

📊 **[Explore the Google Sheets Analysis](https://docs.google.com/spreadsheets/d/1ebWyDTYtFEh33kx7E6KxVXxnHBPloeHSyRCAXAOh_Do/edit?usp=sharing)**

Explore the original analytical workflow through a view-only portfolio workbook containing data cleaning, quality checks, formulas, summary statistics, and participant-level analysis.

The workbook includes 13 worksheets documenting the preparation and analysis of Fitbit activity and sleep data.

### Live Tableau Dashboard

📊 **[Explore the Bellabeat Tableau Story](https://public.tableau.com/app/profile/grin.sky/viz/BellabeatLeafMovementSleepInsights/BellabeatLeafFromInsightstoAction)**

Interact with the original Tableau visualizations, explore activity and sleep patterns, and review the findings behind the business recommendations.


### Key Takeaway

The findings suggest opportunities for Bellabeat to promote consistent physical activity and sleep awareness through personalized wellness messaging. However, the limited sample and historical data require cautious interpretation.

