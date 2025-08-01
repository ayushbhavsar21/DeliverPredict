# 📦 E-Commerce Product Delivery Prediction

## 🧠 Project Overview

This project aims to predict whether products from an international e-commerce company will reach customers **on time or not** using machine learning techniques. It also provides insights into the **factors influencing delivery performance** and **customer behavior patterns**.

The company primarily sells **electronic products**, and the dashboard visualizes model performance, data trends, and real-time predictions.

A fully interactive **Streamlit dashboard** has been **built and deployed**, offering an intuitive interface for model selection, evaluation, and inference.

---

## 📊 Data Dictionary

The dataset contains **10,999 observations** and **12 variables**, described below:

| Variable              | Description                                            |
| --------------------- | ------------------------------------------------------ |
| `ID`                  | ID Number of Customers                                 |
| `Warehouse_block`     | The Company's Warehouse block (A, B, C, D, E)          |
| `Mode_of_Shipment`    | Mode of shipment (Ship, Flight, Road)                  |
| `Customer_care_calls` | Number of calls made for shipment inquiries            |
| `Customer_rating`     | Customer rating (1 - Lowest, 5 - Highest)              |
| `Cost_of_the_Product` | Cost of the product in US Dollars                      |
| `Prior_purchases`     | Number of prior purchases                              |
| `Product_importance`  | Product importance categorization (low, medium, high)  |
| `Gender`              | Gender of customers (Male, Female)                     |
| `Discount_offered`    | Discount offered on specific products                  |
| `Weight_in_gms`       | Weight of the product in grams                         |
| `Reached.on.Time_Y.N` | Target variable (1 - Not on time, 0 - Reached on time) |

---

## 📈 Conclusion

The project focused on both **predictive modeling** and **insight extraction**:

### Key Insights:

* **Product Weight & Cost** significantly affect delivery time.

  * Products weighing **2500–3500 grams** and costing **under \$250** were more likely to be delivered on time.
* **Customer Behavior** has a strong influence.

  * More **customer calls** generally indicated delayed delivery.
  * Customers with **more prior purchases** had better on-time delivery rates, suggesting loyalty helps.
* **Discount Patterns** matter.

  * Products with **0–10% discount** were more likely to be late.
  * Discounts **above 10%** were linked to more timely deliveries.
* **Logistics Insights:**

  * Most products were shipped from **Warehouse F via ship**, possibly due to proximity to a **seaport**.

### Model Performance:

| Model               | Accuracy |
| ------------------- | -------- |
| Decision Tree       | 69.34%  |
| Random Forest       | 71.35%      |
| Logistic Regression | 63.91%      |
| K-Nearest Neighbors | 75.66%      |

The **K-Nearest Neighbors** model performed the best on this dataset.

---

## 🚀 Tech Stack

| Tool/Library            | Purpose                                          |
| ----------------------- | ------------------------------------------------ |
| **Python**              | Core programming language                        |
| **Pandas, NumPy**       | Data manipulation and preprocessing              |
| **Matplotlib, Seaborn** | Data visualization for exploratory analysis      |
| **scikit-learn**        | Machine learning model training and evaluation   |
| **joblib**              | Model serialization and loading                  |
| **Streamlit**           | Building and deploying interactive web dashboard |

---

## 🌐 Dashboard Deployment

An interactive **Streamlit dashboard** was developed and deployed to:

* Let users choose between multiple ML models (Random Forest, Decision Tree, Logistic Regression, KNN)
* View metrics like accuracy, confusion matrix, and classification report
* Analyze feature importances (model explainability)
* Explore EDA (distributions, target trends)
* Make live predictions based on user input

> 💻 This makes the project highly **accessible and interactive** for non-technical users.
