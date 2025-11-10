# NHANES 2021-2023 Inferential Analytics

## Project Overview
This project analyzes **NHANES 2021–2023** data to explore relationships between demographic and health variables using Python. The analyses focus on marital status, education, age, systolic blood pressure, weight, and sedentary behavior.

## Google Colab Link:
- [https://colab.research.google.com/drive/12AP6Yg_3hWj1ibt2j1SE_riAyfpRmuuT#scrollTo=dDSYWHTF4tlJ](https://colab.research.google.com/drive/12AP6Yg_3hWj1ibt2j1SE_riAyfpRmuuT?usp=sharing)
---

## Data Preparation
- Load NHANES SAS XPORT files into **pandas** DataFrames.
- Clean invalid codes (`77, 99, 7777, 9999`) → replace with `NaN`.
- Recode key variables:
  - `DMDMARTZ` → **`is_married`** (1 = married/partner, 0 = not married)
  - `DMDEDUC2` → **`has_bachelors_plus`** (1 = bachelor's or higher, 0 = less than bachelor's)
- Standardize numeric variables: age (`RIDAGEYR`), systolic BP (`SYSBP`), weight (`WHD020`/`BMXWT`), sedentary minutes (`PAD680`).

---

## Analyses

### **Q1: Marital Status vs Education**
- **Variables:** `is_married`, `has_bachelors_plus`
- **Method:** Chi-square test of independence
- **Goal:** Examine whether marital status is associated with having a bachelor's degree or higher.

### **Q2: Sedentary Behavior by Marital Status**
- **Variables:** `is_married`, `PAD680`
- **Method:** Independent samples t-test (Welch’s)
- **Goal:** Compare average sedentary time between married and non-married participants.

### **Q3: Age & Marital Status Predicting Systolic BP**
- **Variables:** `RIDAGEYR`, `is_married`, `SYSBP`
- **Method:** Multiple linear regression
- **Goal:** Assess how age and marital status influence systolic blood pressure.

### **Q4: Weight vs Sedentary Behavior**
- **Variables:** `WHD020`/`BMXWT`, `PAD680`
- **Method:** Pearson correlation
- **Goal:** Determine if weight correlates with sedentary time.

### **Q5: Creative Analysis**
- **Variables:** `RIDAGEYR`, `SYSBP`
- **Method:** Pearson correlation
- **Goal:** Explore the relationship between age and systolic blood pressure.


