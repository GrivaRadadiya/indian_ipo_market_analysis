# Indian IPO Market Analysis (2017–2026)

An exploratory data analysis of the Indian IPO market, focusing on historical IPO activity, issue-price patterns, listing timelines and the differences between SME and EQ IPOs.

## Project Overview

The Indian IPO market has experienced changes in activity and participation over the years. This project explores historical IPO records from **1 January 2017 to 31 August 2026** to understand these patterns through data analysis and visualization.

The project follows a structured approach, starting with initial data observations, followed by data cleaning and exploratory data analysis (EDA). It also compares SME and EQ IPOs to identify differences in their characteristics and trends.

## Project Objectives

- Understand the structure and characteristics of historical Indian IPO data.
- Identify and handle duplicate, missing and inconsistent values.
- Analyze IPO activity across different years and months.
- Understand issue-price distribution and issue duration.
- Investigate unusual listing-date gaps.
- Compare SME and EQ IPOs through different analytical perspectives.

## Project Workflow

### 1. Initial Data Observations

**Notebook:** `01_IPO_Data_Observation.ipynb`

The raw dataset was explored to understand its structure and identify potential data-quality issues before performing any modifications.

- Dataset overview and structure.
- Column information and data types.
- Duplicate records and repeated company names.
- Unique values and security-type distribution.
- Identification of invalid entries and missing values.
- Initial observations about inconsistencies.

### 2. Data Cleaning and Preprocessing

**Notebook:** `02_IPO_Data_Cleaning.ipynb`

The dataset was cleaned and prepared for further analysis.

- Identified and removed exact duplicate records.
- Standardized column names and text values.
- Replaced invalid placeholders with missing values (`NaN`).
- Converted issue prices into numeric format.

**Data Cleaning Summary**

| Description | Records |
|---|---:|
| Original dataset | 1,476 |
| Exact duplicates removed | 120 |
| Final cleaned dataset | 1,356 |

### 3. Exploratory Data Analysis

**Notebook:** `03_IPO_EDA.ipynb`

The cleaned dataset was analyzed to identify trends, distributions and patterns in the Indian IPO market.

#### Year-wise IPO Activity

<img width="1189" height="590" alt="Year_wise_IPO_Activity" src="https://github.com/user-attachments/assets/8d343be3-8a29-4193-9ce1-74453821f962" />

#### Month-wise IPO Activity

<img width="1089" height="490" alt="Monthly_IPO_Activity" src="https://github.com/user-attachments/assets/010fa12c-3868-478e-963d-20c6ac003d1e" />

#### Distribution of IPO by Security Types

<img width="987" height="590" alt="Distribution_of_IPO_by_Security_type" src="https://github.com/user-attachments/assets/a5344802-c70c-4274-abad-f5af07fd0dbd" />

#### Issue Price Range - EQ vs SME

<img width="1089" height="590" alt="Issue_Price_Range_EQ_vs_SME" src="https://github.com/user-attachments/assets/d2b10792-1bb3-423d-8cd6-4102b7d46c44" />

#### Year wise IPO Activity - EQ vs SME

<img width="1189" height="590" alt="Year_wise_IPO_SME_vs_EQ" src="https://github.com/user-attachments/assets/aacd6e8d-7b4d-4f4e-b5e6-e82213e1870d" />

## Key Findings

- **IPO Activity:** 2024 recorded the highest IPO activity with 283 records, while 2020 recorded the lowest with 29 records.
- **Security Types:** SME represents approximately 53.83% of the dataset, followed by EQ at approximately 32.01%.
- **Monthly Activity:** September recorded the highest activity with 226 IPO records across the available years.
- **Issue Prices:** The overall median issue price is ₹120, compared with an average of ₹526.12, indicating the influence of unusually high values.
- **SME vs EQ Issue Prices:** EQ IPOs have a higher median issue price of ₹360, compared with ₹80 for SME IPOs.
- **Issue Duration:** The median issue duration is 2 days for EQ IPOs and 4 days for SME IPOs.
- **Listing-Date Gaps:** Both SME and EQ have a median recorded listing-date gap of 6 days, while unusually large gaps are more common in SME records.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Google Colab | Notebook development |
| GitHub | Project hosting and version control |

## Repository Structure

```text
Indian_IPO_Market_Analysis/
│
├── Indian_IPO_Dataset/
│   ├── IPO_Raw_Data.csv
│   └── IPO_Cleaned_Data.csv
│
├── IPO_Analysis_Notebooks/
│   ├── 01_IPO_Data_Observation.ipynb
│   ├── 02_IPO_Data_Cleaning.ipynb
│   └── 03_IPO_EDA.ipynb
│
├── IPO_Analysis_Images/
│   ├── year_wise_ipo_activity.png
│   ├── monthly_ipo_distribution.png
│   ├── security_type_distribution.png
│   ├── issue_price_distribution.png
│   ├── issue_duration_analysis.png
│   ├── listing_date_gap_analysis.png
│   └── sme_vs_eq_comparison.png
│
├── requirements.txt
└── README.md
```

## Data Limitations

- The 2026 dataset covers January to August and is incomplete.
- Some records contain missing issue prices or listing dates.
- Certain records have unusually large listing-date gaps.
- Recorded listing-date gaps should not automatically be considered original IPO listing timelines.
- The analysis is based on the available historical dataset and does not measure IPO returns or investment performance.

## Conclusion

This project provided an opportunity to explore the Indian IPO market through a complete data-analysis workflow, from understanding raw data to cleaning, analyzing and visualizing it.

The comparison between SME and EQ IPOs helped identify differences in issue-price distributions, issue durations and market activity. The analysis also highlighted the importance of data validation and investigating unusual records before drawing conclusions.

---
