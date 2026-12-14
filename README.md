# Agriculture & Crop Yield Analysis | Power BI

How do rainfall, temperature and humidity vary across crops and seasons, and what patterns appear in crop yield?

[Open the Power BI report](https://app.powerbi.com/groups/me/reports/7a0adb39-c058-48b8-b54a-99ff9c7abc5d/c49c816013112c9abec0?redirectedFromSignup=1&experience=power-bi) · [Dashboard previews](#previews) · [Download the Power BI file](./Project%20using%20aws%2Bsnowflake%2Bpowerbi%20%28Agriculture%29.pbix)

## 📊 Project Overview

Four dashboard pages let readers compare weather conditions and yield by year, crop, season and location. The data flows from **Amazon S3 → Snowflake → Power BI**.

## 🛠️ Tools & Skills

`Amazon S3` · `Snowflake` · `SQL` · `DAX` · `Power Query` · `Power BI`

## 🔧 Key Work Performed

- **Cloud ingestion** — Uploaded the source file to S3 and configured a Snowflake storage integration to access it.
- **SQL transformations** — Profiled the data, copied the source table and added year groups. In the working copy, rainfall was increased by 10% and cultivated area reduced by 10%.
- **Dashboard design** — Built separate views for rainfall, temperature, humidity and yield so readers can compare the same crop across different conditions.

## 💡 Key Findings

Annual rainfall varied relatively little, while temperature showed clearer differences across years and crops. The adjusted rainfall and area values make this a scenario analysis. The charts alone cannot establish that weather caused a change in yield.

<a id="previews"></a>

## 📌 Dashboard Pages

### 1. Rainfall analysis

![Agriculture & Crop Yield Analysis dashboard — Rainfall analysis](https://github.com/Abhisingh-code/Uploadingimages/raw/dfb957dbc9a4670a8f81c1848964fa1555524988/RA-PJ3.jpg)

### 2. Temperature analysis

![Agriculture & Crop Yield Analysis dashboard — Temperature analysis](https://github.com/Abhisingh-code/Uploadingimages/raw/dfb957dbc9a4670a8f81c1848964fa1555524988/TA-PJ3.jpg)

### 3. Humidity analysis

![Agriculture & Crop Yield Analysis dashboard — Humidity analysis](https://github.com/Abhisingh-code/Uploadingimages/raw/dfb957dbc9a4670a8f81c1848964fa1555524988/HA-PJ3.jpg)

### 4. Yield analysis

![Agriculture & Crop Yield Analysis dashboard — Yield analysis](https://github.com/Abhisingh-code/Uploadingimages/raw/dfb957dbc9a4670a8f81c1848964fa1555524988/YA-PJ3.jpg)

## 📂 Project Files

- [Power BI workbook](./Project%20using%20aws%2Bsnowflake%2Bpowerbi%20%28Agriculture%29.pbix) — Open in Power BI Desktop to explore the visuals and model.
- [Dashboard images](https://github.com/Abhisingh-code/Uploadingimages) — Screenshots are hosted separately and displayed above.

The online report may require Power BI access. The screenshots are available without signing in to Power BI.

## 👤 Author

[Abhishek Singh Janawa](https://github.com/Abhisingh-code) · [LinkedIn](https://www.linkedin.com/in/abhishek-singh-janawa-6b717415a/) · [Project repository](https://github.com/Abhisingh-code/Project-3-Agriculture-Analysis-AWS-Snowflake-PowerBI)
