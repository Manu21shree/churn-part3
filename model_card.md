# Model Card
## D2C Customer Churn Prediction Model

---

## Model Details

| Field | Details |
|---|---|
| Model Type | Random Forest Classifier |
| Version | 1.0 |
| Date | October 2025 |
| Framework | scikit-learn |
| Saved As | model.pkl |
| Decision Threshold | 0.4 |

---

## Intended Use

### What this model is for
This model predicts whether a D2C customer will make no purchase 
in the 60 days following the snapshot date of 2025-09-30. A 
prediction of 1 means the customer is likely to churn. A 
prediction of 0 means they are likely to remain active.

The model is intended to support the retention and CRM team in 
prioritising which customers should receive proactive retention 
campaigns before they disengage completely.

### Who should use it
- CRM and retention teams selecting customers for campaigns
- Marketing teams allocating retention budget
- Data analysts monitoring customer health

### Who should NOT use it
- Do not use to make permanent decisions about customer accounts
- Do not use as the sole basis for removing customers from 
  communication lists
- Do not use for customers who signed up after 2025-09-30 without 
  retraining

---

## Data Used

### Source
`rfm_modeling_snapshot.csv` — a pre-built feature table combining 
data from customers, orders, support tickets, web events, and 
intervention history as of 2025-09-30.

### Snapshot Date
2025-09-30

### Target Variable
`churn_next_60d` — binary label where 1 means the customer made 
no purchase between 2025-10-01 and 2025-11-29.

### Features Used

| Feature | Description |
|---|---|
| recency_days | Days since last order before snapshot |
| frequency_180d | Number of orders in last 180 days |
| monetary_180d | Total spend in last 180 days (₹) |
| return_rate_180d | Proportion of orders returned |
| avg_discount_pct_180d | Average discount used |
| avg_rating_180d | Average order rating |
| category_diversity_180d | Number of different categories purchased |
| ticket_count_90d | Support tickets raised in last 90 days |
| negative_ticket_rate_90d | Proportion of tickets with negative sentiment |
| avg_resolution_hours_90d | Average ticket resolution time |
| days_since_signup | Customer tenure in days |
| sessions_30d | Web sessions in last 30 days |
| product_views_30d | Product pages viewed in last 30 days |
| cart_adds_30d | Cart additions in last 30 days |
| wishlist_adds_30d | Wishlist additions in last 30 days |
| abandoned_carts_30d | Abandoned carts in last 30 days |
| email_opens_30d | Marketing emails opened in last 30 days |
| campaign_clicks_30d | Campaign link clicks in last 30 days |
| last_visit_days_ago | Days since last website visit |
| city_tier | Customer city market tier |
| age_group | Customer age bracket |
| acquisition_channel | Channel through which customer was acquired |
| loyalty_tier | Loyalty programme tier |
| preferred_category | Preferred product category |
| marketing_consent | Whether customer opted into marketing |

### Leakage Prevention
All features use only data available on or before 2025-09-30. 
Post-snapshot orders were identified and excluded during feature 
preparation. The target variable and split column were removed 
from the feature set before training.

---

## Model Approach

### Baseline Model
Logistic Regression with max_iter=1000 and random_state=42. 
Trained on the training split and evaluated on validation split. 
Used as a benchmark to measure the value added by the stronger model.

### Final Model
Random Forest Classifier with 100 trees, max_depth=10, 
class_weight=balanced, and random_state=42. Selected over 
Logistic Regression based on overall performance and ability 
to capture non-linear relationships between features.

### Train / Validation / Test Split
Used the pre-assigned split column from the dataset.

| Split | Customers |
|---|---|
| Train | 1,728 |
| Validation | 336 |
| Test | 336 |

---

## Performance

### Validation Set Comparison

| Metric | Logistic Regression | Random Forest |
|---|---|---|
| Accuracy | 0.815 | 0.798 |
| Precision | 0.820 | 0.784 |
| Recall | 0.741 | 0.741 |
| F1 Score | 0.779 | 0.762 |
| ROC-AUC | 0.885 | 0.872 |

### Final Model — Test Set (Threshold = 0.4)

