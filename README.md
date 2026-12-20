# One Pandemic, Different Mobility Responses

| Name | Student ID |
| :--- | :--- |
| 김세림 | 20251464 |
| 이가희 | 20251483 |

### 코로나19 팬데믹에 따른 5개국의 대중교통 이동 민감도 구조 변화 분석

> 2020년과 2022년, 코로나19 확진자 증가에 대한 우리의 이동 행동은 여전히 같았을까요?

## 1. Project Overview

본 프로젝트는 코로나19 팬데믹 기간 동안 한국, 일본, 미국, 영국, 독일의 데이터를 활용하여 확진자 수와 대중교통 이동량 사이의 관계가 시기와 국가에 따라 어떻게 변화하였는지 분석하는 데이터 과학 튜토리얼입니다.

데이터 수집 및 전처리부터 탐색적 데이터 분석, 회귀분석, 변화점 탐지, 가설검정, 머신러닝까지 데이터 과학의 전체 분석 과정을 다룹니다.

**[View Full Tutorial](https://erun1012.github.io/)**

## 2. Research Questions

- **RQ1. Mobility Response and Time Lag**  
  코로나19 확산과 대중교통 이동량의 관계는 정부 규제 강도의 통제 여부와 시차에 따라 어떻게 달라지는가?

- **RQ2. Temporal and Cross-Country Variation**  
  이동 민감도는 시기와 국가에 따라 어떻게 변화하며, 주요 구조 변화 후보를 발견할 수 있는가?

- **RQ3. Model Generalization**  
  특정 시기와 국가에서 학습한 머신러닝 모델은 다른 시기와 국가에서도 유효한 예측 성능을 보이는가?

## 3. Dataset

| Category | Description |
| :--- | :--- |
| Countries | South Korea, Japan, United States, United Kingdom, Germany |
| Period | 2020.03.01 – 2022.06.30 |
| Observations | 4,260 |
| Unit of Observation | Country-Day |

### Data Sources

- [Google Community Mobility Reports](https://www.google.com/covid19/mobility/)
- [Our World in Data – COVID-19 Dataset](https://github.com/owid/covid-19-data)
- [Oxford COVID-19 Government Response Tracker](https://github.com/OxCGRT/covid-policy-dataset)

## 4. Analytical Pipeline

1. Data Collection and Preprocessing
2. Exploratory Data Analysis
3. Regression and Lag Analysis
4. Rolling Regression
5. Change Point Detection
6. Hypothesis Testing
7. Machine Learning and Generalization
8. Conclusion and Limitations

## 5. Key Findings

- 정부 규제 강도의 통제 여부에 따라 이동 민감도의 부호와 크기가 달라짐.
- 이동 민감도는 국가별·시기별로 서로 다른 변화 양상을 보임.
- 한국의 공통 기간 비교에서 이동 민감도의 절댓값이 약 63% 감소함.
- 국가별 이동 특성을 반영한 Random Forest 모델은 시기 분할 검증에서 기준선 대비 RMSE를 약 19.4% 감소시킴.
- 특정 시기와 국가에서 학습한 모델의 일반화 성능에는 한계가 존재함.

## 6. Tools & Libraries

- Python / Google Colab
- NumPy / Pandas
- Matplotlib / Seaborn
- Statsmodels
- Ruptures
- Scikit-learn

AI and Data Analysis Practice — Final Tutorial Project, 2026
