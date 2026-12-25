# Analyzing E-Learning Platform Purchases using MySQL

This repository contains the **Data Analytics (DA) Module-End 3** project focused on designing a relational database and analyzing online course purchase data using **MySQL 8.0** and **MySQL Workbench**.

## 📋 Project Overview

An online e-learning platform sells digital courses across multiple categories to learners worldwide. The goal of this project is to analyze **sales trends**, **learner behavior**, and **popular course categories** using core and advanced SQL techniques—including **Joins, Aggregations, Subqueries, Correlated Subqueries, CTEs, CASE Expressions, NULL Handling, and Views**.

## 🗂️ Repository Contents

| File Name | Description |
| :--- | :--- |
| `DA V8 M3-MySQL.pdf` | Module-End assignment prompt, dataset schema, requirements, and evaluation rubric. |
| `Analyzing_Data.pdf` | Complete MySQL Workbench execution screenshots, SQL queries, and result grids. |
| `README_ELearning_MySQL.md` | Project documentation, schema overview, and key insights. |

## 🗄️ Database Schema (`Sales`)

The relational database contains **3 normalized tables** connected via Primary and Foreign Keys:

1. **`learners`** (**5 records**)
   * `learner_id` (`INT`, `PRIMARY KEY`)
   * `full_name` (`VARCHAR(100)`)
   * `country` (`VARCHAR(100)`)
2. **`courses`** (**6 records**)
   * `course_id` (`INT`, `PRIMARY KEY`)
   * `course_name` (`VARCHAR(100)`)
   * `category` (`VARCHAR(100)`) — *HR, IT, Marketing, Finance, Language*
   * `unit_price` (`DECIMAL(10, 2)`)
3. **`purchases`** (**6 records**)
   * `purchase_id` (`INT`, `PRIMARY KEY`)
   * `learner_id` (`INT`, `FOREIGN KEY` referencing `learners(learner_id)`)
   * `course_id` (`INT`, `FOREIGN KEY` referencing `courses(course_id)`)
   * `quantity` (`INT`)
   * `purchase_date` (`DATE`)

## ⚙️ SQL Tasks & Analytical Queries Covered

### 1. Database Setup & Data Entry
* Created the `Sales` database and the `learners`, `courses`, and `purchases` tables with `PRIMARY KEY` and `FOREIGN KEY` constraints.
* Populated sample records for **5 learners** (India, USA, UK, Singapore), **6 courses** across **5 categories**, and **6 purchase transactions**.

### 2. Data Exploration Using Joins
* **`INNER JOIN`**, **`LEFT JOIN`**, and **`RIGHT JOIN`** combining all three tables to display:
  * `Learner_Name`, `Course_Name`, `Category`, `Quantity`, `Total_Amount` (rounded to 2 decimal places using `ROUND()`), and `Purchase_Date`, sorted by `Total_Amount DESC`.

### 3. Core Analytical Queries (Q1–Q5)
* **Q1:** Total spending per learner with their country.
* **Q2:** Top 3 most purchased courses by total quantity (*Spoken English, Digital Marketing, Python*).
* **Q3:** Total revenue and unique learner count per category.
* **Q4:** Learners who purchased from more than one category (*Ram* — 2 categories).
* **Q5:** Courses that have never been purchased (`LEFT JOIN` with `WHERE PU.purchase_id IS NULL`).

### 4. Subqueries & Correlated Subqueries (Q6–Q8)
* **Q6:** Learners whose total spending is above the overall average learner spending (*Vini* and *Ram*).
* **Q7:** Courses priced higher than any course in the `'Beginner'` category using `> ANY (...)`.
* **Q8 (Correlated Subquery):** Learners who spent more than the average spending in their own country (*Ram* in India).

### 5. CTE, CASE, NULL Handling & View (Q9–Q12)
* **Q9 (CTE):** Used `WITH Learner_Spending AS (...)` to calculate total spending per learner and filter those above `10,000`.
* **Q10 (`CASE`):** Segmented learners into `'HIGH VALUE'` (`> 15,000`), `'MEDIUM VALUE'` (`8,000–15,000`), and `'LOW VALUE'` (`< 8,000`).
* **Q11 (`IFNULL`):** Displayed all courses and replaced `NULL` purchase quantities with `0`.
* **Q12 (`VIEW`):** Created `category_performance_view` showing `Category`, `Total_Revenue`, `Number_Of_Purchases`, and `Avg_Revenue_Per_Purchase`.

## 📊 Key Insights

* **Top-Spending Learner:** **Vini (UK)** generated the highest revenue (**199,995.00** from 5 Digital Marketing courses), followed by **Ram (India)** at **135,998.00**.
* **Most Popular Courses (by Quantity):** **Spoken English** (6), **Digital Marketing** (5), and **Python** (4).
* **Top Revenue Categories:** **Marketing** (**199,995.00**) leads total revenue, followed by **IT** (**129,999.00**) and **Finance** (**104,997.00**).
* **Cross-Category Engagement:** **Ram** is the only learner who purchased across multiple categories (HR and Language).

## 🛠️ Tools Used

* **MySQL Server 8.0**
* **MySQL Workbench**

## 🚀 How to Run

1. Open **MySQL Workbench** and connect to your local MySQL 8.0 instance.
2. Run the `CREATE DATABASE`, `CREATE TABLE`, and `INSERT` statements from `Analyzing_Data.pdf`.
3. Execute each query section (Joins, Analytical Queries, Subqueries, CTE, `CASE`, `IFNULL`, and `CREATE VIEW`) sequentially to inspect the results.
4. Query the final view with `SELECT * FROM category_performance_view;`.
