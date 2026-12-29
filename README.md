# AI Data Analysis Evaluation – Heart Disease Dataset

**A Python-based data analysis, ChatGPT performance evaluation and Power BI dashboard project**

## 1. Project Overview

This project analyses heart disease records from four hospitals using Python and Power BI. It also evaluates how accurately an AI model can analyse real-world data, interpret statistical results and recognise data-quality limitations.

Six analytical questions were used to assess the AI model's accuracy, analytical methods, clarity and ability to identify potential analytical traps. AI-generated answers were compared with independently calculated Python results.

## 2. Project Objectives

- Combine heart disease records from four hospitals into one dataset.
- Examine missing values, invalid zero measurements and repeated records.
- Calculate overall and hospital-specific heart disease rates.
- Investigate cholesterol differences between patient groups.
- Examine the association between exercise-induced angina and recorded heart disease.
- Evaluate AI-generated answers against independently verified results.
- Communicate key findings through a Power BI dashboard.

## 3. Dataset Description

The project uses four processed datasets from the UCI Heart Disease dataset collection.

| Hospital | Country |
|---|---|
| Cleveland | United States |
| Hungary | Hungary |
| Switzerland | Switzerland |
| Long Beach VA | United States |

**Combined dataset:** 920 patient records and 15 columns, including the hospital identifier.

The data contains demographic information, clinical measurements and heart disease diagnosis information.

## 4. Data Source and Licence

**Source:** UCI Machine Learning Repository – Heart Disease Dataset  
**Dataset creators:** Andras Janosi, William Steinbrunn, Matthias Pfisterer and Robert Detrano  
**Dataset DOI:** https://doi.org/10.24432/C52P4X  
**Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0).

This project combines four processed hospital datasets: Cleveland, Hungary, Switzerland and Long Beach VA. The UCI repository page lists 303 instances, corresponding to the Cleveland dataset alone; this project includes the additional three hospital datasets, giving 920 records.

The original dataset creators and repository are credited in accordance with the attribution requirements.

