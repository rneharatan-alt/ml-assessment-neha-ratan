```markdown
# B1. Problem Formulation

## (a) Machine Learning Formulation

This problem can be framed as a **supervised machine learning regression problem** because the business wants to predict a numeric outcome: the number of items sold after a promotion is run in a store during a given month.

### Target Variable
The target variable is:

- **items_sold** = total number of items sold in a store during a month.

### Candidate Input Features

Possible predictor variables include:

#### Store Features
- Store ID  
- Store size  
- Store location type (urban / semi-urban / rural)  
- Historical footfall  
- Historical average monthly sales  

#### Promotion Features
- Promotion type  
  (Flat Discount, BOGO, Free Gift, Category-Specific Offer, Loyalty Points Bonus)

#### Market Features
- Competition density  
- Nearby competitor presence  
- Customer demographics  
- Income level of local area  

#### Time Features
- Month  
- Season  
- Festival period indicator  
- Weekend count  

### Type of ML Problem

This is a **regression problem** because:

1. The output variable (items_sold) is numeric and continuous.  
2. The business wants to estimate expected sales volume under different conditions.  
3. Predictions can be compared across promotion types to choose the best one.  

Regression is therefore the most suitable approach.

---

## (b) Why Items Sold Is Better Than Revenue

Using **items_sold** is a more reliable target than total sales revenue because revenue is affected by factors other than promotion effectiveness.

### Why Revenue Can Mislead

Revenue depends on:

- Product pricing  
- Discount level  
- Product mix (premium vs low-cost items)  
- Seasonal pricing changes  
- Category margins  

A promotion may increase units sold significantly but lower average selling price. If only revenue is used, successful promotions may appear weak.

### Why Items Sold Is Better

Items sold directly measures customer demand and response:

- Did more customers buy products?  
- Did basket quantity increase?  
- Did the promotion stimulate purchasing behavior?  

This makes it a cleaner measure of promotional success.

### Broader Principle

This illustrates an important ML principle:

> The target variable should closely match the real business objective and should not be distorted by unrelated external factors.

Choosing the wrong target can lead to optimizing the wrong business outcome.

---

## (c) Better Modelling Strategy Than One Global Model

Instead of one single global model across all 50 stores, a better strategy is a **segmented or hierarchical modelling approach**.

### Recommended Segmentation

Build separate models (or sub-models) for:

- Urban stores  
- Semi-urban stores  
- Rural stores  

Further grouping can also be done by store size or competition density.

### Justification

Stores in different locations respond differently because of:

- Income levels  
- Customer preferences  
- Local competition  
- Shopping behavior  
- Demand patterns  

For example:

- Urban stores may respond better to Loyalty Points Bonus.  
- Rural stores may respond better to Flat Discounts.  
- Semi-urban stores may respond better to BOGO offers.  

A single global model averages these behaviors and may miss local patterns.

### Advanced Option

A **hierarchical model** can combine overall learning with store-level adjustments, giving both scale and local accuracy.
```


# B2. Data and EDA Strategy

## (a) Joining the Four Raw Tables

The raw data arrives in four tables:

1. **transactions** – item-level or bill-level sales records  
2. **store attributes** – store size, location type, demographics, competition density  
3. **promotion details** – promotion type, campaign dates, store assignments  
4. **calendar** – weekend flags, festival flags, month, season indicators  

### How to Join the Tables

### Step 1: Aggregate Transactions

First aggregate the transactions table to monthly store level using:

- `store_id`
- `year`
- `month`

Calculate:

- total items sold  
- total revenue  
- total transactions  
- average basket size  
- average selling price  

### Step 2: Join Store Attributes

Join using:

- `store_id`

Since store attributes are relatively static.

### Step 3: Join Promotion Details

Join using:

- `store_id`
- month / year

To identify which promotion ran in that store during that month.

### Step 4: Join Calendar Table

Join using:

- date / month / year

To add weekend counts, festival flags, seasonality, holidays.

---

### Grain of Final Modelling Dataset

**One row = one store for one month**

Example:

| store_id | month | promotion_type | items_sold |
|--------|------|---------------|-----------|
| 12 | Dec-2024 | Loyalty Bonus | 8,200 |

This is the correct grain because the business decision is monthly promotion allocation by store.

---

### Aggregations Before Modelling

For each store-month:

