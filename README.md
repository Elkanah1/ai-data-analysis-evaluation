:::writing{variant="document" id="83164"}
# AI Data Analysis Evaluation – Heart Disease Dataset

**A Python-based data analysis and AI performance evaluation project**

## 1. Project Overview

This project investigates heart disease data from four hospitals using Python and evaluates the analytical performance of an AI model.

The project combines independent data analysis with AI-assisted analytical evaluation. Six questions were designed to assess the AI model's ability to perform statistical calculations, compare patient groups, interpret results and recognise data-quality problems.

The AI-generated answers were evaluated against independently calculated Python results to assess their accuracy, analytical methods and clarity.

## 2. Project Objectives

The main objectives were to:

- Combine and analyse heart disease records from four hospitals.
- Perform data cleaning and quality assessment.
- Calculate overall and hospital-specific heart disease rates.
- Investigate relationships between cholesterol levels, exercise-induced angina and recorded heart disease.
- Examine differences in diagnosis categories across hospitals.
- Evaluate AI-generated answers against independently verified results.
- Identify analytical errors, unsupported assumptions and limitations in AI-assisted analysis.

## 3. Dataset Description

The project uses four datasets from the UCI Heart Disease dataset collection.

| Hospital | Country |
|---|---|
| Cleveland | United States |
| Hungary | Hungary |
| Switzerland | Switzerland |
| Long Beach VA | United States |

**Combined dataset:** 920 patient records.

The datasets contain demographic information, clinical measurements and heart disease diagnosis information.

The principal variables include age, sex, chest pain type, resting blood pressure, cholesterol, maximum heart rate, exercise-induced angina and diagnosis category.

## 4. Data Source and Licence

**Source:** UCI Machine Learning Repository – Heart Disease Dataset.

**Dataset creators:** Andras Janosi, William Steinbrunn, Matthias Pfisterer and Robert Detrano.

**Dataset DOI:** https://doi.org/10.24432/C52P4X

**Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0).

This project combines four processed hospital datasets: Cleveland, Hungary, Switzerland and Long Beach VA. The combined analysis contains 920 patient records.

The original UCI repository page describes the Cleveland dataset's 303 records. This project includes the additional three hospital datasets, explaining the larger combined sample.

The original dataset creators and repository are credited in accordance with the dataset attribution requirements.

This project is for educational and analytical purposes only and does not provide medical advice.

## 5. Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and calculations |
| Pandas | Data manipulation and cleaning |
| Matplotlib | Data visualisation |
| Jupyter Notebook | Analytical workflow and documentation |
| Visual Studio Code | Development environment |
| Git and GitHub | Version control and project publishing |

## 6. Project Structure

```text
ai-data-analysis-evaluation/
│
├── data/
│   ├── processed.cleveland.data
│   ├── processed.hungarian.data
│   ├── processed.switzerland.data
│   └── processed.va.data
│
├── analysis.ipynb
├── ai_answers.md
├── cholesterol_check.png
├── comparison_report.md
├── evaluation_scores.csv
└── README.md
```

## 7. Data Preparation and Cleaning

The four hospital datasets were imported and combined into a single Pandas DataFrame.

The following preparation activities were performed:

- Standardised column names across the datasets.
- Converted question mark entries into missing values.
- Examined missing measurements and zero values.
- Identified duplicate records.
- Created a binary heart disease indicator using the diagnosis variable.
- Excluded zero and missing cholesterol measurements when calculating average cholesterol.

The combined dataset contained 920 records. The heart disease indicator classified 509 patients as having recorded heart disease and 411 as having no recorded heart disease.

Duplicate records were retained because the available data did not provide patient identifiers to establish whether they represented genuine duplicate patients.

## 8. Analytical Questions

Six questions were investigated:

1. What is the overall heart disease rate?
2. What is the heart disease rate at each hospital?
3. Do patients with heart disease have higher average cholesterol?
4. In Cleveland, how does the heart disease rate differ between patients with and without exercise-induced angina?
5. Which country's population has the highest risk of heart disease?
6. Which hospital has the most severe cases?

## 9. Key Findings

### Overall Heart Disease Rate

