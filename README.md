# Statistical Inference: Analyzing A/B Tests

This project focuses on applying statistical inference techniques to analyze the results of A/B tests from two distinct datasets: the "Fast Food Marketing Campaign A/B Test" and the "Cookie Cats A/B Test." The primary goal is to practice conducting rigorous statistical analyses, interpreting results, and communicating data-driven recommendations.

## Project Context & Objectives

**Context:** This project serves as the final assignment for this part, building upon skills in statistical inference, hypothesis testing, and confidence interval estimation. It involves a hands-on application of these concepts to real-world experimental data.

**Objectives:**

*   **Practice Analyzing Experiments:** Gain practical experience in the end-to-end analysis of A/B tests.
*   **Conduct Statistical Tests and Calculate Confidence Intervals:** Apply various statistical tests (e.g., Student's t-test, binomial test, chi-square test) and compute confidence intervals to quantify uncertainty in estimates.
*   **Communicate A/B Test Results:** Clearly articulate the goals, methodologies, findings, and recommendations of each A/B test.
*   **Create Dashboards:** Develop a dashboard with key visualizations to summarize and present A/B test outcomes, including temporal trends.

## Analysis Workflow & Deliverables

For each dataset, a dedicated Jupyter Notebook (`.ipynb`) has been created, following a structured analysis workflow. Additionally, a dashboard has been developed to visualize key metrics.

### Jupyter Notebook Structure (for each dataset):

1.  **Goal:**
    *   Description of the A/B test's primary objective based on the dataset's Kaggle description.
    *   Any necessary contextual information for understanding the experiment.

2.  **Target Metric:**
    *   Identification of the chosen target metric for evaluation.
    *   Explanation of how this metric directly measures progress towards the stated goal of the A/B test.

3.  **Calculations:**
    *   **Data Preparation:** Aggregation and preparation of data, reporting key information such as sample size and variant proportions for both control and treatment groups.
    *   **SRM Test:** A chi-square test is conducted to check for Sample Ratio Mismatch (SRM) before proceeding with the main analysis.
    *   **Statistical Tests:**
        *   Selection and justification of the appropriate statistical test for each metric (e.g., Student's t-test, binomial test, chi-square test).
        *   Reporting of the estimated treatment effect, confidence interval, and p-value.
        *   For one of the datasets, the confidence interval is computed both analytically and using bootstrapping methods, with both results reported for comparison.

4.  **Decision:**
    *   A clear interpretation of the statistical calculations and their implications.
    *   A definitive recommendation based on the evidence (e.g., launch the feature, hold off, iterate).
    *   **Visualizations:** Effective use of plots (e.g., bar charts with error bars) to illustrate differences in the target metric between groups and visualize confidence intervals.

### Datasets Analyzed:

*   **Fast Food Marketing Campaign A/B Test:**
    *   This analysis investigates the effectiveness of different marketing strategies.
    *   The notebook provides a detailed breakdown of the test, its findings, and recommendations.
    *   **Notebook:** [`M2S2_Fast_Food_AB.ipynb`](./M2S2_Fast_Food_AB.ipynb)

*   **Cookie Cats A/B Test:**
    *   This project explores the impact of a game design change (gate placement) on player retention.
    *   The notebook delves into player behavior metrics, statistical significance, and conclusions.
    *   **Notebook:** [`M2S2_Cookie_cats_AB_test.ipynb`](./M2S2_Cookie_cats_AB_test.ipynb)

### Dashboard:

A dashboard has been created to provide a quick, visual overview of key A/B test results.

*   **Fast Food Marketing Campaign A/B Test - Temporal Trend:** One plot in the dashboard specifically illustrates how the target metric changes across weeks for the Fast Food Marketing Campaign A/B test, providing insight into the campaign's performance over time using Looker Studio.

<img width="1136" height="515" alt="image" src="https://github.com/user-attachments/assets/d4bccf6f-85ef-4cd6-8f96-fb187358b84d" />


## Tools & Technologies

*   **Python 3:** The core programming language for all analysis.
*   **Pandas:** For data manipulation, cleaning, and aggregation.
*   **NumPy:** For numerical operations.
*   **Matplotlib & Seaborn:** For creating high-quality, informative, and visually appealing data visualizations.
*   **SciPy:** For various statistical functions and tests (e.g., `scipy.stats` for t-tests, chi-square tests, binomial tests).
*   **Jupyter Notebook:** The interactive development environment used for conducting and documenting the analysis.
*   **Evan Miller A/B Test Calculator:** Used for cross-referencing and validating statistical test results.
*   **Dashboarding Tool:** created separate CSV format dataset for dashboard and used to create dashboard with Looker studio.

## How to Use This Repository / View the Analysis

### Prerequisites:

*   Ensure you have Python 3 installed.
*   Install the necessary libraries:
    ```bash
    pip install pandas numpy matplotlib seaborn scipy jupyter
    ```

### Dataset Acquisition:

*   **Fast Food Marketing Campaign A/B Test:** Link to the Kaggle dataset: [Download from Kaggle](https://www.kaggle.com/datasets/chebotinaa/fast-food-marketing-campaign-ab-test)
*   **Cookie Cats A/B Test:** Link to the Kaggle dataset: [Download from Kaggle](https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats)

### Launch Jupyter Notebooks:

1.  Open your terminal or command prompt.
2.  Navigate to the project's root directory.
3.  Run the command: `jupyter notebook`
4.  In the Jupyter interface, open the `.ipynb` analysis files.
5.  Execute the cells sequentially to reproduce the data preparation, analysis, and visualization steps.

### View Dashboard:

Open this link through your web browser: (https://lookerstudio.google.com/reporting/ea34e305-4ef6-4340-9ccd-457142668e67)

## Evaluation Criteria Highlights

This project was developed with a strong focus on:

*   **Adherence to Requirements:** Ensuring all specified objectives and structural requirements were met.
*   **Visualization Quality:** Creating clear, well-labeled, and effectively colored charts that support analytical conclusions and adhere to principles like proportional ink.
*   **Interpretation of Results:** Providing robust explanations for statistical uncertainty, measuring it with confidence intervals, and clearly interpreting p-values and treatment effects.
*   **Text Clarity:** Communicating the goals, methodologies, and results of the A/B tests in an understandable and concise manner.
*   **Code Quality:** Writing well-structured, PEP8-compliant, and efficient Python code.

---