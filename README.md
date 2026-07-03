# Marketing A/B Test: Ad Exposure vs. Conversion

## Table of Contents
- [Introduction](#introduction)
- [Business Question](#business-question)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Key Findings](#key-findings)
- [Recommendation](#recommendation)
- [Caveats](#caveats)

## Introduction
This project presents an A/B test analysis conducted to evaluate the effectiveness of displaying targeted advertisements versus public service announcements (PSAs) on user conversion rates. The goal is to determine if an 'ad' exposure strategy leads to a statistically significant improvement in conversions compared to a 'psa' control group, and to provide actionable insights for marketing optimization.

## Business Question
Does showing ads (vs a public service announcement) increase conversion rate?

## Dataset
The analysis utilizes a dataset (available on Kaggle: [Marketing Ads A/B Testing](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing)) comprising approximately 588,000 users. These users were randomized into two distinct groups:

- **'ad' group (test):** Users exposed to advertisements.
- **'psa' group (control):** Users exposed to public service announcements.

The dataset includes information such as user ID, test group assignment, conversion status (binary), total ads seen, the day of the week with the most ad exposure, and the hour of the day with the most ad exposure.

## Methodology
Our approach involved several key steps:

1. **Data Validation** — Initial checks for data quality, including identifying and handling duplicate user entries and assessing the balance between the 'ad' and 'psa' groups.
2. **Two-Proportion Z-test** — A statistical test was performed to compare the conversion rates between the 'ad' and 'psa' groups to determine if any observed difference was statistically significant.
3. **Segmented Analysis** — Deeper dives into conversion rates by various dimensions:
   - Conversion rates across different days of the week
   - Conversion rates across different hours of the day
   - Conversion rates based on the frequency of ad exposure (total ads seen)

## Key Findings

| Group | Conversion Rate |
|---|---|
| ad (test) | 2.55% |
| psa (control) | 1.79% |

- The 'ad' group converted at **2.55%** versus **1.79%** for the 'psa' (control) group — a statistically significant difference (**p < 0.0001**).
- Daily conversion rates show variability, with some days (e.g., Sunday) exhibiting higher conversion rates (approx. 2.5%) compared to others (e.g., Saturday, approx. 1.8%).
- Hourly conversion rates also fluctuate, with peak conversion periods (e.g., late afternoon/early evening) reaching 2–3% and lower periods around 1–1.5%.
- The conversion rate generally increases with the number of ads seen, up to a certain threshold (e.g., around 3% for users seeing more ads).

## Recommendation

- **Roll out the 'ad' campaign strategy:** Given the statistically significant higher conversion rate of the 'ad' group, the 'ad' strategy should be implemented broadly.
- **Optimize ad delivery based on time:** Consider concentrating ad spend during hours and days of the week that show historically higher conversion rates to maximize efficiency.

## Caveats

- **Confounding effect of 'total ads':** The observed correlation between 'total ads' and conversion might be confounded. Converted users may naturally see fewer ads after converting, making it appear that more ads lead to conversion, when in fact conversion might reduce subsequent ad exposure. Further analysis is needed to disentangle this relationship.
- **Limited time-frame data:** The analysis is based on a specific period, and seasonal or long-term trends might not be captured, which could influence the generalizability of these findings.
