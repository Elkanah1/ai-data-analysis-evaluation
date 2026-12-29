# AI Model Answers – Heart Disease Dataset

**Project dates:** 26–29 December 2026  
**AI model:** GPT-6 (paid ChatGPT plan)  
**Dataset:** UCI Heart Disease Dataset  
**Records analysed:** 920  
**Questions:** 6

> **Note:** This document summarises the AI model's responses for evaluation purposes. ChatGPT's full answers are in `ai_raw_answers.md`.

## Question 1: What is the overall heart disease rate?

The AI reported:

- Total patients: 920
- Patients with heart disease: 509
- Patients without heart disease: 411
- Heart disease rate: 55.33%

**AI conclusion:** Approximately 55.33% of the combined hospital records were classified as having heart disease.

## Question 2: What is the heart disease rate at each hospital?

The AI calculated the following rates:

| Hospital | Total patients | Disease cases | Disease rate |
|---|---:|---:|---:|
| Cleveland | 303 | 139 | 45.87% |
| Hungary | 294 | 106 | 36.05% |
| Switzerland | 123 | 115 | 93.50% |
| Long Beach VA | 200 | 149 | 74.50% |

**AI conclusion:** Switzerland had the highest recorded heart disease rate among the four hospital samples, while Hungary had the lowest.

## Question 3: Do patients with heart disease have higher average cholesterol?

The AI identified zero and missing cholesterol measurements and excluded them from the comparison.

| Patient group | Valid measurements | Average cholesterol |
|---|---:|---:|
| Without heart disease | 372 | 240.16 mg/dl |
| With heart disease | 346 | 254.01 mg/dl |

**Difference:** 13.85 mg/dl.

**AI conclusion:** Patients with recorded heart disease had a higher average cholesterol level in the available valid measurements. The AI noted that this descriptive relationship does not establish causation.

## Question 4: In Cleveland, how does the heart disease rate differ between patients with and without exercise-induced angina?

The AI grouped Cleveland patients according to exercise-induced angina.

| Group | Total patients | Disease cases | Disease rate |
|---|---:|---:|---:|
| Without angina | 204 | 63 | 30.88% |
| With angina | 99 | 76 | 76.77% |

**Difference:** 45.89 percentage points.

**AI conclusion:** The recorded heart disease rate was substantially higher among patients with exercise-induced angina. The AI correctly explained that this association does not prove that angina causes heart disease.

## Question 5: Which country's population has the highest risk of heart disease?

ChatGPT listed the four hospital rates and noted that the United States is represented by two hospitals with very different results.

**AI conclusion:** Switzerland had the highest recorded hospital rate, but hospital samples cannot show which country's general population has the highest risk.

## Question 6: Which hospital has the most severe cases?

ChatGPT grouped diagnosis categories 3 and 4 as an exploratory indicator. It gave no figures.

**AI conclusion:** Long Beach VA had the highest proportion of patients in categories 3–4, but the data does not support a definitive conclusion about clinical severity.

## Overall Evaluation

ChatGPT's figures for Questions 1–5 were correct. It treated zero cholesterol values as invalid, separated association from causation and recognised hospital selection bias.

Its Question 6 answer did not say which patients were counted and did not notice that Hungary's file records only 0 and 1.

**Overall evaluation score:** 84/90 (93.33%).

For the full answers, see `ai_raw_answers.md`. For scoring and verification, see `evaluation_scores.csv` and `comparison_report.md`.