| Metric | Value |
|---|---|
| Accuracy | 0.804 |
| Precision | 0.768 |
| Recall | 0.869 |
| F1 Score | 0.816 |
| ROC-AUC | 0.880 |

### Confusion Matrix (Test Set)

| | Predicted No Churn | Predicted Churn |
|---|---|---|
| Actually No Churn | 124 (TN) | 44 (FP) |
| Actually Churned | 22 (FN) | 146 (TP) |

### Threshold Selection
Default threshold of 0.5 was lowered to 0.4 for business reasons. 
Missing a churner (false negative) costs more than sending an 
unnecessary campaign (false positive). Lowering the threshold 
increases recall from 0.741 to 0.869 — catching significantly 
more churners at the cost of 44 additional false alarms.

---

## Top Features by Importance

| Rank | Feature | Importance |
|---|---|---|
| 1 | recency_days | 0.258 |
| 2 | last_visit_days_ago | 0.165 |
| 3 | monetary_180d | 0.086 |
| 4 | days_since_signup | 0.054 |
| 5 | avg_discount_pct_180d | 0.051 |

Recency is the dominant predictor — consistent with findings 
from Part 1 EDA where churned customers had a median recency 
of 125 days versus 32 days for retained customers.

---

## Limitations

1. **Single snapshot** — the model was trained on one point in 
   time (2025-09-30). Customer behaviour patterns may shift 
   over time, especially around sales seasons or new product 
   launches.

2. **Invisible churn triggers** — some customers with healthy 
   signals still churned (see CUST00184 in error analysis). 
   External factors like competitor offers or personal 
   circumstances are not captured in the data.

3. **Label encoding** — categorical variables were label 
   encoded which assumes an ordinal relationship between 
   categories. One-hot encoding may improve performance 
   in future iterations.

4. **No temporal validation** — the model was not tested 
   on a future time period. Performance may degrade as 
   the snapshot date becomes more distant.

5. **Web events limited to 30 days** — behavioural signals 
   only cover the final 30 days before snapshot. Longer 
   windows may capture richer engagement patterns.

---

## Ethical Risks

1. **Discount targeting bias** — if the model flags 
   discount-sensitive customers as high churn risk, the 
   retention team may offer them deeper discounts, 
   reinforcing discount dependency rather than building 
   real loyalty.

2. **Demographic proxies** — features like city_tier and 
   age_group may act as proxies for income or demographic 
   segments. Retention campaigns should not systematically 
   exclude lower-tier or older customer groups based on 
   model output alone.

3. **Self-fulfilling prophecy** — customers predicted to 
   churn who receive no intervention because they fall 
   below budget priority may churn precisely because they 
   received no attention. Model predictions should inform 
   decisions, not replace human judgment.

4. **Privacy** — the model uses browsing behaviour, 
   purchase history, and support interactions. Customers 
   should be informed that their data is used for 
   personalised retention decisions per applicable 
   data protection regulations.

---

## Monitoring Needs

1. **Retrain monthly** — customer behaviour shifts over 
   time. The model should be retrained on fresh data 
   every 30 days.

2. **Monitor recall on live data** — if recall drops 
   below 0.80 on new batches, trigger a retraining cycle.

3. **Track false negative rate** — specifically monitor 
   high-value customers (monetary above ₹2,000) who 
   were predicted as no-churn but left.

4. **Feature drift** — monitor whether the distribution 
   of recency_days and sessions_30d shifts significantly 
   from the training distribution, as these are the top 
   two features.

---

## When the Model Should NOT Be Used

- On customers who signed up after 2025-09-30 without 
  retraining on newer data
- As the only input for removing customers from all 
  marketing communications
- During major sale events like Diwali or end-of-season 
  sales where purchase patterns are abnormal
- When web event tracking is broken or incomplete — 
  sessions_30d and last_visit_days_ago are top features 
  and missing data will degrade predictions significantly
- To make decisions about individual high-value customers 
  without human review of their full profile

---

*This model card was prepared as part of the D2C Customer 
Churn Intelligence Capstone Project. All metrics are based 
on the test set evaluation dated October 2025.*