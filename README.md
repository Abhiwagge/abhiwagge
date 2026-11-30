# 👋 Hi, I'm Abhishek Wagge

<div align="center">

![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=2196F3&center=true&vCenter=true&width=600&lines=Data+Analyst+%7C+BI+Developer;SQL+%7C+Python+%7C+Excel+%7C+Power+BI;Turning+Data+into+Decisions+%F0%9F%93%8A)

</div>

---

## 🎯 About Me

🎓 Completed an intensive **5-month Data Analytics training** at **Innomatics Research Labs**  
📊 Passionate about transforming raw data into actionable business insights  
🔍 Seeking roles in **Data Analysis | MIS | Business Intelligence**  
📧 abhishekwagge6363@gmail.com  
📍 India  

---

## 🛠️ Tech Stack & Skills

<div align="center">

| Category | Tools & Technologies |
|----------|---------------------|
| 🗄️ **Databases** | MySQL, MySQL Workbench, Databricks |
| 🐍 **Programming** | Python (Jupyter Notebook) |
| 📊 **BI & Visualization** | Power BI (Power Query, DAX, Star Schema) |
| 📈 **Spreadsheets** | Microsoft Excel (Advanced) |
| 🧠 **Data Modeling** | Star Schema, EER Diagrams, Stored Procedures |

</div>

---

## 💡 Skills Deep Dive

### 🗄️ SQL / MySQL
```sql
-- From writing basic queries to advanced database design
SELECT student_name, assignment_score
FROM students
WHERE (COURSE = 'Power BI' OR COURSE = 'Data Science')
  AND attendance_percentage > 80;
```
- ✅ SELECT, WHERE, AND/OR/NOT, LIKE (`%`, `_`), BETWEEN, IN
- ✅ Aggregate functions: COUNT, SUM, AVG, MIN, MAX
- ✅ String functions: UPPER, LOWER, LENGTH, CONCAT, SUBSTRING, TRIM, REPLACE
- ✅ Stored Procedures (CREATE PROCEDURE, CALL)
- ✅ Indexes (BTREE), Views, Functions
- ✅ EER Diagrams & Data Modeling
- ✅ Multiple schemas: `sql_training`, `food_delivery_dc`, `movies_db`, `flights`

---

### 🐍 Python (Jupyter Notebook)
```python
# Password Strength Checker
if len(password) >= 8:
    for i in password:
        if i in cap:            cap_count += 1
        elif i in cap.lower():  small_count += 1
        elif i in "0123456789": number_count += 1
        else:                   special_count += 1

if cap_count>=1 and small_count>=1 and number_count>=1 and special_count>=1:
    print("Strong Password ✅")
else:
    print("Weak Password ❌")
```
- ✅ Control flow: loops, conditionals, functions
- ✅ String operations & built-ins
- ✅ Jupyter Notebook environment

---

### 📊 Microsoft Excel (Advanced)
- ✅ **Lookup Functions:** VLOOKUP, XLOOKUP, HLOOKUP
- ✅ **Logical Functions:** IF, AND, OR, NOT
- ✅ **Statistical:** SUMIF, AVERAGEIF, COUNTIF, SUMIFS, AVERAGEIFS, COUNTIFS
- ✅ **Text Functions:** PROPER, TRIM, LOWER, LEFT, FIND, TEXTJOIN, TEXT (date formatting)
- ✅ **Pivot Tables & Charts**
- ✅ **Business Dashboards** — built Sales Performance Reports (₹22,45,470 total sales | 2,372 units | 120 orders | 6 cities | 12 sales reps)
- ✅ Conditional Formatting, Data Cleaning workflows
- ✅ E-commerce & Retail Case Studies

---

### 📈 Power BI
- ✅ **Power Query Editor** — data transformation, column profiling, Applied Steps
- ✅ **Data Modeling** — Star Schema: FactSales + DimDate, DimCustomer, DimProduct, DimStore, DimSalesperson
- ✅ **DAX** — AVERAGEX, SUMX, calculated columns (PRIORITY_SALES, CALCULATED_UNIT_PRICE), measures
- ✅ **Visualizations:** Bar, Line, Pie, Donut, Funnel, Waterfall charts; KPI Cards; Slicers
- ✅ Databricks integration (catalog & schema setup)

---

## 🚀 Projects

