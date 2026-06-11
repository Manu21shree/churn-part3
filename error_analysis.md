# Error Analysis
## D2C Churn Prediction Model — Part 3

**Model:** Random Forest  
**Threshold:** 0.4  
**Test Set Results:**
- False Positives: 44 (predicted churn, customer stayed)
- False Negatives: 22 (predicted no churn, customer left)

---

## What Each Error Type Means for the Business

### False Positive
We predicted the customer would churn but they stayed.  
**Business cost:** We send a retention campaign to someone who 
did not need it. Wasted campaign spend, typically ₹10-40 per 
customer. Low cost error.

### False Negative
We predicted the customer would stay but they churned.  
**Business cost:** We miss a churner entirely. No intervention 
is sent. Customer leaves without us trying to save them.  
This is the more costly error — a lost customer is worth their 
full lifetime value.

---

## False Positive Cases — Predicted Churn, Customer Stayed

### FP Case 1: CUST00044
| Metric | Value |
|---|---|
| Churn Probability | 0.597 |
| Recency | 72 days |
| Frequency | 1 order |
| Monetary | ₹899 |
| Sessions (30d) | 6 |
| Actual Outcome | Did NOT churn |

**Why the model got it wrong:**
72 days recency and only 1 order in 180 days are strong churn 
signals. The model reasonably flagged this customer. However 
6 active sessions in the last 30 days suggest the customer was 
still engaged and eventually purchased in the target window. 
The model did not weight recent browsing activity strongly 
enough against the weak order history.

**Business risk:** Low. A retention campaign sent to this 
customer would not have been wasted — they were borderline 
and the nudge may have contributed to their return.

---

### FP Case 2: CUST00109
| Metric | Value |
|---|---|
| Churn Probability | 0.583 |
| Recency | 92 days |
| Frequency | 2 orders |
| Monetary | ₹1,622 |
| Sessions (30d) | 1 |
| Actual Outcome | Did NOT churn |

**Why the model got it wrong:**
92 days recency, low sessions, and moderate frequency all 
point to churn. The model was reasonable to flag this customer. 
The high monetary value (₹1,622) suggests this customer 
purchases infrequently but in large amounts. The model may 
be underweighting high monetary value customers who naturally 
have longer gaps between purchases.

**Business risk:** Low. Sending a campaign to a high-value 
customer who was not going to churn is a minor cost.

---

### FP Case 3: CUST00192
| Metric | Value |
|---|---|
| Churn Probability | 0.404 |
| Recency | 55 days |
| Frequency | 3 orders |
| Monetary | ₹2,264 |
| Sessions (30d) | 8 |
| Actual Outcome | Did NOT churn |

**Why the model got it wrong:**
This is a borderline case — probability of 0.404 is just above 
our 0.4 threshold. 3 orders and ₹2,264 spend are positive 
signals. 8 sessions and 55 days recency suggest an active 
customer. This false positive is a direct result of lowering 
the threshold to 0.4 — at 0.5 this customer would not have 
been flagged.

**Business risk:** Very low. This customer is clearly engaged 
and a retention campaign would be a welcome reward rather 
than an unnecessary cost.

---

### FP Case 4: CUST00335
| Metric | Value |
|---|---|
| Churn Probability | 0.729 |
| Recency | 148 days |
| Frequency | 2 orders |
| Monetary | ₹1,328 |
| Sessions (30d) | 7 |
| Actual Outcome | Did NOT churn |

**Why the model got it wrong:**
148 days recency is very high — nearly 5 months without an 
order. The model was strongly justified in predicting churn 
here. Yet the customer has 7 sessions in the last 30 days 
suggesting they came back to browse and eventually purchased. 
This customer was likely genuinely at risk but self-recovered 
due to organic browsing behaviour.

**Business risk:** Low. A win-back campaign sent here would 
have been appropriate given the 148 day gap.

---

### FP Case 5: CUST00437
| Metric | Value |
|---|---|
| Churn Probability | 0.910 |
| Recency | 151 days |
| Frequency | 1 order |
| Monetary | ₹729 |
| Sessions (30d) | 0 |
| Actual Outcome | Did NOT churn |

**Why the model got it wrong:**
This is the most confident false positive — 91% predicted 
churn probability. 151 days recency, 1 order, zero sessions. 
Every signal points to churn. The fact that this customer 
did not churn is genuinely surprising and may indicate a 
purchase through a channel not captured in web events 
such as a marketplace or offline purchase.

**Business risk:** Minimal. The model was justified. This 
looks like a data coverage gap rather than a model error.

---

