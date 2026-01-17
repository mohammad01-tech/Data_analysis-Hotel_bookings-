# Hotel Reservation Cancellation Analysis

## 1. Business Problem

Hotels face revenue loss due to frequent reservation cancellations. Cancellations lead to:

* Empty rooms
* Loss of potential income
* Poor demand planning

The goal of this project is to analyze hotel reservation data to:

* Understand why cancellations happen
* Identify key factors behind cancellations
* Suggest data-driven strategies to reduce cancellations and improve revenue

---

## 2. Assumptions

* The dataset correctly represents hotel booking behavior for the given time period.
* There are no major abnormal events (pandemic, war, disasters) affecting the data.
* Customer behavior patterns are consistent within the dataset period.
* All missing values and errors can be handled using standard cleaning methods.
* Hotels are not currently using advanced data-driven cancellation control strategies.
* Cancellation directly impacts revenue through unsold rooms.
* Customer booking behavior is influenced by price, lead time, and booking channel.

---

## 3. Data Overview

* Dataset: Hotel booking data (2015–2017)
* Rows: ~118,000 bookings
* Target variable: `is_canceled` (1 = canceled, 0 = not canceled)
* Key features: price (adr), lead time, booking channel, deposit type, customer type, stay duration, repeat guest status

---

## 4. Data Preparation

* Removed duplicate records (~31,984 rows)
* Handled missing values (children, country, agent, company)
* Removed invalid prices (negative ADR)
* Removed unrealistic guest records (0 adults, 0 children, 0 babies)
* Treated extreme outliers in price and stay duration


---

## 5. Objectives

* Analyze booking and cancellation trends
* Identify variables that influence cancellations
* Study the impact of cancellations on revenue
* Provide recommendations to reduce cancellations
* Support better pricing and promotion decisions

---

## 6. Research Questions

* What factors influence hotel reservation cancellations?
* Do higher prices lead to more cancellations?
* Does booking earlier increase the chance of cancellation?
* Which booking channel has the highest cancellation rate?
* How do customer types affect cancellation behavior?
* What is the impact of cancellations on hotel revenue?

---

## 7. Hypotheses

* Higher room prices lead to more cancellations.
* Bookings made far in advance are more likely to be cancelled.
* Online bookings have higher cancellation rates than offline bookings.
* Customers without deposits cancel more frequently.
* Certain customer segments cancel more than others.
* Cancellations significantly reduce hotel revenue.

---

## 8. Exploratory Data Analysis (EDA)

Key EDA areas include:

* Overall cancellation rate
* Cancellation by price range
* Cancellation by booking channels
* Cancellation by lead time
* Cancellation by customer type
* Cancellation by deposit type

---

## 9. Statistical / Inferential Analysis

* Test if price and cancellation are related
* Test if lead time affects cancellation
* Compare cancellation rates across channels
* Use hypothesis testing, ANOVA, or chi-square where suitable

---

# Report

##  Cancellation Rate by Deposit Type

![](Images/cancel_by_deposit_type.png)

### Insight

The chart shows that cancellation behavior varies strongly by deposit type.
Surprisingly, **Non-Refund** bookings show extremely high cancellation. This suggests that many of these records may come from special contracts, agents, or group deals rather than true prepaid individual customers.

### Business Meaning

Deposit policy alone is not enough. Hotels must review how “non-refundable” rules are applied across different customer types and channels.

---

##  Cancellation Rate by Distribution Channel

![](Images/cancel_vs_channel.png)

### Insight

Bookings made through **Travel Agents and Tour Operators (TA/TO)** have the highest cancellation rate, while **Direct** and **Corporate** bookings are the most reliable.

### Business Meaning

Third-party platforms increase cancellation risk. Hotels should encourage direct bookings and apply stricter rules for high-risk channels.

---

##  Lead Time vs Cancellation

![](Images/lead_vs_cancel.png)

### Insight

Cancelled bookings have much higher lead time compared to non-cancelled ones. Customers who book far in advance are more likely to cancel later.

### Business Meaning

Long lead-time bookings are risky. These bookings should require deposits or stricter cancellation policies.

---

##  Price (ADR) vs Cancellation

![](Images/price_vs_cancel.png)


### Insight

Cancelled bookings tend to have slightly higher prices and more high-price outliers compared to non-cancelled bookings.

### Business Meaning

High prices increase hesitation and cancellation risk. Flexible pricing and early-bird discounts may reduce cancellations.

---

##  Cancellation by Customer  Type

![](Images/cancel_by_cus_type.png)

### Insight

Certain customer and deposit groups cancel much more than others, showing that cancellation behavior depends heavily on customer segment and contract type.

### Business Meaning

Hotels should design different policies for different customer groups instead of using one rule for all.

---

## Statistical Testing – Validating EDA

To confirm that EDA results were not just visual coincidence, statistical tests were performed.

### Price vs Cancellation

* T-test p-value = 0.0 (< 0.05)
* Conclusion: Price significantly affects cancellation
* Null hypothesis rejected

### Lead Time vs Cancellation

* T-test p-value = 0.0 (< 0.05)
* Conclusion: Lead time significantly affects cancellation
* Null hypothesis rejected

### Deposit Type vs Cancellation

* Chi-square p-value = 0.0 (< 0.05)
* Conclusion: Deposit type and cancellation are significantly related
* Null hypothesis rejected

### Customer Type vs Cancellation

* Chi-square p-value ≈ 0 (< 0.05)
* Conclusion: Customer type significantly affects cancellation
* Null hypothesis rejected

### Distribution Channel vs Cancellation

* Chi-square p-value = 0.0 (< 0.05)
* Conclusion: Booking channel significantly affects cancellation
* Null hypothesis rejected

---

## Business Story – Answering the Problem

### Original Business Problem

Hotels lose revenue due to frequent reservation cancellations, causing empty rooms, income loss, and poor demand planning.

### What the Data Revealed

* Around one-third of all bookings are cancelled
* Bookings made far in advance cancel much more
* High-priced bookings cancel more often
* Travel-agent and online channels are riskier than direct and corporate bookings
* Deposit and customer type strongly influence commitment
* All findings were statistically significant

### Final Business Answer

Yes, the business problem was solved.
Cancellations mainly happen because of:

* Long lead time
* High price
* High-risk booking channels
* Weak or poorly designed deposit policies
* Certain customer segments

---

## Recommendations to Hotels

* Take deposits for long lead-time bookings
* Apply stricter rules for travel-agent and online channels
* Encourage direct bookings using offers and loyalty programs
* Use smarter pricing for early bookings
* Give flexible policies only to loyal customers

### Expected Impact

These actions will reduce cancellations, improve room utilization, and protect hotel revenue.
