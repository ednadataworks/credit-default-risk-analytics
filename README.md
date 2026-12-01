# 💳 Credit Default Risk Analytics

### Customer Segmentation · Machine Learning · Business Decision Support

The objective of this project is to identify **credit card clients who are likely to default on their next payment** and translate model predictions into an actionable early-warning policy.

The analysis uses six months of payment and billing history from **30,000 credit card clients**.

After data cleaning, the project combines two complementary approaches:

- **K-means clustering** to identify behavioural customer segments
- **Supervised classification** to estimate each client's probability of default

Five classification models were compared:

`Decision Tree` · `Logistic Regression` · `Random Forest` · `SVM` · `Neural Network`

The results show that accuracy alone is misleading because default cases represent a minority of clients. Model performance was therefore evaluated using **precision, recall, F1-score, and business costs**.

Four behavioural segments were identified. The highest-risk segment, labelled **Chronic Arrears**, represented 12% of clients but accounted for 34% of observed defaults.

At the standard threshold of 0.50, the models missed a large share of defaulters. A cost-based threshold of **0.20** increased logistic-regression recall from **27% to 65%** and produced a higher estimated net value than a simple delinquency rule.

The project illustrates that the most useful model is not necessarily the most complex one. The final decision depends strongly on **classification thresholds, error costs, operational capacity, interpretability, and fairness**.

### My Contribution

This was an **academic group project** completed as part of my MSc in Artificial Intelligence & Business Analytics.

My contributions included:

- Data preparation and exploratory analysis
- Customer segmentation and risk-profile interpretation
- Classification-model evaluation
- Translation of technical results into business insights
- Discussion of model limitations, fairness, and recommendations
- Synthesis and communication of the final findings

### Tools & Methods

`R` · `K-means` · `Logistic Regression` · `Decision Tree` · `Random Forest` · `SVM` · `Neural Network` · `Classification Metrics` · `Threshold Optimization` · `Credit Risk Analytics`
