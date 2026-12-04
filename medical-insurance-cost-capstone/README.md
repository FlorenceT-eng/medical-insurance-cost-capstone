# Data Science Group 2 Capstone Project: Medical Insurance Cost

**Why do some people pay four times more for health insurance?**

Techcrush Data Science Bootcamp, Cohort 9 | Case 1: Medical Insurance Cost

We analysed data on 1,337 insurance customers to find which personal details drive insurance charges, and built models that predict a person's charges. The biggest factor is smoking.

**Read the full report on Medium:** [Why Do Some People Pay Four Times More for Health Insurance?](https://medium.com/@mayokunsamuel_20089/why-do-some-people-pay-four-times-more-for-health-insurance-fd6e5f655493?sharedUserId=mayokunsamuel_20089)

---

## The question

Which personal details best explain a person's insurance charges, and can we predict those charges?

## The data

The [Medical Cost Personal Datasets](https://www.kaggle.com/datasets/mirichoi0218/insurance/data) on Kaggle (`insurance.csv`). After cleaning, it has **1,337 people** and **7 columns**.

| Column | Meaning | Values |
| --- | --- | --- |
| age | Age of the insured person in years | 18 to 64 |
| sex | Gender of the insured person | female, male |
| bmi | Body mass index (weight relative to height) | 15.96 to 53.13 |
| children | Number of children covered by the insurance | 0 to 5 |
| smoker | Whether the person smokes | yes, no |
| region | Area of residence | northeast, northwest, southeast, southwest |
| charges | Medical costs billed by the insurance, in dollars (what we predict) | 1,121.87 to 63,770.43 |

**Cleaning:** no missing values. One exact duplicate row was removed (1,338 to 1,337 rows). Category labels were consistent. Extreme BMI and charges values were kept because they are real cases. The cleaned file is `data/insurance_clean.csv`.

## Key findings

- **Smokers pay about four times more:** about $32,050 on average, against about $8,441 for non-smokers. Smokers are about 1 in 5 people (274 of 1,337).
- **Smoking and a high BMI cost the most:** smokers with a BMI of 30 or more average about $41,558, against about $21,363 for smokers below 30. For non-smokers, BMI barely matters.
- **Charges rise with age:** from about $9,415 (ages 18 to 30) to about $18,085 (ages 51 to 64).
- **Number of children and region have only a small effect.**

## Models

We split the data 80/20 (1,069 people to learn, 268 to test, `random_state=42`). **MAE** is the average size of the model's mistakes in dollars (lower is better). **R2** is the share of the differences in charges the model explains (closer to 1 is better).

| Model | Test MAE | Test R2 | 5-fold MAE | 5-fold R2 |
| --- | --- | --- | --- | --- |
| Baseline (average) | $9,862 | -0.01 | n/a | n/a |
| Linear regression | $4,177 | 0.81 | $4,200 | 0.75 |
| **Random forest** | **$2,632** | **0.88** | **$2,712** | **0.84** |

The random forest is the best model. It was also better in every round of the 5-fold check.

## Most important factors (random forest)

| Factor | Importance |
| --- | --- |
| Smoking | about 60% |
| BMI | about 22% |
| Age | about 14% |
| Children, sex and region | about 2% or less each |

## Recommendations

1. Make smoking status central to pricing.
2. Offer stop-smoking programmes.
3. Focus wellness support on smokers with a high BMI.
4. Raise premiums gradually with age.
5. Give region and number of children little weight.

**Limit:** this is one dataset of 1,337 people. It shows patterns, not proof of cause, and the model should be tested on new data before real use.

## Sources

- Dataset: [Medical Cost Personal Datasets, Kaggle](https://www.kaggle.com/datasets/mirichoi0218/insurance/data)
- Python libraries: pandas, NumPy, matplotlib, seaborn, scikit-learn and Jupyter (see `requirements.txt`)

---

## Repository structure

All project files are inside the `medical-insurance-cost-capstone` folder.

```
medical-insurance-cost-capstone/
  data/
    insurance.csv            original dataset
    insurance_clean.csv      cleaned dataset used by every notebook
  notebooks/
    01_cleaning_M1_M2.ipynb      data cleaning and review
    01b_data_dictionary_M2.ipynb data dictionary
    02_eda_M3.ipynb              EDA: charges, smoking, correlation
    02_eda_M4.ipynb              EDA: age and children
    02_eda_M5.ipynb              EDA: BMI and region
    03_modelling_M6.ipynb        data preparation, baseline, comparison
    03_modelling_M7.ipynb        linear regression
    03_modelling_M8.ipynb        random forest
    05_final_notebook.ipynb      all sections merged, including important factors and recommendations
    06_cross_validation_M2.ipynb 5-fold cross-validation
  report and slides/             report drafts and final report, slide deck
  images/
    task_summary.png             team task summary
  README.md
  requirements.txt
```

## How to run the notebooks

1. Click **Code**, then **Download ZIP**, and extract it. Do not work from inside the ZIP.
2. Install the packages: `pip install -r requirements.txt`
3. Open Jupyter Notebook, go into the `notebooks` folder and open a notebook.
4. Run the cells in order. Every notebook loads `../data/insurance_clean.csv`, so keep the `data` and `notebooks` folders side by side.

---

## Team and task guide

![Team task summary](images/task_summary.png)

| Member | Name | Main task | Files |
| --- | --- | --- | --- |
| M1 | Florence Afua Takramah | Team leader, data cleaning. Also completed the important factors and recommendations, the final notebook, `requirements.txt`, the README and the final slides | `01_cleaning_M1_M2.ipynb`, `data/`, `05_final_notebook.ipynb`, `README.md`, `requirements.txt`, `slides_FINAL.pptx` |
| M2 | Faleyimu Olaoluwa Halleluyah | Cleaning review, data dictionary, cross-validation, deputy leader | `01b_data_dictionary_M2.ipynb`, `06_cross_validation_M2.ipynb` |
| M3 | Ogunsanya Mary | EDA: charges, smokers vs non-smokers, correlation | `02_eda_M3.ipynb` |
| M4 | Ngwu Ruth Voida | EDA: age and children | `02_eda_M4.ipynb` |
| M5 | Oliver Blessing Abisola | EDA: BMI and region | `02_eda_M5.ipynb` |
| M6 | Mgbenwa Favour Sunday | Data preparation, baseline model, comparison table | `03_modelling_M6.ipynb` |
| M7 | Juliet Anyanwu | Linear regression | `03_modelling_M7.ipynb` |
| M8 | Akinlamilo Blessing | Random forest | `03_modelling_M8.ipynb` |
| M10 | Chioma Nwawuba | Medium report, part 1 | `report_part1_M10.docx` |
| M11 | Mayokun Olufadewa | Medium report, part 2, joined report and publishing | `report_part2_M11.docx`, `report_FINAL.docx` |

The team has 10 contributing members. Each member's commits on GitHub show their contribution.
