# ML Project Risk Register

## 1. False Positive Risk
The model may predict that a customer will leave when they actually intend to stay.

**Impact:** Unnecessary retention offers and wasted money.

**Prevention:** Review high-risk predictions before taking action.

## 2. False Negative Risk
The model may fail to identify a customer who is actually going to leave.

**Impact:** Loss of customers.

**Prevention:** Monitor recall and improve the model when necessary.

## 3. Data Privacy Risk
Customer information may be exposed or misused.

**Prevention:** Protect customer data and avoid publishing personal information.

## 4. Bias Risk
The model may produce unfair predictions for certain customer groups.

**Prevention:** Check model performance across relevant customer groups where appropriate.

## 5. Data Quality Risk
Missing or incorrect data may reduce prediction quality.

**Prevention:** Check missing values, duplicates and incorrect records before training.

## 6. Data Leakage Risk
The model may accidentally use information that would not be available when making real predictions.

**Prevention:** Only use information available at prediction time.

## 7. Human Review
Employees must review important predictions before contacting customers or making decisions.

## 8. Monitoring
Monitor accuracy, precision, recall and customer outcomes regularly.

## 9. Rollback Conditions
Stop using the model if:
- Prediction performance drops significantly.
- Data quality becomes unreliable.
- Unfair or harmful outcomes are detected.

Return to the simple rule-based baseline until the problem is fixed.
