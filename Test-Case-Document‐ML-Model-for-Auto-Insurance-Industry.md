<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Dell/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Dell/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{mso-footer-data:"&C&\0022Helvetica Neue\,Regular\0022&12&K000000&P";
	margin:.75in .5in .75in .5in;
	mso-header-margin:.28in;
	mso-footer-margin:.28in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Helvetica Neue";
	mso-generic-font-family:auto;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:top;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:normal;
	mso-rotate:0;}
.xl65
	{font-weight:700;
	mso-number-format:"\@";
	border-top:.5pt solid #A5A5A5;
	border-right:.5pt solid #A5A5A5;
	border-bottom:none;
	border-left:.5pt solid #A5A5A5;
	background:#BDC0BF;
	mso-pattern:black none;}
.xl66
	{vertical-align:middle;
	border:.5pt solid windowtext;}
.xl67
	{text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;}
.xl68
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;}
-->
</style>
</head>

<body link=blue vlink=fuchsia>


Sl. No. | Test case ID | Test scenario | Test Steps | Prerequisites if   any | Test data | Expected/Intended   Results | Actual Results | Test Status –   Pass/Fail
-- | -- | -- | -- | -- | -- | -- | -- | --
1 | TC-Data-01 | Data Loading and   Inspection | 1. Load the   dataset.2. Verify data columns and types. | Dataset availability | Insurance claims   dataset | Dataset should load   successfully with correct column names and types. | Dataset successfully   Loaded | Pass
|||||||| 
2 | TC-Data-02 | Data   Cleaning | 1.   Check for missing values.2. Handle missing values (e.g., impute, drop). | Dataset   availability | Insurance   claims dataset | Missing   values handled as per strategy (imputed or dropped). | Missing   Values Handled | Pass
||||||||
3 | TC-Data-03 | Data   Transformation | 1.   Perform encoding for categorical features.2. Apply scaling for numerical features. | Dataset   with missing values handled | Insurance   claims dataset | All   categorical features encoded; numerical features scaled correctly. | Features   Scalled Correctly | Pass
||||||||
4 | TC-EDA-01 | Exploratory   Data Analysis | 1.   Analyze feature distributions.2. Plot correlations. | Dataset   transformed | Insurance   claims dataset | Key   distributions and feature correlations identified, insights gathered. | All   insights gathered | Pass
||||||||
5 | TC-Balancing-01 | Data   Balancing | 1.   Check target class distribution.2. Apply SMOTE or similar if imbalance exists. | Transformed   and cleaned dataset | Insurance   claims dataset | Dataset   balanced with an even distribution between claim and non-claim classes. | Both   the classes are saperatly classified | Pass
||||||||
6 | TC-FeatureEng-01 | Feature   Selection | 1.   Identify important features.2. Remove irrelevant features. | Balanced   dataset | Insurance   claims dataset | Important   features selected for model training; irrelevant features removed. | Model   trained successfully | Pass
||||||||
7 | TC-ModelTrain-01 | Model   Training – Logistic Regression | 1.   Train Logistic Regression model.2. Record metrics (accuracy, precision,   recall). | Balanced   dataset | Training   and test sets from dataset | Model   trained with results showing baseline accuracy, precision, and recall scores. | Model   trained successfully | Pass
||||||||
8 | TC-ModelTrain-02 | Model   Training – XGBoost | 1.   Train XGBoost model.2. Evaluate performance metrics. | Balanced   dataset | Training   and test sets from dataset | XGBoost   model trained with high performance metrics (e.g., improved F1-score). | Model   trained successfully | Pass
||||||||
9 | TC-ModelEval-01 | Model   Evaluation – Overfitting Check | 1.   Evaluate model on test data.2. Check for overfitting (train vs test   accuracy). | Trained   model | Test   dataset | Model   performance should be consistent between train and test sets (low   overfitting). | Model   tested successfully | Pass
||||||||
10 | TC-ModelEval-02 | Model   Evaluation – Precision and Recall | 1.   Calculate precision and recall for positive class (claim predictions). | Trained   model | Test   dataset | Precision   and recall scores meet project objectives for correct claim prediction. | Model   tested successfully | Pass
||||||||
11 | TC-ModelEval-03 | Model   Evaluation – F1 Score Analysis | 1.   Calculate F1 score.2. Check if score meets target threshold. | Trained   model | Test   dataset | F1   score should reach acceptable threshold (e.g., > 0.75). | F1   scored accurate | Pass
||||||||
12 | TC-ModelTune-01 | Model   Tuning – Hyperparameter Optimization | 1.   Tune model parameters (e.g., learning rate, depth for XGBoost). | Initial   model performance available | Training   and test sets from dataset | Model   shows improved performance after parameter tuning. | Hyperparameter   Tuned | Pass
||||||||
13 | TC-Deploy-01 | Model   Deployment on Nimbus | 1.   Deploy model on Nimbus.2. Check accessibility and response time for   predictions. | Final   model version | Test   data for prediction | Model   deployed successfully, predictions accessible with minimal latency. | Model   working on Colab | Pass
||||||||
14 | TC-Monitor-01 | Model   Performance Monitoring | 1.   Run model on live data. 2. Track model performance and update as   needed.| Model   deployed on Nimbus | Live   data from users | Model   maintains consistent performance over time; feedback or drift management in   place if needed. | Model   Performing welll on Colab | Pass
||||||||
15 | TC-Report-01 | Reporting   and Insights Generation | 1.   Generate final report on project outcomes.2. Document model insights and impacts. | All   test cases validated | N/A | Final   report with key insights, findings, and future recommendations for the   model’s application. | Final   report and related documents prepared on Wiki | Pass




</body>

</html>
