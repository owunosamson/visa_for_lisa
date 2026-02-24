# Welcome to Visa For Lisa
***

## Task
The objective of this project is to help Galaxy Bank improve its personal loan marketing strategy.
Although the bank has successfully converted some deposit customers into loan customers, a large number of customers still decline loan offers.

The challenge is to predict which deposit customers are most likely to accept a personal loan offer so that marketing efforts can be better targeted, conversion rates can be improved, and marketing costs can be reduced.


## Description
This project analyzes historical customer data from Galaxy Bank to predict personal loan acceptance.

The solution follows the complete data science workflow:
- Data cleaning and preparation
- Exploratory data analysis to identify patterns and trends
- Data visualization to understand customer behavior
- Building and comparing machine learning models

A baseline Linear Regression model was implemented first.
This was followed by classification models, including Logistic Regression and Random Forest.
The models were evaluated using accuracy, precision, recall, and F1-score.

Based on performance comparison, the Random Forest model was selected as the best-performing model for predicting loan acceptance.
Key business insights were also extracted to guide marketing decision-making.


## Installation
This project is implemented in Python and runs inside a Jupyter Notebook.

Required libraries:
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

To install the required dependencies, run:

pip install pandas, numpy, matplotlib, seaborn, scikit-learn
## Usage
The project is executed through a Jupyter Notebook.

1. Open the notebook file:
   `visa_for_lisa.ipynb`

2. Run all cells sequentially from top to bottom.

3. The notebook performs the following steps:
   - Loads and explores the customer dataset
   - Visualizes customer behavior and loan acceptance patterns
   - Prepares the data for machine learning
   - Trains multiple models (Linear Regression, Logistic Regression, Random Forest)
   - Evaluates and compares model performance
   - Outputs insights and recommendations for improving loan conversion rates

4. Review the generated plots, evaluation metrics, and conclusions within the notebook.

5. Refer to the `presentation.txt` file for a business-focused summary of findings and recommendations.

### The Core Team


<span><i>Made at <a href='https://qwasar.io'>Qwasar SV -- Software Engineering School</a></i></span>
<span><img alt='Qwasar SV -- Software Engineering School's Logo' src='https://storage.googleapis.com/qwasar-public/qwasar-logo_50x50.png' width='20px' /></span>
