# Personal-Loan-Acceptance-Prediction
Classification modeling of personal loan acceptance using the Bank Marketing Dataset. Includes EDA, Decision Tree training, and feature importance analysis to identify customer groups most likely to accept loan offers.

## Objective
Predict which customers are likely to accept a personal loan offer using the Bank Marketing Dataset. This classification task helps financial institutions identify customer groups more inclined to respond positively to loan campaigns.

## Dataset
The project uses the **Bank Marketing Dataset** (UCI Machine Learning Repository).  
It contains customer demographic and financial details such as:
- Age  
- Job  
- Marital Status  
- Balance  
- Duration of contact  
- Loan Acceptance (Target variable: yes/no)

## Approach
1. **Data Loading & Inspection**
   - Loaded dataset (`bank.csv`) using pandas
   - Inspected structure and verified records and features

2. **Exploratory Data Analysis (EDA)**
   - Histogram of age vs loan acceptance
   - Count plot of marital status vs loan acceptance
   - Explored job categories and financial balance distributions

3. **Data Preprocessing**
   - Converted target variable `y` (yes/no) into binary (1/0)
   - Applied one-hot encoding to categorical features (job, marital)
   - Selected key features: Age, Job, Marital, Balance, Duration

4. **Model Training**
   - Split dataset into training (80%) and testing (20%)
   - Trained a Decision Tree Classifier with max depth = 5

5. **Model Evaluation**
   - Measured accuracy score
   - Generated classification report and confusion matrix
   - Analyzed feature importance to identify top influencing factors

## Results & Insights
- **Model Accuracy:** Achieved approximately **89.61%**  
- **Top Influencing Factors:** Duration of contact, balance, and age showed the strongest impact on loan acceptance.  
- **Customer Trends:** Younger customers and those with higher balances were more likely to accept personal loan offers.  
- Decision Tree provided interpretable insights into customer behavior.