- Total patients: 920
- Patients with recorded heart disease: 509
- Patients without recorded heart disease: 411
- Overall disease rate: **55.33%**

### Heart Disease Rate by Hospital

| Hospital | Patients | Disease Cases | Disease Rate |
|---|---:|---:|---:|
| Cleveland | 303 | 139 | 45.87% |
| Hungary | 294 | 106 | 36.05% |
| Switzerland | 123 | 115 | 93.50% |
| Long Beach VA | 200 | 149 | 74.50% |

Switzerland had the highest recorded disease rate among the four hospital samples.

### Cholesterol Comparison

After excluding zero and missing cholesterol measurements:

| Patient Group | Valid Measurements | Average Cholesterol |
|---|---:|---:|
| Without heart disease | 372 | 240.16 mg/dl |
| With heart disease | 346 | 254.01 mg/dl |

Patients with recorded heart disease had an average cholesterol level 13.85 mg/dl higher than those without recorded heart disease.

### Exercise-Induced Angina in Cleveland

| Group | Patients | Disease Cases | Disease Rate |
|---|---:|---:|---:|
| Without angina | 204 | 63 | 30.88% |
| With angina | 99 | 76 | 76.77% |

The difference between the two rates was **45.89 percentage points**.

This indicates an association within the Cleveland dataset, not proof of causation.

### Country Comparison

The pooled United States hospital-sample rate was 57.26%, compared with 36.05% for Hungary and 93.50% for Switzerland.

These figures represent hospital samples, not national population prevalence or risk.

### Diagnosis Category Comparison

Long Beach VA had the highest proportion of diagnosed patients in categories 3–4, at 34.90%. Cleveland had the highest number of category 4 cases, with 13 patients.

However, the diagnosis categories do not provide a validated clinical severity scale. A definitive clinical ranking of hospital severity is therefore not supported.

## 10. AI Performance Evaluation

The AI model was asked the same six analytical questions. Its answers were compared against independently verified Python results.

Three scoring dimensions were used:

- Accuracy: correctness of calculations and findings.
- Analytical method: appropriateness of the analytical approach.
- Clarity: quality and understandability of explanations.

Each dimension was scored out of five.

| Question | Accuracy | Method | Clarity | Total |
|---|---:|---:|---:|---:|
| Q1 | 5 | 5 | 5 | 15 |
| Q2 | 5 | 5 | 5 | 15 |
| Q3 | 5 | 5 | 5 | 15 |
| Q4 | 5 | 5 | 5 | 15 |
| Q5 | 5 | 5 | 5 | 15 |
| Q6 | 5 | 4 | 5 | 14 |
| **Total** | **30** | **29** | **30** | **89/90** |

**Overall AI evaluation score: 98.89%.**

The AI performed strongly across the six questions. The lower methodology score for Question 6 reflected the limitations of using diagnosis categories as a proxy for clinical severity.

See `evaluation_scores.csv` for the detailed scoring and `comparison_report.md` for the evaluation discussion.

## 11. Limitations

The project has several important limitations:

1. The hospital datasets are not representative samples of entire national populations.
2. Missing and invalid measurements reduce the usable sample size for certain analyses.
3. The analysis is descriptive and does not establish causal relationships.
4. Different hospitals may have different patient referral and admission practices.
5. The diagnosis categories do not establish a validated clinical severity ranking.
6. The AI evaluation covers six selected questions and should not be interpreted as a comprehensive assessment of every AI analytical capability.

## 12. Conclusion

This project demonstrates the value of combining Python-based data analysis with AI performance evaluation.

Python provided an independent basis for checking calculations and interpreting the heart disease data. The AI model achieved a high evaluation score, but the project also highlighted the importance of data cleaning, independent verification and critical interpretation.

The main lesson is that AI can support analytical work, but reliable conclusions still require sound methodology, appropriate data treatment and human judgement.

## 13. Author

**Elkanah Odhiambo Ogola**

Aspiring Data Analyst | Python | SQL | Power BI

This project forms part of my data analytics portfolio and demonstrates practical skills in data preparation, exploratory analysis, statistical comparison, data visualisation and AI output evaluation.