- total items sold *(target)*  
- total revenue  
- transaction count  
- average basket size  
- monthly footfall  
- weekend count  
- festival indicator  
- lagged prior month sales  
- rolling 3-month average sales  

These features improve predictive power.

---

## (b) Exploratory Data Analysis (EDA)

Before modelling, I would perform the following analyses:

---

### 1. Promotion Performance Comparison

**Chart:** Boxplot or bar chart of `items_sold` by promotion type.

**Look For:**

- Which promotions perform best on average  
- Variability in outcomes

**Impact:**

Helps assess whether promotion type is predictive.

---

### 2. Time Trend Analysis

**Chart:** Monthly line chart of total items sold over 3 years.

**Look For:**

- Seasonality  
- December spikes  
- Growth or decline trends

**Impact:**

Create month, quarter, festival, lag features.

---

### 3. Store Segment Comparison

**Chart:** Sales by urban / semi-urban / rural stores.

**Look For:**

- Different demand levels  
- Different promotion responses

**Impact:**

Use interaction terms or segmented models.

---

### 4. Correlation Heatmap

**Chart:** Numeric feature correlations.

**Look For:**

- Strong predictors  
- Multicollinearity

**Impact:**

Remove redundant variables or use tree models.

---

### 5. Distribution & Outlier Check

**Chart:** Histogram / boxplot of items_sold.

**Look For:**

- Skewness  
- Extreme outliers

**Impact:**

May log-transform target or winsorize outliers.

---

## (c) 80% Transactions Have No Promotion

### How This Imbalance Affects the Model

If most rows have no promotion, the model may learn to predict baseline sales well but fail to estimate the true uplift from promotions.

It may under-value promotions due to limited promoted examples.

### Steps to Address It

1. Stratified sampling across promotion vs non-promotion months  
2. Add promotion indicator feature  
3. Oversample promoted rows or weight them more  
4. Evaluate separately on promoted months  
5. Use uplift modelling / causal methods if available

This ensures better promotional decision-making.

---

# B3. Model Evaluation and Deployment

## (a) Train-Test Split and Metrics

### Correct Train-Test Split

Since data is monthly across 3 years:

- Train: first 2.5 years  
- Test: most recent 6 months (or last year)

This preserves time order.

### Why Random Split Is Wrong

Random split mixes future data into training and past data into testing, causing **data leakage**.

The model would learn future patterns not available in real deployment.

### Evaluation Metrics

#### RMSE (Root Mean Squared Error)

Measures average prediction error with stronger penalty on large misses.

Useful when big mistakes are costly.

#### MAE (Mean Absolute Error)

Average absolute error in units sold.

Easy for business teams to understand.

#### MAPE (optional)

Percentage error.

Useful for comparing stores of different sizes.

### Business Interpretation

If MAE = 120, predictions miss actual sales by ~120 items on average.

---

## (b) Explaining Different Recommendations for Store 12

The same store receives:

- December → Loyalty Points Bonus  
- March → Flat Discount

### How to Investigate

Use feature importance / SHAP values / partial dependence.

Check whether:

- December has festival season demand  
- Higher footfall in December  
- Loyal customers active in holidays  
- March slower demand needing price incentives

### Communication to Marketing Team

Explain:

> In December, seasonal traffic is already high, so rewarding loyal customers maximizes basket size. In March, traffic is weaker, so direct discounts better stimulate demand.

Thus recommendations change because monthly conditions change.

---

## (c) End-to-End Deployment Process

### 1. Save the Trained Model

Use:

- `joblib.dump(model.pkl)`  
or  
- `pickle`

Also save preprocessing pipeline.

### 2. Monthly Prediction Workflow

At start of each month:

1. Pull latest store data  
2. Add calendar variables  
3. Add planned promotions  
4. Apply same preprocessing pipeline  
5. Score all promotion options for each store  
6. Choose promotion with highest predicted items sold

### 3. Output to Business Team

Generate dashboard / CSV:

| Store | Recommended Promotion | Predicted Items Sold |

### 4. Monitoring Model Performance

Track:

- MAE / RMSE monthly  
- Prediction bias by store segment  
- Promotion recommendation acceptance rate  
- Actual vs predicted uplift

### 5. Retraining Triggers

Retrain when:

- Error rises materially  
- New promotion types introduced  
- Customer behavior shifts  
- Major seasonality changes  
- Competitor actions change demand

A quarterly or semi-annual retraining schedule is practical.