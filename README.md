# Customer Segmentation Analysis

## Oasis Infobyte Data Analytics Internship - Level 1 Task 2

### Project Overview

This project performs customer segmentation using the K-Means Clustering algorithm. The objective is to group customers based on their Annual Income and Spending Score, helping businesses understand customer behavior and develop targeted marketing strategies.

---

## Objective

- Perform data preprocessing and cleaning.
- Explore customer demographics using visualizations.
- Apply the K-Means clustering algorithm.
- Identify different customer groups.
- Generate business insights from the identified clusters.

---

## Dataset

**Dataset Name:** Mall Customers Dataset

**Features:**

- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Project Workflow

1. Import required libraries.
2. Load the dataset.
3. Explore and clean the data.
4. Perform Exploratory Data Analysis (EDA).
5. Scale selected features.
6. Determine the optimal number of clusters using the Elbow Method.
7. Train the K-Means clustering model.
8. Visualize customer segments.
9. Interpret the clusters and derive business insights.

---

## Visualizations

### 1. Age Distribution

<img width="882" height="597" alt="Screenshot 2026-08-03 202126" src="https://github.com/user-attachments/assets/84c4d19c-baf2-4e3c-ad1c-cd117f14a240" />


---

### 2. Annual Income Distribution

<img width="891" height="610" alt="Screenshot 2026-08-03 202148" src="https://github.com/user-attachments/assets/7f77d5f6-6016-4cf7-889a-65cd3a7e7fc4" />


---

### 3. Spending Score Distribution

<img width="885" height="595" alt="Screenshot 2026-08-03 202708" src="https://github.com/user-attachments/assets/467711b0-9af5-4d61-93fa-04adf2bbaeb4" />


---

### 4. Elbow Method

<img width="852" height="588" alt="Screenshot 2026-08-03 202823" src="https://github.com/user-attachments/assets/d7be8a1c-4387-4171-85d8-8ba30dae4728" />


---

### 5. Customer Segmentation

<img width="915" height="587" alt="Screenshot 2026-08-03 203000" src="https://github.com/user-attachments/assets/87ebf8c3-4a2f-4c00-9609-995abb2c1c96" />


---

## Business Insights

- Premium Customers:
  High annual income with high spending score. These customers contribute significantly to revenue and should be retained through loyalty programs.

- Potential Customers:
  High annual income but low spending score. Targeted promotions and personalized recommendations can encourage higher spending.

- Frequent Buyers:
  Low annual income with high spending score. Attractive discounts and affordable offers can improve customer satisfaction.

- Budget Customers:
  Low annual income and low spending score. These customers prefer economical products and seasonal offers.

- Regular Customers:
  Average income and average spending score. They represent a stable customer base and should be engaged through consistent marketing campaigns.

---

## Results

- Successfully segmented customers into five distinct clusters.
- Visualized customer groups using scatter plots.
- Identified different purchasing behaviors.
- Generated business recommendations based on clustering results.

---

## Conclusion

Customer segmentation using K-Means clustering enables businesses to better understand customer behavior and create effective marketing strategies. By targeting each customer segment with suitable campaigns, organizations can improve customer satisfaction, increase sales, and optimize business performance.

---

## Project Structure

```
Customer_Segmentation/
│
├── Customer_Segmentation.ipynb
├── Mall_Customers.csv
├── README.md
├── output/
│   ├── Customer_Segments.csv
│
└── screenshots/
    ├── age_distribution.png
    ├── annual_income_distribution.png
    ├── spending_score_distribution.png
    ├── elbow_method.png
    └── customer_segmentation.png
```

---

## Author

**Name:** Sai Keerthi

**Internship:** Oasis Infobyte - Data Analytics Internship