## False Negative Cases — Predicted No Churn, Customer Left

### FN Case 1: CUST00067
| Metric | Value |
|---|---|
| Churn Probability | 0.388 |
| Recency | 63 days |
| Frequency | 2 orders |
| Monetary | ₹1,246 |
| Sessions (30d) | 1 |
| Actual Outcome | CHURNED |

**Why the model got it wrong:**
Probability of 0.388 is just below our 0.4 threshold — a 
near miss. 63 days recency and 2 orders looked acceptable 
to the model. But only 1 session in 30 days is a weak 
engagement signal that the model underweighted. 

**Business risk:** High. This customer spent ₹1,246 and 
was missed entirely. A small reduction in threshold to 
0.35 would have caught them.

---

### FN Case 2: CUST00184
| Metric | Value |
|---|---|
| Churn Probability | 0.035 |
| Recency | 14 days |
| Frequency | 3 orders |
| Monetary | ₹2,457 |
| Sessions (30d) | 6 |
| Actual Outcome | CHURNED |

**Why the model got it wrong:**
This is the most surprising false negative. 14 days recency, 
3 orders, ₹2,457 spend, 6 sessions — every signal says 
active loyal customer. Yet they churned. This suggests 
something happened outside the model's visibility — possibly 
a bad product experience, a competitor offer, or a personal 
circumstance. No model can predict these invisible events.

**Business risk:** Very high. This is a high value customer 
(₹2,457) that the model had no chance of flagging. Qualitative 
signals like support ticket sentiment or recent returns would 
need to be checked manually for customers like this.

---

### FN Case 3: CUST00247
| Metric | Value |
|---|---|
| Churn Probability | 0.328 |
| Recency | 57 days |
| Frequency | 2 orders |
| Monetary | ₹937 |
| Sessions (30d) | 5 |
| Actual Outcome | CHURNED |

**Why the model got it wrong:**
57 days recency and 5 sessions looked like a moderately 
engaged customer. The model assigned only 32.8% churn 
probability. However the combination of moderate recency 
and declining session activity (5 sessions but no cart 
adds) may indicate a customer in early disengagement that 
the model missed.

**Business risk:** Medium. ₹937 spend lost. Adding cart 
abandonment and wishlist signals more explicitly may help 
catch this pattern.

---

### FN Case 4: CUST00414
| Metric | Value |
|---|---|
| Churn Probability | 0.353 |
| Recency | 3 days |
| Frequency | 1 order |
| Monetary | ₹311 |
| Sessions (30d) | 5 |
| Actual Outcome | CHURNED |

**Why the model got it wrong:**
3 days recency strongly suppressed the churn probability. 
The model saw a very recent purchase and assumed safety. 
But this customer had only 1 order and low spend — a 
one-time buyer who happened to purchase recently before 
disappearing. Recency alone can be misleading for 
single-purchase customers.

**Business risk:** Low value customer (₹311) but highlights 
a model weakness — very recent single-purchase customers 
can still churn.

---

### FN Case 5: CUST00438
| Metric | Value |
|---|---|
| Churn Probability | 0.359 |
| Recency | 64 days |
| Frequency | 3 orders |
| Monetary | ₹2,466 |
| Sessions (30d) | 6 |
| Actual Outcome | CHURNED |

**Why the model got it wrong:**
3 orders and ₹2,466 spend is a strong loyal customer 
profile. 6 sessions and 64 days recency looked safe to 
the model. This is a significant miss — a high value 
customer lost without any intervention attempt.

**Business risk:** Very high. ₹2,466 in lost revenue. 
This customer's profile is similar to CUST00184 — 
outwardly healthy signals hiding an invisible churn trigger. 
Recommend adding support ticket sentiment and return rate 
as higher-weight features in the next model iteration.

---

## Key Takeaways

1. **False Negatives are more costly than False Positives** 
   for this use case — a missed churner costs their full 
   LTV while a false alarm costs only campaign spend.

2. **High recency + zero sessions = almost certain churn** 
   — CUST00437 had both and was correctly flagged despite 
   being a false positive.

3. **Very recent purchases can mask churn risk** — 
   CUST00414 and CUST00184 both had recent activity 
   but churned, suggesting single-signal reliance on 
   recency is dangerous.

4. **High value false negatives need manual review** — 
   customers with monetary above ₹2,000 who are borderline 
   should be manually reviewed regardless of model output.

5. **Threshold of 0.4 was the right business choice** — 
   it caught 146 true churners (recall 0.869) at the cost 
   of 44 false alarms, an acceptable tradeoff.