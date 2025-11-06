# Retail Sales and Customer Insights — OmniRetail Global (SQL)


An SQL-driven analytics project for a global retailer that uncovers **sales trends**, **top-performing products**, **profit margins**, and **customer value segments**, empowering data-backed business decisions.


---

## Dashboard
- **Dashboard (view/download):** _https://drive.google.com/file/d/16o-tOf98_pp7OuCL1HLAn9WyBYPg2wOP/view?usp=drive_link_

- [

![Image](https://github.com/user-attachments/assets/04f47f05-ea87-4954-b693-b99e2edf064c)

](url)


## Table of Contents
- [About the Project](#about-the-project)
- [Dataset (Synthetic)](#dataset-synthetic)
- [Business Questions](#business-questions)
- [Features & KPIs](#features--kpis)
- [Steps Followed](#steps-followed)
- [Contact](#contact)

---

##  About the Project
**Goal:** Provide business leaders with clear insights into **sales performance, profitability, and customer behavior across regions, products, and representatives** using pure SQL analysis.  
**Tech:** MySQL (**joins, aggregations, subqueries, CASE statements, window functions**).  
**Brand:**  **OmniRetail Global Sales** (Fictional Retail Dataset).


---

##  Dataset 


Key tables used:
- `customers`
- `orders`
- `orderdetails`
- `products`
- `productlines`
- `payments`
- `employees`






---

##  Business Questions
1. What are the **average order values** by country?  
2. Which **product lines** generate the highest total sales?  
3. Who are the **top 10 best-selling products** by quantity?  
4. How do **sales representatives** perform across customers?  
5. What is the **average number of orders per customer**?  
6. What percentage of **orders were shipped on time**?  
7. Which products have the **highest profit margins**?  
8. How can customers be segmented into **High, Medium, and Low Value**?  
9. Which products are **frequently co-purchased** (cross-sell potential)?


---

##  Features & KPIs
- **Country-level order averages** (using `AVG()` and grouping)
- **Top-selling product lines** (aggregate revenue by category)
- **Sales Rep performance** (JOINs + SUM by employee)
- **Order frequency per customer** (aggregate + COUNT DISTINCT)
- **On-time shipping %** (conditional `CASE WHEN`)
- **Profit margin analysis** (sales vs cost comparison)
- **Customer segmentation** (nested query with thresholds)
- **Cross-sell matrix** (self-join to identify co-purchased products)

---

## Steps Followed
**1) Load & structure data**  
- Loaded the OmniRetail Global Sales dataset into MySQL Workbench.
- Verified all table relationships — customers, orders, orderdetails, products, employees, and payments.
- Used primary–foreign key joins to prepare a unified view for sales and performance analysis.


**2) Calculate average order value by country**  
- Joined customers, orders, and orderdetails tables.
- Used **AVG(quantityOrdered * priceEach)** grouped by country to find per-country averages.


**3) Identify top-performing product lines**  
- Aggregated total sales using **SUM(quantityOrdered * priceEach)** by productLine.  
- Ranked results with ORDER BY total_sales DESC to highlight high-performing categories  

**4) Find top 10 best-selling products**  
- Grouped orderdetails by productName and used SUM(quantityOrdered) for total units sold.
- Applied LIMIT 10 to extract the top-selling products 


**5) Evaluate sales performance of representatives**  

- Joined employees, customers, and payments tables
- Aggregated SUM(amount) grouped by each employee’s name to compare sales representatives’ performance.


**6) Analyze customer ordering behavior**  
- Calculated **COUNT(orderNumber) / COUNT(DISTINCT customerNumber)** to find average orders per customer.
- Used LEFT JOIN between customers and orders for inclusive results (including customers with no orders).


**7) Measure on-time shipment performance**  
- Used a conditional aggregation:
- SUM(CASE WHEN shippedDate <= requiredDate THEN 1 ELSE 0 END) / COUNT(*) * 100 
to determine the percentage of on-time deliveries.


**8) Compute profit margins per product**  
- Compared total revenue ( quantityOrdered * priceEach) vs total cost (quantityOrdered * buyPrice).
- Subtracted the two to get profit margin and grouped by productName.


**9) Segment customers by value tier**  
- Nested subquery summed total purchase amount per customer.
- Applied a CASE WHEN classification:

        > 100000 → High Value

        > 50000 → Medium Value

        Else → Low Value


**10) Identify co-purchased products (cross-sell analysis)**  
- Self-joined orderdetails to pair products within the same order.  
- Used COUNT(*) to determine frequently co-purchased items.
- Ordered results by descending co_purchase_count to surface cross-sell opportunities.


**11) Final insights**  
- Combined results into a unified SQL analysis highlighting country-level performance, rep efficiency, and customer segmentation.
- Results exported as .sql script and .csv summary tables for visualization and reporting.


---