### 1. 🏫 Student Database Analysis (SQL)
> **Tools:** MySQL | **Dataset:** `sql_training.students`

Built and queried a student database with 85+ queries covering filtering, aggregation, and string manipulation. Practiced complex WHERE clauses combining multiple conditions on course enrollment and attendance data.

---

### 2. 🍔 Food Delivery Orders Analysis (SQL)
> **Tools:** MySQL | **Dataset:** `food_delivery_dc.orders`

Analyzed food delivery data using LIKE patterns, BETWEEN ranges, and IN operators to extract insights on customer behavior, city-wise orders, and restaurant performance.

**Key columns:** `order_id`, `customer_name`, `city`, `restaurant`, `food_category`, `order_value`, `delivery_fee`, `delivery_time_min`, `restaurant_rating`, `payment_method`

---

### 3. 🏨 Hotel Booking EER Schema (SQL Data Modeling)
> **Tools:** MySQL Workbench (EER Diagram Designer)

Designed a complete relational database schema for a hotel booking system:
- **Tables:** `stays`, `bookings`, `guests`, `rooms`, `hotels`, `staff`, `room_types`
- Defined primary keys, foreign keys, and relationships between all 7 entities

---

### 4. ✈️ Flight Booking Analytics (SQL)
> **Tools:** MySQL | **Dataset:** `flights`

Performed exploratory data analysis on flight booking data using aggregations, filtering, and sorting.

---

### 5. 🛒 Retail Data Cleaning & Dashboard (Excel)
> **Tools:** Microsoft Excel

Applied data cleaning techniques (PROPER, TRIM, text normalization) on raw retail data, then built a business report dashboard:
- **Total Sales:** ₹27,19,070
- Avg Order Value, Highest/Lowest order tracking
- Pivot tables with dynamic charts

---

### 6. 💼 Sales Performance Dashboard (Excel)
> **Tools:** Microsoft Excel

Built an end-to-end sales analytics dashboard:

| Metric | Value |
|--------|-------|
| 💰 Total Sales | ₹22,45,470 |
| 📦 Total Units | 2,372 |
| 🧾 Total Orders | 120 |
| 🏙️ Cities Covered | 6 |
| 👥 Sales Reps | 12 |

---

### 7. 🛍️ Superstore Sales Analysis (Power BI)
> **Tools:** Power BI | **Dataset:** Superstore (2014–2017)

Multi-year trend analysis dashboard:
- **Categories:** Technology (36.4%), Office Supplies (32.3%), Furniture (31.3%)
- **Total Sales:** $2.30M across 4 years
- Region-wise, category-wise bar & pie charts, year slicers

---

### 8. 🏏 IPL 2025 Analysis Dashboard (Power BI)
> **Tools:** Power BI | **Dataset:** IPL 2025

Interactive cricket analytics dashboard:
- **74 matches** | **10 teams** | 🏆 **RCB** title winner
- Match outcomes, team performance, run rate visuals

---

### 9. 🛒 E-Commerce Analytics Dashboard (Power BI)
> **Tools:** Power BI | **Data Model:** Star Schema

Enterprise-grade BI dashboard with full star schema modeling:

| KPI | Value |
|-----|-------|
| 💰 Total Sales | 71.80M |
| 📈 Total Profit | 26.33M |
| 📊 Avg Net Sales | 23.93K |

- Multi-page report: Customer, Orders, Order Items, Product pages
- DAX columns: `PRIORITY_SALES` (HIGH/NORMAL), `CALCULATED_UNIT_PRICE`

---

### 10. 🔐 Password Strength Checker (Python)
> **Tools:** Python 3, Jupyter Notebook

Rule-based password validator checking minimum 8 characters, uppercase, lowercase, digit, and special character requirements.

---

## 📊 GitHub Stats

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Abhiwagge&show_icons=true&theme=tokyonight&hide_border=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Abhiwagge&layout=compact&theme=tokyonight&hide_border=true)

</div>

---

## 🏅 Skills Badges

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)
![Microsoft Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Power Bi](https://img.shields.io/badge/power_bi-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=Databricks&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white)

</div>

---

## 📫 Let's Connect!

<div align="center">

[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abhishekwagge6363@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Abhiwagge)

</div>

---

<div align="center">
  <i>⚡ "Data is the new oil — I'm here to refine it." ⚡</i>
</div>
