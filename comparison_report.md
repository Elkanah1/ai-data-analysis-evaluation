# AI Data Analysis Evaluation – Heart Disease Dataset

## 1. Project Overview

This project evaluates the ability of an AI model to analyse the UCI Heart Disease dataset. The dataset contains 920 patient records collected from four hospitals: Cleveland, Hungary, Switzerland and Long Beach VA.

Python and Pandas were used to independently analyse the data. The AI model was then asked six analytical questions. Its answers were compared against the Python results.

## 2. Evaluation Results

| Question | Accuracy | Method | Clarity | Total |
|---|---:|---:|---:|---:|
| Q1 – Overall heart disease rate | 5 | 5 | 5 | 15 |
| Q2 – Hospital disease rates | 5 | 5 | 5 | 15 |
| Q3 – Cholesterol comparison | 5 | 5 | 5 | 15 |
| Q4 – Exercise-induced angina | 5 | 5 | 5 | 15 |
| Q5 – Country comparison | 5 | 5 | 5 | 15 |
| Q6 – Hospital case categories | 5 | 4 | 5 | 14 |
| **Total** | **30** | **29** | **30** | **89/90** |

The AI achieved an overall score of **89 out of 90 (98.89%)**.

## 3. Key Findings

- The combined dataset contained 920 patients, of whom 509 (55.33%) had recorded heart disease.
- Switzerland had the highest hospital-sample disease rate at 93.50%.
- Patients with recorded heart disease had a higher average cholesterol level after invalid zero values and missing measurements were excluded.
- In Cleveland, the heart disease rate was higher among patients with exercise-induced angina.
- Long Beach VA had the highest proportion of patients in diagnosis categories 3–4.

## 4. Analytical Limitations Identified

The evaluation identified several important data and interpretation issues:

1. Hospital samples should not be treated as representative national populations.
2. Zero cholesterol measurements should not automatically be treated as genuine clinical values.
3. Associations between variables do not establish causation.
4. The diagnosis variable does not provide a validated clinical severity scale for ranking hospitals.
5. Missing measurements reduce the usable sample size for some analyses.

## 5. Overall Assessment

The AI model demonstrated strong performance in numerical analysis, interpretation and identification of data limitations. It correctly answered five questions with full marks and received a slightly lower methodology score on Question 6 because the use of higher diagnosis categories as a proxy for severity is not clinically validated.

The results demonstrate that AI can support exploratory data analysis, but its outputs should still be independently checked using appropriate analytical tools and domain knowledge.

## 6. Conclusion

The AI model performed very well in this evaluation, achieving 98.89%. However, the project also demonstrates why independent verification is essential. Correct calculations alone are not sufficient; reliable analysis requires appropriate data treatment, careful interpretation and recognition of limitations.