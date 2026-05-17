# Customer Churn Prediction using Neural Network

## Project Overview
This project focuses on predicting customer churn using an Artificial Neural Network (ANN).

Customer churn means identifying whether a customer is likely to leave a service or continue using it. The model predicts:

- 0 = Customer Retained
- 1 = Customer Churned

This project includes data preprocessing, neural network training, model evaluation and hyperparameter testing.

---

## Dataset Information

**Dataset Name:** customer_churn_nn.csv
https://drive.google.com/drive/folders/1akV6po4Nrgkc3yQrJkzA6cJlV-wBvUYs

- Total Records: 2000
- Total Features: 17
- Target Column: 'churn'

### Features Used
- region  
- plan_type  
- contract_type  
- payment_method  
- tenure_months  
- monthly_charges_inr  
- avg_login_days_per_month  
- support_tickets_last_90_days  
- payment_delay_days  
- data_usage_gb  
- satisfaction_score  
- last_complaint_days_ago  
- discount_percent  
- autopay_enabled  
- referral_count  

### Removed Column
- customer_id (identifier column)

---

## Task 1: Dataset Understanding

Performed basic data exploration:

- Loaded dataset
- Checked dataset shape
- Checked column names
- Checked missing values
- Viewed statistical summary
- Analyzed churn distribution

### Dataset Shape
- Rows: 2000
- Columns: 17

### Missing Values
No missing values found.

### Class Distribution
- Retained Customers: 1969
- Churned Customers: 31

The dataset is highly imbalanced.

---

## Task 2: Data Preprocessing

Steps performed:

- Removed 'customer_id'
- Applied Label Encoding on categorical columns:
  - region
  - plan_type
  - contract_type
  - payment_method
- Split dataset into training and testing sets
- Applied StandardScaler for feature scaling

---

## Task 3: Neural Network Model

Built a Feed Forward Neural Network using TensorFlow/Keras.

### Model Architecture

- Input Layer
- Hidden Layer 1: 16 neurons (ReLU)
- Hidden Layer 2: 8 neurons (ReLU)
- Output Layer: 1 neuron (Sigmoid)

### Model Settings

- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Metric: Accuracy

---

## Task 4: Model Training and Evaluation

Training configuration:

- Epochs: 50
- Batch Size: 16
- Validation Split: 20%

### Final Test Results

- Test Accuracy: 98%
- Test Loss: 0.106

---

## Confusion Matrix Results

- Correctly predicted retained customers: 392
- Incorrect retained predictions: 1
- Missed churn customers: 7
- Correct churn predictions: 0

The model performed well on majority class prediction but struggled with churn prediction because of class imbalance.

---

## Classification Report

### Class 0 (Retained)
- Precision: 0.98
- Recall: 1.00
- F1-score: 0.99

### Class 1 (Churn)
- Precision: 0.00
- Recall: 0.00
- F1-score: 0.00

---

## Training Visualizations

This project includes:

- Accuracy graph
- Validation graph
- Confusion matrix heatmap

Output file:
- evaluation_outputs.png

---

## Task 5: Hyperparameter Experiments

| Experiment   | Hidden Layers | Activation  | Epochs  | Batch Size  | Accuracy   |
|--------------|---------------|-------------|---------|-------------|------------|
| Experiment 1 |    16,8       |    ReLU     |    50   |      8      |     96%    |
| Experiment 2 |    32,16      |    ReLU     |   100   |      16     |     98%    |
| Experiment 3 |    16,8       |    Tanh     |    50   |      8      |     94%    |

Best performing model:
- Hidden layers: 32,16
- ReLU activation
- 100 epochs

---

## Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow/Keras

---


## Conclusion

This project successfully built a neural network model for customer churn prediction.

Although the model achieved high overall accuracy, it struggled to detect actual churn customers because of dataset imbalance.