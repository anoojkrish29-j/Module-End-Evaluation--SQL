# Module-End-Evaluation--SQL
Module End Evaluation- SQL-DA
# E-Commerce Customer Churn Analysis using MySQL

The project uses an e-commerce customer churn dataset containing customer details, shopping preferences, payment methods, order information, satisfaction scores, complaints, and churn status.

### Data Cleaning
- Identified missing values in the dataset.
- Handled missing numerical values using **mean** for:
  - WarehouseToHome
  - HourSpendOnApp
  - OrderAmountHikeFromlastYear
  - DaySinceLastOrder
- Handled missing values using **mode** for:
  - Tenure
  - CouponUsed
  - OrderCount
- Removed outliers from the WarehouseToHome column.
- Standardized inconsistent values in payment modes, login devices, and order categories.
- Verified the dataset after cleaning to check for remaining NULL values.

### Data Transformation
- Renamed columns
  - PreferedOrderCat to PreferredOrderCat
  - HourSpendOnApp to HoursSpentOnApp
- Created a new column `ComplaintReceived` to display complaint status as Yes or No.
- Created a new column `ChurnStatus` to classify customers as Churned or Active.
- Removed the original Churn and Complain columns after creating the new descriptive columns.

### Data Exploration and Analysis
Performed SQL queries to analyse customer behaviour and identify patterns, including:

1. Count of active and churned customers.
2. Average tenure and total cashback of churned customers.
3. Percentage of churned customers who raised complaints.
4. City tier with the highest number of churned customers in the Laptop & Accessory category.
5. Most preferred payment mode among active customers.
6. Total order amount hike for single customers preferring mobile phones.
7. Average number of registered devices among UPI users.
8. City tier with the highest number of customers.
9. Gender with the highest total coupon usage.
10. Customer count and maximum app usage hours by order category.
11. Total orders placed by credit card users with the highest satisfaction score.
12. Average satisfaction score of customers who raised complaints.
13. Distinct order categories among customers who used more than five coupons.
14. Top three order categories based on average cashback.
15. Payment modes with an average tenure of 10 and total order count above 500.
16. Customer distribution by warehouse distance category and churn status.
17. Married customers from City Tier 1 whose order count is above the overall average.

- Created a separate `customer_returns` table.
- Added return records with ReturnID, CustomerID, ReturnDate, and RefundAmount.
- Used an INNER JOIN to combine customer details with return records.
- Filtered the results to identify churned customers who had also raised complaints.
