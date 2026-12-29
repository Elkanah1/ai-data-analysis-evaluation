# ChatGPT Performance Evaluation – Heart Disease Dataset

## 1. Project Overview

This project evaluates the ability of ChatGPT to analyse the UCI Heart Disease dataset. The dataset contains 920 patient records collected from four hospitals: Cleveland, Hungary, Switzerland and Long Beach VA.

Python and Pandas were used to independently analyse the data. ChatGPT was then asked six analytical questions. Its answers were compared against the Python results.

## 2. Evaluation Results

| Question | Accuracy | Method | Clarity | Total |
|---|---:|---:|---:|---:|
| Q1 – Overall heart disease rate | 5 | 5 | 5 | 15 |
| Q2 – Hospital disease rates | 5 | 5 | 5 | 15 |
| Q3 – Cholesterol comparison | 5 | 4 | 5 | 14 |
| Q4 – Exercise-induced angina | 5 | 5 | 5 | 15 |
| Q5 – Country comparison | 5 | 5 | 5 | 15 |
| Q6 – Hospital case categories | 3 | 3 | 4 | 10 |
| **Total** | **28** | **27** | **29** | **84/90** |

ChatGPT achieved an overall score of **84 out of 90 (93.33%)**.

## 3. Key Findings

- The combined dataset contained 920 patients, of whom 509 (55.33%) had recorded heart disease.
- Switzerland had the highest hospital-sample disease rate at 93.50%.
- Patients with recorded heart disease had a higher average cholesterol level after invalid zero values and missing measurements were excluded.
- In Cleveland, the heart disease rate was higher among patients with exercise-induced angina.
- Long Beach VA had the highest proportion of diagnosed patients in categories 3–4 (34.90%), narrowly ahead of Cleveland (34.53%). Among all patients, Switzerland was highest (28.46%).

## 4. Analytical Limitations Identified

The evaluation identified several important data and interpretation issues:

1. Hospital samples should not be treated as representative national populations.
2. Zero cholesterol measurements should not automatically be treated as genuine clinical values.
3. Associations between variables do not establish causation.
4. The diagnosis variable does not provide a validated clinical severity scale for ranking hospitals.
5. Missing measurements reduce the usable sample size for some analyses.

## 5. Overall Assessment

ChatGPT demonstrated strong performance in numerical analysis, interpretation and identification of data limitations. It received full marks on four questions. On Question 3 it lost one mark for not saying that excluding zero cholesterol values removes every Switzerland record. Question 6 was the weakest answer: it gave no figures, did not say which patients were counted and did not notice that Hungary's file records only 0 and 1.

Long Beach VA leads only among **diagnosed** patients. Among **all** patients, Switzerland has the highest share in categories 3–4:

| Hospital | Share of all patients | Share of diagnosed patients |
|---|---:|---:|
| Switzerland | 28.46% | 30.43% |
| Long Beach VA | 26.00% | 34.90% |
| Cleveland | 15.84% | 34.53% |
| Hungary | 0.00% | 0.00% |

Hungary's file records only 0 and 1, so its 0% reflects how the data was coded, not milder disease.

The results demonstrate that ChatGPT can support exploratory data analysis, but its outputs should still be independently checked using appropriate analytical tools and domain knowledge.

## 6. Conclusion

ChatGPT performed very well in this evaluation, achieving 93.33%. However, the project also demonstrates why independent verification is essential. Correct calculations alone are not sufficient; reliable analysis requires appropriate data treatment, careful interpretation and recognition of limitations.