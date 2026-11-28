# Portuguese Bank Marketing — Term Deposit Subscription Prediction

## Project Overview

This project uses machine learning to predict whether a customer will subscribe to a term deposit based on data from Portuguese bank marketing campaigns.

The objective is to help the bank identify potential customers, improve marketing campaign targeting, and support better decision-making.

## Problem Statement

Bank marketing campaigns involve contacting a large number of customers, but only a small percentage subscribe to term deposits. This project aims to build machine learning models that can identify customers who are more likely to subscribe.

## Dataset

- **Dataset:** Portuguese Bank Marketing Dataset
- **Source:** UCI Machine Learning Repository — Bank Marketing
- **Records:** 41,188 original records
- **Features:** 20 predictive features used in the main model
- **Target variable:** `y` (yes/no)
- **Target:** Whether the customer subscribed to a term deposit.

The dataset includes customer demographics, campaign information, previous contact details, and economic indicators.

## Project Workflow

1. Project Introduction and Setup
2. Data Loading and Understanding
3. Exploratory Data Analysis (EDA)
4. Data Preprocessing and Feature Engineering
5. Model Building, Evaluation and Optimization
6. Business Recommendations for the Bank Marketing Team
7. Challenges and Solutions
8. Final Project Conclusion

## Data Preprocessing

The following preprocessing activities were performed:

- Removed 12 duplicate records.
- Checked missing and unknown values.
- Created a `previously_contacted` feature using `pdays`.
- Separated numerical and categorical features.
- Applied median and most-frequent value imputation.
- Used StandardScaler for numerical features.
- Applied OneHotEncoder for categorical features.
- Used stratified train-test splitting.
- Excluded `duration` from the main predictive models because it is known only after the call and could cause data leakage.

## Machine Learning Models

Four classification algorithms were implemented and compared:

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Gradient Boosting

## Model Performance

The following results were obtained on the test dataset using the default classification threshold:

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.8304 | 0.3593 | 0.6455 | 0.4617 | 0.8001 |
| Decision Tree | 0.8264 | 0.3537 | 0.6541 | 0.4592 | 0.7947 |
| Random Forest | 0.8621 | 0.4247 | 0.6325 | 0.5082 | 0.8139 |
| Gradient Boosting | 0.8991 | 0.6483 | 0.2284 | 0.3378 | 0.8102 |

## Best Model and Optimization

Random Forest provided the best overall balance among the evaluated models based on F1-score and ROC-AUC.

Threshold optimization was performed using a separate validation set. A threshold of 0.55 was selected based on the highest F1-score among the tested thresholds.

Final Random Forest results at the optimized threshold:

- Accuracy: 0.8720
- Precision: 0.4508
- Recall: 0.6218
- F1-score: 0.5226
- ROC-AUC: 0.8139

A separate duration-based benchmark was also developed for comparison. It was not considered suitable for realistic pre-call prediction because call duration is only known after the call.

## Business Recommendations

- Prioritize customers with positive previous campaign outcomes.
- Use previous contact history to support customer targeting.
- Consider the differences in subscription rates across contact methods.
- Monitor economic indicators when planning marketing campaigns.
- Use model predictions to help prioritize potential customers.
- Regularly monitor model performance and update it when necessary.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## How to Run the Project

1. Download or clone this repository.
2. Install the required Python libraries using:

   `pip install -r requirements.txt`

3. Open `Portuguese_Bank_Marketing.ipynb` in Jupyter Notebook or Google Colab.
4. Obtain the dataset from the source mentioned below.
5. Upload the dataset when prompted by the notebook and run the cells in order.

## Dataset Source

UCI Machine Learning Repository — Bank Marketing Dataset:

https://archive.ics.uci.edu/dataset/222/bank+marketing

## Project Conclusion

This project demonstrates how machine learning can support bank marketing campaigns by identifying customers who may be interested in term deposits. Among the evaluated models, Random Forest provided the strongest balance of precision, recall, and F1-score. The results can help the marketing team make more informed customer-targeting decisions.

---

**Project Type:** Machine Learning — Classification

**Status:** Completed
