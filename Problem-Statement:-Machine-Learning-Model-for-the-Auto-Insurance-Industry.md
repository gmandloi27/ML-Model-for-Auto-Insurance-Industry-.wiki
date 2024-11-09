# **Project Overview:**

## **1. Problem Statement:** 
The auto insurance industry is undergoing significant transformation. Since auto insurance products are relatively homogeneous, companies often engage in price wars. Moreover, the distribution channel has shifted from traditional brokers to online platforms, limiting human interaction in the sales process. This shift necessitates offering competitive pricing to attract customers while also optimizing profitability. Insurance premiums are typically calculated based on over 50 parameters, which makes traditional analytics less effective in distinguishing between customers. This project aims to address these challenges by implementing an ML model to improve insurance premium pricing and claim prediction.

## **2. Goal:** 
The objective of this project is to develop a Machine Learning (ML) model that can predict if an auto owner will file a claim in the following year.

## **3. Use Cases:** 
The ML model should address the following use cases:

* Conquering Market Share: Identify customers least likely to make a claim to offer lower premiums, thereby increasing market share.
* Risk Management: Accurately predict customers likely to file a claim, allowing appropriate premium pricing.
* Smooth Processing: Simplify pricing model complexity by utilizing more customer attributes available online, enabling efficient processing.
* Increased Profits: Reducing claims by 1% could increase profits by 10%. The model aims to support this by accurately identifying high-risk drivers.

## **4. Process Flow:**
**Exploratory Data Analysis (EDA):** Analyze the dataset to uncover insights, including: 
* Data Cleanup
* Missing Value Imputation
* Univariate and Bivariate Visualization
* Scaling and Normalization
* Feature Engineering and Dimensionality Reduction

# **Machine Learning Modelling:** 
Train ML models and test with ensemble methods and neural networks, optimizing the model for the best F1-score.
Start with basic model but eventually move towards ensemble 
➢ Use Deep Learning with sklearn MLPClassifier and check if neural network model is better than traditional models 
➢ Arrival at a model with best f1-score 
The training data must contain the correct answer, which is known as a target or target attribute. The learning algorithm finds patterns in the training data that maps the input data attributes to the target (the answer that you want to predict), and it outputs an ML model that captures these patterns. 
You will use the ML model to get predictions on new data for which you will not know the target.


![Process Flow](https://github.com/user-attachments/assets/84798944-6e64-40f9-b98d-18f510eb8e08)













# **5. Dataset Dimensions:** 
Dataset contains 600,000 records with 57 features.

# **6. Target Environment:**
The project will be executed on Google Colab, utilizing its cloud-based environment with pre-installed Python packages.

# **7. Deliverables:**

**Exploratory Data Analysis and Modeling Jupyter notebooks (.ipynb files) covering the following:**
**Detailed Deliverables:**
* Exploratory Data Analysis (EDA)
* Key insights derived from data analysis.
* Check if the data is balanced (proportion of targets 0 and 1).
* Identify categorical features and binary features.
* Infer data insights on interval and ordinal variables.
* Determine if target data is proportionate; handle imbalance if target binary data is below 30%.
* Balance data to achieve a 12% target proportion.
* Identify features with the most missing values and suggest handling methods.
* Analyze the correlation among interval and ordinal variables.
* Implement hot encoding for categorical variables.
* Identify features suitable for StandardScaler.
* Summarize insights and findings from EDA.

# **Machine Learning Modelling**
* Assess Simple Logistic Regression Model's accuracy and its relevance.
* Determine precision, recall, and F1-score for models.
* Identify key inferences from model results.
* Evaluate F1-score improvements with optimized Logistic Regression models.
* Experiment with LinearSVC parameters (dual, max_iter) for score improvements.
* Test SVC with imbalanced check and feature optimization on a subset (100K records) and evaluate improvement.
* Apply XGBoost; evaluate reasons for low F1-score if observed.
* Determine feature increase post-one-hot encoding and check for score improvements.
* Select the best model based on priorities: minimizing false negatives or false positives.
* Experiment with AdaBoost to check for significant improvements over XGBoost.
* Optimize MLPClassifier’s neural network layers and sizes to achieve the best F1-score.