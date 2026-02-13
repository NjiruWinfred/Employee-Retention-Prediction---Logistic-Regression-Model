# Employee Retention Prediction - Logistic Regression Model

A machine learning project that predicts employee turnover using Logistic Regression to help HR departments identify factors influencing employee retention.

## 📋 Project Overview

This project analyzes HR data to predict whether employees will leave the company or continue working. Using various employee metrics and characteristics, the model achieves **76.5% accuracy** in predicting employee retention.

## 🎯 Problem Statement

Employee turnover is costly for organizations. This project aims to:
1. Identify key factors that influence employee retention
2. Build a predictive model to forecast employee departures
3. Help HR departments take proactive measures to retain valuable employees

## 📊 Dataset

**File**: `HR_comma_sep.csv`

**Features**:
- `satisfaction_level`: Employee satisfaction score (0-1)
- `last_evaluation`: Performance evaluation score (0-1)
- `number_project`: Number of projects handled
- `average_montly_hours`: Average monthly working hours
- `time_spend_company`: Years spent at the company
- `Work_accident`: Whether employee had a workplace accident (0/1)
- `promotion_last_5years`: Promoted in last 5 years (0/1)
- `Department`: Employee's department
- `salary`: Salary level (low/medium/high)
- `left`: Target variable - whether employee left (1) or stayed (0)

## 🔍 Analysis Steps

### 1. Exploratory Data Analysis (EDA)
- Analyzed correlation between variables and employee retention
- Identified key factors: satisfaction level, average monthly hours, promotions, salary, and department

### 2. Data Visualization
- **Salary Impact**: Bar charts showing retention rates across salary levels
- **Department Analysis**: Correlation between departments and retention

### 3. Model Development
- Selected features based on EDA findings
- Encoded categorical variables (salary, department) using one-hot encoding
- Split data into training (80%) and testing (20%) sets
- Trained Logistic Regression model

### 4. Model Evaluation
- Achieved **76.5% accuracy** on test data
- Consistent performance between training and testing sets

## 🛠️ Technologies Used

- **Python 3.x**
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computations
- **matplotlib**: Data visualization
- **scikit-learn**: Machine learning (Logistic Regression, train-test split, metrics)

## 📦 Installation

### Prerequisites
- Python 3.7 or higher
- pip package manager

### Setup Instructions

1. Clone the repository:
```bash
git clone https://github.com/yourusername/employee-retention-prediction.git
cd employee-retention-prediction
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

3. Run the notebook:
```bash
jupyter notebook Winfred_Njiru_Logistic_Regression.ipynb
```

## 🚀 Usage

### Running in Google Colab

1. Upload the notebook to [Google Colab](https://colab.research.google.com)
2. Upload `HR_comma_sep.csv` to your Google Drive
3. Update the file path in the notebook to match your Drive location
4. Run all cells sequentially

### Running Locally

```bash
# Ensure you have the dataset in the same directory
jupyter notebook Winfred_Njiru_Logistic_Regression.ipynb
```

## 📈 Key Findings

### Features Impacting Employee Retention

1. **Satisfaction Level**: Strong negative correlation - lower satisfaction = higher turnover
2. **Average Monthly Hours**: Extreme hours (too low or too high) correlate with leaving
3. **Promotions**: Employees without recent promotions more likely to leave
4. **Salary**: Lower salary levels associated with higher turnover
5. **Department**: Certain departments show higher retention rates

### Model Performance

```
Training Accuracy: 77.7%
Testing Accuracy: 76.5%
```

The model shows good generalization with minimal overfitting.

## 💡 Example Usage

### Making Predictions

```python
# Load the trained model
from sklearn.linear_model import LogisticRegression

# Prepare employee data
employee_data = pd.DataFrame({
    'satisfaction_level': [0.38],
    'average_montly_hours': [250],
    'promotion_last_5years': [0],
    'salary_low': [1],
    'salary_medium': [0],
    'dept_sales': [1],
    # ... other encoded features
})

# Predict
prediction = model.predict(employee_data)
# 0 = Will stay, 1 = Will leave
```

## 📊 Visualizations Included

1. **Salary vs Retention**: Bar charts showing retention rates by salary level
2. **Department vs Retention**: Comparative analysis across departments
3. **Feature Correlation**: Understanding relationships between variables

## 🎓 Business Insights

### HR Recommendations

Based on the model findings:

1. **Monitor Satisfaction Levels**: Implement regular employee satisfaction surveys
2. **Review Workload**: Address extreme working hours (both overwork and underutilization)
3. **Promotion Opportunities**: Create clear career progression paths
4. **Competitive Compensation**: Ensure salary competitiveness, especially for low-paid roles
5. **Department-Specific Strategies**: Tailor retention programs by department

### Cost-Benefit Analysis

- **Early Identification**: Predict at-risk employees before they leave
- **Targeted Interventions**: Focus retention efforts on high-risk employees
- **ROI**: Reduce recruitment and training costs associated with turnover

## 🔬 Model Details

### Algorithm: Logistic Regression

**Why Logistic Regression?**
- Interpretable coefficients show factor importance
- Probabilistic predictions (confidence scores)
- Fast training and prediction
- Works well for binary classification

### Feature Engineering

- **One-Hot Encoding**: Converted categorical variables (salary, department)
- **Feature Selection**: Used domain knowledge and EDA to select relevant features
- **Standardization**: Not required for logistic regression with encoded features

### Hyperparameters

```python
LogisticRegression(max_iter=1000)
```

## 🚧 Future Improvements

1. **Feature Engineering**: Create interaction terms and polynomial features
2. **Advanced Models**: Try Random Forest, XGBoost, or Neural Networks
3. **Cross-Validation**: Implement k-fold cross-validation for robust evaluation
4. **Class Imbalance**: Address if dataset has unequal class distribution
5. **Feature Importance**: Analyze logistic regression coefficients
6. **Deployment**: Create a web app for HR teams to use the model

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

- Improve model accuracy
- Add more visualizations
- Enhance documentation
- Add prediction explanations (SHAP values)
- Create a deployment pipeline

**Steps to contribute:**
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/Enhancement`)
3. Commit changes (`git commit -m 'Add enhancement'`)
4. Push to branch (`git push origin feature/Enhancement`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Winfred Mutitu Njiru**
- Email: winniemutitu@outlook.com

## 🙏 Acknowledgments

- Dataset inspired by real-world HR analytics use cases
- Built using scikit-learn best practices
- Visualization techniques from matplotlib documentation

## 📚 Additional Resources

### Learn More About:
- [Logistic Regression](https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression)
- [Employee Retention Analytics](https://www.shrm.org/topics-tools/news/talent-acquisition/using-analytics-to-predict-employee-turnover)
- [HR Analytics Best Practices](https://www.analyticsinhr.com/blog/hr-analytics/)

### Related Projects
- Predictive HR Analytics
- Employee Churn Prediction
- Workforce Planning with ML

## 📞 Contact

For questions, suggestions, or collaboration:
- Email: winniemutitu@outlook.com
- Open an issue in the repository

## 📊 Project Structure

```
employee-retention-prediction/
├── Winfred_Njiru_Logistic_Regression.ipynb  # Main notebook
├── HR_comma_sep.csv                         # Dataset (add separately)
├── README.md                                # This file
├── requirements.txt                         # Dependencies
├── LICENSE                                  # MIT License
└── gitignore.txt                           # Git ignore file
```

---

⭐ **If this project helps you, please consider giving it a star!**

**Built with ❤️ for better employee retention strategies**