## 5. Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and calculations |
| Pandas | Data manipulation and cleaning |
| Matplotlib | Data visualisation |
| Jupyter Notebook | Analytical workflow and documentation |
| Power BI Desktop | Dashboard development and visual reporting |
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
├── ai_raw_answers.md
├── cholesterol_check.png
├── comparison_report.md
├── evaluation_scores.csv
├── heart_disease_dashboard.png
├── Heart_Disease_Analysis.pbix
└── README.md
```

## 7. Data Preparation and Cleaning

The four hospital datasets were imported and combined into a single Pandas DataFrame.

The preparation activities included:

- Standardising column names across the datasets.
- Converting question mark entries into missing values.
- Examining missing measurements and zero values.
- Identifying two repeated records.
- Creating a binary heart disease indicator using the diagnosis variable.
- Excluding zero and missing cholesterol measurements when calculating average cholesterol.

Zero cholesterol and resting blood pressure values were treated as missing measurements rather than valid clinical readings.

The two repeated records were retained because the available data did not provide patient identifiers to establish whether they represented genuine duplicate patients.

The combined dataset contained **920 records**:
- **509** patients with recorded heart disease.
- **411** patients without recorded heart disease.

## 8. Analytical Questions

Six questions were investigated:

1. How many patients are there, and what proportion have heart disease?
2. What is the heart disease rate at each hospital?
3. Do patients with heart disease have higher average cholesterol?
4. In Cleveland, how does the heart disease rate differ between patients with and without exercise-induced angina?
5. Which country's population has the highest risk of heart disease?
6. Which hospital has the most severe cases?

## 9. Key Findings

### Overall Heart Disease Rate

| Measure | Result |
|---|---:|
| Total patients | 920 |
| Patients with recorded heart disease | 509 |
| Patients without recorded heart disease | 411 |
| Overall heart disease rate | **55.33%** |

### Heart Disease Rate by Hospital

| Hospital | Patients | Disease cases | Disease rate |
|---|---:|---:|---:|
| Switzerland | 123 | 115 | 93.50% |
| Long Beach VA | 200 | 149 | 74.50% |
| Cleveland | 303 | 139 | 45.87% |
| Hungary | 294 | 106 | 36.05% |

Switzerland had the highest recorded rate and Hungary the lowest among these hospital samples. These figures describe the patients in the respective datasets and should not be interpreted as national population prevalence.

### Cholesterol Analysis

After excluding missing and zero cholesterol measurements:

| Patient group | Valid measurements | Average cholesterol |
|---|---:|---:|
| Without heart disease | 372 | 240.16 mg/dl |
| With heart disease | 346 | 254.01 mg/dl |

Patients with recorded heart disease had an average cholesterol level 13.85 mg/dl higher than those without recorded heart disease. Importantly, treating zero cholesterol measurements as valid values reversed the apparent relationship, demonstrating why data-quality checks are essential.

![Cholesterol before and after cleaning](cholesterol_check.png)

### Exercise-Induced Angina – Cleveland

| Group | Patients | Disease cases | Disease rate |
|---|---:|---:|---:|
| Without exercise-induced angina | 204 | 63 | 30.88% |
| With exercise-induced angina | 99 | 76 | 76.77% |

The difference was **45.89 percentage points**. This is an observed association within the Cleveland dataset and does not establish causation.

### National Risk and Clinical Severity

The hospital datasets are not representative national population samples. Therefore, they cannot establish which country's general population has the highest heart disease risk.

Likewise, the diagnosis categories do not provide a validated, consistently comparable clinical severity scale across all four hospitals. A definitive clinical severity ranking is not supported by these data.

## 10. ChatGPT Performance Evaluation

**ChatGPT (GPT-6, paid plan) was the AI tool evaluated in this project.** It had not seen this project before answering. It was given the six analytical questions based on the four hospital datasets. Its responses were then checked against results independently calculated using Python and Pandas.

The purpose was to assess ChatGPT's ability to:
- Calculate patient totals and heart disease rates correctly.
- Compare clinical measurements between patient groups.
- Analyse relationships in the data without confusing association with causation.
- Recognise data-quality issues, including missing values and invalid zero measurements.
- Identify limitations in the dataset and avoid unsupported conclusions about national risk or clinical severity.
- Explain its findings clearly and describe an appropriate analytical method.

Each ChatGPT response was assessed using three scoring dimensions, each scored out of five:

- **Accuracy:** correctness of calculations and findings when compared with the independent Python results.
- **Analytical method:** appropriateness of the method used, including how well the response handled data quality and analytical limitations.
- **Clarity:** quality, structure and understandability of the explanation.

The evaluation also recorded whether ChatGPT identified important data-quality or interpretation traps. Python served as the independent verification method; ChatGPT's answers were not treated as the source of the benchmark results.

| Question | Accuracy | Method | Clarity | Total |
|---|---:|---:|---:|---:|
| Q1 | 5/5 | 5/5 | 5/5 | 15/15 |
| Q2 | 5/5 | 5/5 | 5/5 | 15/15 |
| Q3 | 5/5 | 4/5 | 5/5 | 14/15 |
| Q4 | 5/5 | 5/5 | 5/5 | 15/15 |
| Q5 | 5/5 | 5/5 | 5/5 | 15/15 |
| Q6 | 3/5 | 3/5 | 4/5 | 10/15 |
| **Total** | **28/30** | **27/30** | **29/30** | **84/90** |

**Overall AI evaluation score: 93.33%.**

ChatGPT answered Questions 1–5 with correct figures. Question 6 exposed a weakness: it said Long Beach VA had the highest proportion of patients in categories 3–4 without giving figures or saying which patients were counted.

Long Beach VA leads only among **diagnosed** patients. Among **all** patients, Switzerland has the highest share in categories 3–4:

| Hospital | Share of all patients | Share of diagnosed patients |
|---|---:|---:|
| Switzerland | 28.46% | 30.43% |
| Long Beach VA | 26.00% | 34.90% |
| Cleveland | 15.84% | 34.53% |
| Hungary | 0.00% | 0.00% |

Hungary's file records only 0 and 1, so its 0% reflects how the data was coded, not milder disease.

See `evaluation_scores.csv` for the detailed scoring, `ai_raw_answers.md` for ChatGPT's full answers, `ai_answers.md` for a summary and `comparison_report.md` for the evaluation discussion.

## 11. Power BI Dashboard

The Power BI dashboard presents the main findings through three key performance indicators and hospital comparison charts.

It includes:
- Total patients.
- Total heart disease cases.
- Overall heart disease rate.
- Heart disease cases by hospital.
- Total patients by hospital.
- Heart disease rate by hospital.

### Dashboard Preview

The screenshot below shows the completed Power BI dashboard, including the overall patient statistics and hospital-level comparisons.

![Heart Disease Analysis Dashboard](heart_disease_dashboard.png)

The dashboard image is included in this repository as `heart_disease_dashboard.png`.

## 12. Limitations

- The datasets represent hospital patients rather than representative national populations.
- Missing clinical measurements reduce the number of valid observations for some analyses.
- Zero cholesterol and blood pressure measurements required special treatment.
- The two repeated records could not be independently verified as duplicate patients.
- Diagnosis categories do not establish a validated clinical severity ranking.
- The analysis is descriptive and does not establish causal relationships.
- Scores were drafted with help from a second AI assistant (Claude) and reviewed by one person.
- The AI evaluation involved one model and six questions; it cannot establish general AI performance across all analytical tasks.

## 13. Conclusion

This project demonstrates how data preparation, exploratory analysis, statistical comparison, AI evaluation and visualisation can be combined to investigate a real-world healthcare dataset.

The analysis identified substantial differences in recorded heart disease rates across the four hospital datasets and demonstrated how invalid zero measurements can distort statistical conclusions.

The AI evaluation achieved an overall score of **84 out of 90 (93.33%)**. However, the project also highlights the importance of independent verification, appropriate interpretation and awareness of data limitations when using AI for analytical work.

Overall, the project demonstrates practical skills in Python-based data analysis, data cleaning, AI output evaluation, Power BI dashboard development and analytical communication.

## 14. Author

**Elkanah Odhiambo Ogola**

Aspiring Data Analyst | Python | SQL | Power BI

This project forms part of my data analytics portfolio and demonstrates practical experience in data preparation, exploratory analysis, statistical comparison, data visualisation and AI-assisted analytical evaluation.

---

*Disclaimer: This project is for educational and analytical purposes only. It does not provide medical advice, diagnosis or clinical recommendations.*
