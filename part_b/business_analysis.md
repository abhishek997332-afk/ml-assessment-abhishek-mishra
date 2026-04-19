# Business Case Analysis — Promotion Effectiveness

---

## B1. Problem Formulation

### (a)

The target variable is **items_sold**, which represents the number of products sold in each store.

The input features include store attributes (store size, location type), promotion type, time-related features (month, weekend, festival), and competition density.

This is a **supervised regression problem** because the goal is to predict a continuous numerical value (items sold) based on input features.

---

### (b)

Using total sales revenue can be misleading because it depends on pricing, discounts, and product mix. A promotion may increase revenue due to higher prices rather than increased demand.

Items sold is a better target variable because it directly reflects customer demand and the effectiveness of promotions.

This illustrates the principle that the target variable should closely align with the actual business objective being optimized.

---

### (c)

Instead of using a single global model, a better approach is to use **segmented models** based on store location or cluster similar stores together.

This allows the model to capture differences in customer behavior across urban, semi-urban, and rural stores, leading to more accurate predictions.

---

## B2. Data and EDA Strategy

### (a)

The data from transactions, store attributes, promotions, and calendar tables would be joined using common keys such as store_id and transaction_date.

The final dataset would have a grain of **one row per store per day (or transaction period)**.

Aggregations may include total items sold, average basket size, total visits, and promotion indicators for each time period.

---

### (b)

Key EDA steps include:

1. **Distribution of items sold**
   To understand overall sales patterns and detect skewness or outliers.

2. **Sales by promotion type**
   To evaluate which promotions are generally more effective.

3. **Sales trends over time**
   To identify seasonality, trends, and festival effects.

4. **Correlation analysis**
   To understand relationships between numerical variables like competition density and sales.

These insights help in feature engineering and selecting appropriate models.

---

### (c)

The imbalance (80% no promotion) can bias the model toward predicting lower sales associated with no promotion.

To address this, techniques such as resampling, weighting, or ensuring balanced representation of promotion types during training can be used.

---

## B3. Model Evaluation and Deployment

### (a)

A time-based train-test split should be used, where earlier data is used for training and the most recent data for testing.

A random split is inappropriate because it would mix past and future data, causing data leakage.

Evaluation metrics include:

* **RMSE**: Measures overall prediction error magnitude.
* **MAE**: Measures average absolute error and is easier to interpret.

These metrics help assess how accurately the model predicts items sold.

---

### (b)

Feature importance can be used to understand which factors influence the model’s predictions.

For example, in December, factors like festivals and seasonal demand may increase the effectiveness of loyalty programs, while in March, price-sensitive promotions like discounts may perform better.

These insights can be communicated to the marketing team to explain why different promotions are recommended at different times.

---

### (c)

The trained model can be saved using joblib or pickle.

Each month, new data is preprocessed using the same pipeline and passed into the model to generate predictions.

Monitoring should include tracking prediction errors over time and comparing actual vs predicted sales.

If performance degrades significantly, the model should be retrained using updated data to maintain accuracy.

---
