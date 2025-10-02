# Ecommerce-Customer-Churn-Analysis

->Title of the Project: Ecommerce Customer Churn Analysis

->Dataset Source(Kaggle):  https://www.kaggle.com/datasets/ankitverma2010/ecommerce-customer-churn-analysis-and-prediction/data

->Objective: To analyze 5630 customer records to uncover the churn rate and the key factors driving it.

->Key Performance Indicators(KPIs):

1.	Churn Rate

2.	Churn by Demographics & Customer Behaviour / Operational Features:
   
•	Gender 

•	City Tier

•	Marital Status

•	No of Addresses

•	Preferred Categories

•	Preferred Payment Mode

•	Days Since Last Order

•	Warehouse To Home Distance

3.	Churn by Customer Engagement:
   
•	Average hours spend on App

•	Preferred Login Device

•	No of registered devices

•	Average Tenure

4.	Churn by Customer Value Metric
   
•	Average Order Count

•	Average number of coupons used 

•	Average Order Amount Hike from last year 

•	Average Cashback Amount 

5.	Customer Satisfaction & Complaints:
   
•	% of customers satisfied

•	% of customers who raised complaints

->Approach:

1.	Imported the dataset(Kaggle) into excel using Data->Get Data->csv_file.

2.	Before loading the dataset, transformed it using Power Query Editor.
     •	Handled null values(median imputation) and duplicates.
  	
     •	Formatted columns(Mobile Phone,Phone->Phone, rounding upto 2 decimal)

     •	Detected Outliers using IQR(skewed distribution)

     •	Pivot tables and Charts used for analysis and insights.

-> Result/Impact:

1. Churn Rate: 17% churn rate identified which indicates moderate retention.
   
2. Churn by Demographics & Customer Behaviour / Operational Features:
   
    • Male churn rate more(18%) than Female churn rate(15%):Males are slightly more prone to leave. Reason can include difference in engagement habits and more purpose-driven shopping.
   
    •	City Tier 3 churn rate>2>1: Younger city-tier or mid-tier location users show higher churn. Reason can include better alternatives and weaker brand loyalty.
   
    •	Single(27%)>Divorced(15%)>Married(12%): Single users churn the most (27%). Reason can include higher experimentation, fewer responsibilities, and budget sensitivity.
  
    •	Product Category: Mobile buyers (27%) churn more than fashion (15%). Reason can include heavy competition and discount-driven switching.

    •	Payment Method: COD (25%) and e-wallet (23%) users churn more, reflecting low trust and transactional loyalty.

 3. Engagement Metric:

    • Tenure: Non-churned have a tenure of 11 months while churned have 4 months tenure.
    
    • Login Device: Web shoppers churn more (20%) than app users (16%) since app users stay engaged through convenience and push notifications.

    • Devices Registered: Multi-device users churn higher (35% at 6 devices), reflecting opportunistic or non-primary shopping behavior.

4. Customer Value Metric:

   • Cashback: Churned users received lower cashback (₹160 vs ₹181), showing they are more incentive-sensitive.

   • Delivery Distance: Churned users live farther (16.8 km vs 15.3 km), and longer delivery times increase churn.


5. Customer Satisfaction & Complaints:

   • Complaints: Half of the customers who raised complaints churned, proving poor issue resolution is a key churn driver.

   • Satisfaction Score: Higher satisfaction groups still show high churn (e.g., 40% in Mobile), indicating survey bias and weak loyalty despite positive ratings.











