# Agriculture & Crop Yield Analysis

### Dashboard Link

[Open in Power BI](https://app.powerbi.com/groups/me/reports/7a0adb39-c058-48b8-b54a-99ff9c7abc5d/c49c816013112c9abec0?redirectedFromSignup=1&experience=power-bi) · Power BI may require sign-in. [View screenshots below](#report-snapshot).

## Problem Statement

How do weather conditions vary across crops and years, and how should a reader interpret the adjusted rainfall and land figures?

I used **Snowflake and Power BI** to explore how **rainfall, temperature and humidity** vary alongside crop yields.

**Power BI | Amazon S3 | Snowflake | SQL | DAX | Power Query**

### Steps followed

- **Step 1.** Uploaded the source file to S3 and configured a Snowflake storage integration to access it.

- **Step 2.** Profiled the data, copied the source table and added year groups. In the working copy, rainfall was increased by 10% and cultivated area reduced by 10%.

- **Step 3.** Built separate views for rainfall, temperature, humidity and yield so readers can compare the same crop across different conditions.

**How to check the result**

Compare the same crop and year group on all four pages. Keep the original observations separate from the adjusted values.

**Calculation**

```text
Scenario rainfall = Observed rainfall × 1.10
Scenario cultivated area = Observed area × 0.90
```

## Report Snapshot

### 1. Rainfall Analysis

![Average rainfall by year, season, crop and location](Dashboard-Screenshots/01-rainfall-analysis.webp)

### 2. Temperature Analysis

![Average temperature by year, season, crop and location](Dashboard-Screenshots/02-temperature-analysis.webp)

### 3. Humidity Analysis

![Average humidity by year, season, crop and location](Dashboard-Screenshots/03-humidity-analysis.webp)

### 4. Crop Yield Analysis

![Average crop yield by year, season, crop and location](Dashboard-Screenshots/04-crop-yield-analysis.webp)

## Insights

### [1] Weather patterns

Annual rainfall varied relatively little in the report. Temperature showed clearer differences across years and crops.

### [2] Scenario limits

The **10% rainfall increase** and **10% reduction in cultivated area** are assumptions. They do not establish how much crop yield would change under those conditions.

## Project Files

- [`Power BI report (.pbix)`](./Project%20using%20aws%2Bsnowflake%2Bpowerbi%20%28Agriculture%29.pbix) — Open the model and visuals in Power BI Desktop.
- [`Dashboard-Screenshots/`](Dashboard-Screenshots/) — 4 report pages available without signing in.

### Author

**Abhishek Singh Janawa**

🔗 [**GitHub Repository**](https://github.com/Abhisingh-code/Project-3-Agriculture-Analysis-AWS-Snowflake-PowerBI) · [LinkedIn](https://www.linkedin.com/in/abhishek-singh-janawa-6b717415a/)
