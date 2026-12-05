## E-Commerce Customer Churn Analysis (MySQL)

### Project Overview
This project analyzes historical e-commerce customer data in MySQL to understand customer attrition patterns, satisfaction scores, payment preferences, order behavior, and complaint impact so businesses can improve retention[cite: 11].

### Database & Tools Used
* **Database:** MySQL (`ecomm` database with `customer_churn` and `customer_returns` tables)[cite: 6, 11]
* **SQL Concepts:** `UPDATE`, `DELETE`, `ALTER TABLE`, `CASE` / `IF`, aggregate functions (`COUNT`, `SUM`, `AVG`, `MAX`, `ROUND`), `GROUP BY`, `HAVING`, subqueries, and `JOIN`

### Project Workflow
1. **Data Cleaning**
   * Imputed rounded mean values for `WarehouseToHome`, `HourSpendOnApp`, `OrderAmountHikeFromlastYear`, and `DaySinceLastOrder`[cite: 11].
   * Imputed mode values for `Tenure`, `CouponUsed`, and `OrderCount`[cite: 11].
   * Removed outlier rows where `WarehouseToHome > 100`[cite: 11].
   * Standardized labels across `PreferredLoginDevice`, `PreferedOrderCat`, and `PreferredPaymentMode` (such as `Phone` / `Mobile` to `Mobile Phone`, `COD` to `Cash on Delivery`, and `CC` to `Credit Card`)[cite: 6, 11].
2. **Data Transformation**
   * Renamed `PreferedOrderCat` to `PreferredOrderCat` and `HourSpendOnApp` to `HoursSpentOnApp`[cite: 11].
   * Created `ComplaintReceived` (`Yes` / `No`) and `ChurnStatus` (`Churned` / `Active`) columns[cite: 11].
   * Dropped the original `Churn` and `Complain` columns[cite: 11].
3. **Exploratory Data Analysis**
   * Evaluated churn vs. active counts, average tenure, total cashback, and complaint rates among churned customers[cite: 11].
   * Analyzed city tiers, preferred payment modes, order hikes, registered devices for UPI users, coupon usage by gender, app hours, satisfaction scores, and top cashback categories[cite: 11].
   * Grouped customers into warehouse-to-home distance brackets (`Very Close Distance`, `Close Distance`, `Moderate Distance`, `Far Distance`) alongside churn status[cite: 11].
   * Created `customer_returns` and joined it with `customer_churn` to inspect return records for churned customers who filed complaints[cite: 11].

### How to Run
1. Disable safe update mode in MySQL Workbench (`Edit` → `Preferences` → `SQL Editor` → uncheck **Safe Updates**, then reconnect—or run `SET SQL_SAFE_UPDATES = 0;` in your session).
2. Load the `ecomm` database and full `customer_churn` dataset.
3. Execute the **Data Cleaning**, **Data Transformation**, and **Exploration & Analysis** queries in order.
