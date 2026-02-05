# Mobility & Urban Analytics: Predicting Rider Churn (Bay Wheels 2024) 🚲

![Python](https://img.shields.io/badge/Python-3.9-blue) ![XGBoost](https://img.shields.io/badge/Model-XGBoost-orange) ![Power BI](https://img.shields.io/badge/Viz-Power%20BI-yellow)

## 📌 Project Overview
**The Business Problem:**
As a regular Bay Wheels rider, I noticed a huge drop in ridership during San Francisco winters. For Lyft, distinguishing between a **Seasonal Lapse** (someone taking a break due to rain) and **Permanent Churn** (someone cancelling their sub) is a million-dollar problem.

**The Goal:**
Build a machine learning model to predict exactly *which* subscribers are at risk of leaving in December, so marketing can target them with retention incentives.

---

## 🔧 The Data Challenge
**Dataset:** 1.2 Million trip logs (Jan–Dec 2024).

**The Hurdle:**
The public Bay Wheels dataset is anonymized and no longer includes `user_id`. You cannot perform churn analysis if you cannot track a specific user's history.

**My Solution (Simulation):**
Instead of giving up, I modeled this as a simulation problem.
* **Synthetic IDs:** I engineered a subscriber base using a **Pareto Distribution (80/20 rule)** to mimic real-world frequency patterns.
* **Behavioral Integrity:** While the IDs are simulated, the underlying patterns (timestamps, station locations, route preferences) remain 100% authentic to the real 2024 data.

---

## 🧠 Modeling & Approach
I engineered features to capture **User Intent**, not just trip counts.

* **Model:** XGBoost Classifier (Chosen for its ability to handle class imbalance).
* **Key Features Created:**
    * `Commuter_Score`: Ratio of trips taken during Rush Hour (M-F, 8AM/5PM).
    * `Recency`: Days since last ride.
    * `Tenure`: Days since first ride.
    * `Home_Station`: The station ID most frequently used by the rider.

---

## 💡 Key Insights & Results

### 1. The "Commuter Shield"
* **Finding:** Users with a Commuter Score > 0.5 were **40% less likely to churn**, even in bad weather.
* **Business Impact:** Utility riders are "sticky." Marketing budget should NOT be wasted on them; they will stay regardless of rain.

### 2. The "Student Flight" (False Alarm)
* **Finding:** My model flagged a massive churn spike at **Euclid Ave & Hearst Ave**.
* **Context:** This station is next to UC Berkeley. The "churn" was actually students going home for winter break.
* **Strategy:** Pause marketing for this segment in Dec; re-engage in Jan (Start of Semester).

### 3. Geospatial Risk Map
* **Finding:** High-LTV (Lifetime Value) users cluster around transit hubs like **Caltrain** and the **Ferry Building**, while high-churn users cluster around recreational spots like Golden Gate Park.
