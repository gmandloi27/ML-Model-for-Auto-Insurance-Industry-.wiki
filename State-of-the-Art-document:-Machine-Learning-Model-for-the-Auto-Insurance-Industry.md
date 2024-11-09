# **Project Overview**

## **1. Problem Statement**

The auto insurance industry faces unique challenges, particularly as the shift to digital platforms limits traditional broker interactions. With homogenous insurance products, companies are often engaged in price competition to attract customers. To ensure profitability, insurers need a model that can predict customer claim behavior, optimize premium pricing, and manage risk effectively. This project focuses on developing a machine learning (ML) model that can accurately predict if a customer will file an auto insurance claim within the next year, enabling insurers to set competitive prices while reducing risk.

## **2. Goal**

Develop a machine learning model capable of predicting whether a customer will make an auto insurance claim in the following year. This model should support decision-making for competitive pricing, risk management, profit maximization, and smooth online processing.

## **3. Use Cases**

**The ML model will address key use cases for the auto insurance industry:**

Conquering Market Share: Provide a competitive advantage by lowering premiums for customers with a low claim probability.
Risk Management: Adjust premiums appropriately based on customers’ likelihood of making a claim.
Smooth Processing: Simplify pricing models to manage transactions efficiently, especially with more online customer interactions.
Increased Profits: Help reduce claims by identifying high-risk drivers, which can significantly boost profits.

## **4. Process Flow**

# The ML model development process will consist of two primary phases:

## **Phase 1: Exploratory Data Analysis (EDA)**
**EDA will involve analyzing and preparing the data through various steps:**

**Data Cleanup:** Remove outliers and ensure data consistency.

**Imputation:** Handle missing values to ensure data completeness.

**Visualization:** Use univariate and bivariate analyses to understand data distribution and relationships.

**Feature Engineering and Dimensionality Reduction:** Select relevant features and reduce dimensionality where necessary.

## **Phase 2: Machine Learning Modelling**
Train and evaluate ML models, initially with simpler models and eventually exploring more complex and ensemble models. The process includes:

**Model Training:** Start with basic models and progress to advanced models like ensemble methods and neural networks.
Evaluation: Assess models based on accuracy, precision, recall, and F1-score, selecting the best-performing model for production.
Project Specifications

## **5. Dataset Dimensions**

The dataset comprises 600,000 records and 57 features, including various types of data attributes that will influence the predictive model.

## **6. Target Environment**

The project will be developed and executed on Google Colab, which provides a cloud-based, Python-enabled Jupyter Notebook environment, allowing for efficient data processing and model training.

# **Deliverables**
**The project deliverables will include a series of Jupyter notebooks (.ipynb files) detailing both EDA and modeling stages. Key tasks and insights are as follows:**

**Exploratory Data Analysis (EDA) Deliverables**

**Key Insights:** 
* Identify critical insights from initial data analysis.
* Data Balance Check: Confirm if target classes (0 and 1) are balanced.
* Feature Analysis:
* Count categorical and binary features.
* Assess interval and ordinal variables for useful patterns.
* Target Data Proportion: Check if target class is proportionate; if below 30%, propose handling techniques to balance data.
* Data Imbalance Handling: Balance training records to achieve a target proportion of 12%.

**Missing Data:**
* Identify features with missing values and determine the top two.
* Recommend imputation methods.
* Feature Engineering:
* Implement hot encoding for categorical variables.
* Apply StandardScaler to suitable nominal and interval features.
* Correlation Analysis:
* Identify correlated interval variables.
* Analyze correlation strength among ordinal features.

**Summary of Findings:** 
* Document insights and actions taken from EDA.
* Machine Learning Modelling Deliverables

**Model Evaluation:**
* Assess Simple Logistic Regression Model; discuss high accuracy issues.
* Report precision, recall, and F1-score.
* Document significant inferences.

**Improvement Analysis:**
**Report accuracy and F1-score of optimized Logistic Regression.**
**Explain improvements and factors affecting F1-score.**

**Hyperparameter Tuning:**
Test LinearSVC with parameters dual and max_iter to improve performance.

**Performance on Subsets:**
Train and test on a 100K record subset with SVC to evaluate score improvement.

**Model Comparison:**
* Implement XGBoost and analyze F1-score issues.
* Experiment with AdaBoost to determine improvement potential.

**Encoding Impact:**
Report feature increase after one-hot encoding and score impact.

**Model Selection by Priority:**
**Choose models based on specific needs:**
**Highest sensitivity:** Avoid missing a positive sample.
**Highest specificity:** Minimize false positives.
**Neural Network Optimization:**
Test MLPClassifier layer configurations to identify the best F1-score.
Document the optimal layer size.

# **Conclusion:**
This project provides a comprehensive solution for the auto insurance industry’s evolving needs, focusing on pricing and claim prediction through ML. The deliverables and methodology ensure that the final model is both robust and practical, capable of supporting informed decision-making, competitive pricing, and effective risk management in an increasingly digital landscape. The structured approach guarantees that the model will be efficient and tailored to the industry’s specific requirements, providing valuable insights and significant performance improvements over traditional methods.