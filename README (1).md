# Wastewater Treatment Efficiency Analysis

A Data Science and Machine Learning project that studies wastewater treatment plant data to understand treatment efficiency, investigate low-efficiency observations, and evaluate how well plant-input measurements can predict treatment outcomes.

**Student:** Arnav Mittal  
**Course:** MCA109 – Data Science Foundation  
**Institute:** Thapar Institute of Engineering and Technology

## Project Overview

Wastewater treatment plants record measurements at different stages of the treatment process. This project analyzes those measurements to explore pollutant-removal efficiency and investigate whether input measurements can predict overall treatment performance.

The project includes:

- Exploratory Data Analysis (EDA)
- Data cleaning and statistical analysis
- Correlation and distribution analysis
- Regression models for predicting overall COD removal efficiency
- Logistic Regression for identifying low-efficiency observations
- An interactive Flask dashboard for exploring the results

## Dataset

This project uses the **Water Treatment Plant Dataset** from the UCI Machine Learning Repository.

- **Source:** [UCI Water Treatment Plant Dataset](https://archive.ics.uci.edu/dataset/106/water+treatment+plant)
- **Observations:** 527
- **Measurement attributes:** 38, in addition to the date field
- **Dataset documentation:** `water-treatment.names`

Missing predictor values are median-imputed inside scikit-learn pipelines. Rows with a missing target are excluded from model training and evaluation.

The project uses `RD-DQO-G` as the target for overall COD removal efficiency.

## Research Questions

1. How well can plant-input measurements predict overall COD removal efficiency (`RD-DQO-G`)?
2. Does a degree-2 polynomial relationship using `DQO-E` improve prediction over a straight-line reference?
3. Can input measurements distinguish low-efficiency observations (`RD-DQO-G < 70%`) from the remaining observations?

**Note:** The 70% cutoff is an exploratory threshold used for this project. It is not an official plant-failure standard or regulatory limit.

## Exploratory Data Analysis

The analysis explores the dataset's structure, missing values, distributions, summary statistics, relationships between variables, and treatment-efficiency measurements.

Some findings from the analysis:

- Low-efficiency observations were clustered around **13–16 March 1990**, **27–29 April 1990**, and **17–19 July 1991**.
- The exploratory Mann–Whitney comparisons did not show convincing differences between low-efficiency and other days across the input variables. The unadjusted p-value for `PH-E` was about 0.043, but it did not pass the Bonferroni threshold of about 0.0056 for nine tests.
- Across 456 paired dates, median DBO removal was 39.6% at the primary settler and 85.5% at the secondary settler. These are descriptive medians for different process locations, not estimates of either stage's independent causal contribution.
- There were 11 days with at least two of the four overall efficiency measures below the exploratory 70% cutoff.

The small number of low-efficiency days and their temporal clustering limit the strength of the conclusions.

## Machine Learning Models

The project implements the following models:

| Model | Purpose |
|---|---|
| Multiple Linear Regression | Predicts overall COD removal efficiency using nine input measurements |
| Simple Linear Regression | Uses input COD (`DQO-E`) as a one-variable reference model |
| Polynomial Regression | Tests a degree-2 relationship using input COD (`DQO-E`) |
| Logistic Regression | Classifies observations as low-efficiency or not-low-efficiency using the 70% exploratory threshold |

The regression notebooks use a stratified 80/20 train-test split, with 101 observations in the test set. The classification notebook evaluates the low-efficiency classification task.

### Model Comparison

Results below are from the project run on the available dataset.

| Model | Test MAE | Test RMSE | Test R² / ROC-AUC | Additional validation |
|---|---:|---:|---:|---|
| Multiple Linear Regression (9 input measurements) | 6.276 | 8.561 | R² = -0.019 | 5-fold CV R² = 0.110 ± 0.068 |
| Simple Linear Regression (`DQO-E` only) | 6.021 | 8.333 | R² = 0.034 | 5-fold CV R² = 0.102 ± 0.051 |
| Polynomial Regression (degree 2, `DQO-E` only) | 6.044 | 8.363 | R² = 0.027 | 5-fold CV R² = 0.091 ± 0.039 |
| Logistic Regression (`RD-DQO-G < 70%`) | — | — | Test ROC-AUC = 0.577 | 5-fold CV ROC-AUC = 0.658 ± 0.118 |

The mean-prediction regression baseline had test MAE = 6.759, RMSE = 8.617, and R² = -0.033.

For classification, the majority-class dummy baseline accuracy was 87.1%, while Logistic Regression accuracy was 68.3%. Low-class precision was 0.19 and recall was 0.46. Accuracy alone is misleading because only about 13% of observations are low-efficiency. The classifier identifies some low-efficiency observations but also produces many false alarms.

These results indicate limited predictive performance. The models should not be treated as reliable operational alert systems.

## Interactive Dashboard

The project includes a Flask dashboard with five sections:

1. **Overview:** Key figures, efficiency over time, low-efficiency dates, average efficiency by measure, and a primary-versus-secondary stage comparison.
2. **Analytics:** Distribution and scatter charts, summary statistics, correlation table, low-efficiency observations, and Mann–Whitney tests with Bonferroni correction.
3. **Models:** Model comparison, actual-versus-predicted chart, confusion matrix, ROC curve, and a form for trying model predictions.
4. **Data Explorer:** Filter records by date or low-efficiency status, sort columns, navigate records, and download filtered data as CSV.
5. **About:** Project summary, glossary, findings, and limitations.

The dashboard includes its own copy of the dataset and Chart.js library, so its charts do not require an internet connection.

## Technologies Used

- **Python** – project programming language
- **Pandas and NumPy** – data handling and numerical operations
- **Matplotlib** – data visualization in notebooks
- **SciPy** – statistical testing
- **Scikit-learn** – preprocessing and machine learning
- **Flask** – web application and dashboard
- **HTML, CSS, and JavaScript** – dashboard interface
- **Chart.js** – interactive charts
- **Jupyter Notebook** – exploratory analysis and model experiments

## Project Structure

```text
dsf project/
│
├── Project_Synopsis_ArnavMittal.docx
├── Wastewater Treatment Efficiency Analysis.pptx
├── Wastewater Treatment Efficiency Repor.docx
│
├── water treatment/
│   ├── README.md
│   ├── water-treatment.data
│   ├── water-treatment.names
│   ├── water_treatment_eda.ipynb
│   ├── water_treatment_logistic_regression_classification.ipynb
│   ├── water_treatment_multiple_linear_regression.ipynb
│   └── water_treatment_polynomial_regression.ipynb
│
└── water treatment dashboard/
    ├── app.py
    ├── analysis.py
    ├── requirements.txt
    ├── data/
    ├── static/
    │   ├── css/
    │   └── js/
    └── templates/
```

## How to Run

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Open the dashboard directory

```bash
cd "dsf project/water treatment dashboard"
```

Adjust the folder path if you rename the project directory or dashboard folder.

### 3. Install the dependencies

Python 3.10 or newer is recommended.

```bash
pip install -r requirements.txt
```

### 4. Start the Flask application

```bash
python app.py
```

### 5. Open the dashboard

Visit the following address in your browser:

```text
http://127.0.0.1:5000
```

Press `Ctrl + C` in the terminal to stop the application.

### Running the Notebooks

1. Open the `water treatment` folder in Jupyter Notebook or VS Code.
2. Make sure the notebooks and `water-treatment.data` are in the same folder.
3. Install the required Python packages: `pandas`, `numpy`, `matplotlib`, `scikit-learn`, `scipy`, and `IPython`.
4. Open a notebook and use **Restart Kernel and Run All** to run the analysis.

## Limitations

- The project uses historical data rather than live wastewater-plant sensor readings.
- The dataset contains 527 observations, which limits the amount of data available for modelling.
- The regression models show limited predictive power, with test R² values close to zero.
- The 70% low-efficiency cutoff is exploratory and should not be interpreted as an official regulatory threshold.
- The classification model produces false alarms and is not suitable for operational alerting based on the current results.
- The models identify predictive associations; they do not establish causal relationships.
- Because low-efficiency observations are clustered over time, random train-test splits and ordinary cross-validation may not accurately represent performance on future periods.

## Future Scope

- Evaluate models using time-based train-test splits.
- Collect more observations and additional process or contextual variables.
- Explore other machine learning algorithms and feature-engineering approaches.
- Improve low-efficiency detection while reducing false alarms.
- Integrate real-time sensor data and develop a monitoring and alert system.
- Deploy the dashboard to a cloud platform.

## Conclusion

This project demonstrates the use of Data Science and Machine Learning techniques to analyze wastewater treatment data. It combines exploratory analysis, statistical testing, regression, classification, and an interactive dashboard.

The experiments show that the current models have limited predictive performance. This is an important finding: model results must be evaluated carefully, and predictions should not be treated as operational recommendations without further validation.
