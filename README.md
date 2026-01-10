# 🏭 Manufacturing Efficiency & Workforce Performance Dashboard

## 📌 Project Overview

This project analyzes **manufacturing efficiency and workforce productivity** using **Microsoft Power BI**. By combining manufacturing production data with employee performance metrics, the dashboard delivers **data-driven insights** into production costs, efficiency, operational trends, and workforce performance.

The dashboard is designed as a **one-page, interactive analytical view** to support better manufacturing and operational decision-making.

---

## 🎯 Project Objectives

- Analyze production costs and identify key cost drivers  
- Evaluate product-wise manufacturing efficiency  
- Identify production trends and seasonal patterns  
- Assess employee distribution and performance across departments  
- Understand the relationship between workforce productivity and manufacturing efficiency  
- Build an interactive, business-focused Power BI dashboard  

---

## 📂 Dataset Description

### 📁 ManufacturingDataset1.xlsx (Production Data)
- ProductID (Primary Key)
- ProductType
- ProductionDate
- ProductionCost
- QuantityProduced
- CountryOfOrigin
- WarehouseLocation

### 📁 ManufacturingDataset2.xlsx (Employee Data)
- EmployeeID
- Department
- HireDate
- Salary
- PerformanceRating
- CountryOfOperation
- ProductID (Foreign Key)
- Employee Training Record

---

## ⚙️ Tools & Technologies

- **Microsoft Power BI Desktop**
- **Power Query Editor**
- **DAX (Data Analysis Expressions)**
- **Microsoft Excel**

---

## 🧹 Data Preparation & Modeling

- Removed duplicate and inconsistent records  
- Standardized data types (dates, numeric fields, text)  
- Created calculated columns and DAX measures  
- Established relationships using `ProductID`  
- Structured employee training records  
- Categorized products into broader product categories  

---

## 📊 Dashboard Features

### 🔹 Key Performance Indicators (KPIs)
- Total Manufacturing Cost  
- Total Units Produced  
- Average Production Cost  
- Total Workforce  

### 🔹 Visual Analytics
- Cost per Unit by Product Type  
- Average Production Cost by Product Type  
- Production Quantity Trend over Time  
- Average Performance Rating by Department  
- Employee Distribution by Department  
- Average Production by Warehouse Location  
- Production Cost by Country of Origin  

### 🔹 Interactivity
- Slicers for:
  - Year
  - Product Category
  - Product Type
  - Department
  - Country of Origin  
- Cross-filtering enabled across all visuals  
![image](https://github.com/Shivu7889/Manufacturing_Analytics_PowerBI_Dashboard/blob/d1408c380854c47b4f209da8978190132d5bb331/dashboardpage1.png)
![image](https://github.com/Shivu7889/Manufacturing_Analytics_PowerBI_Dashboard/blob/d1408c380854c47b4f209da8978190132d5bb331/dashboardpage2.png)
---

## 🧠 Key Business Insights

- Automobiles and Machinery products are the largest cost drivers.  
- Electronics and Automobiles contribute the highest production volumes.  
- Production shows seasonal and time-based fluctuations.  
- Departments with higher performance ratings demonstrate better efficiency.  
- Central warehouses handle higher production volumes, indicating operational optimization.  

---

## 📈 Objective Alignment

The dashboard supports manufacturing decision-making by:
- Highlighting inefficiencies in production costs  
- Identifying high-performing products and departments  
- Improving cost control and operational planning  
- Enabling data-driven workforce and manufacturing optimization  

---

## 📁 Repository Structure

📦 ManufacturerDashboard
┣ 📄 ManufacturingDataset1.xlsx
┣ 📄 ManufacturingDataset2.xlsx
┣ 📄 Manufacturing Efficiency & Workforce Performance.pbix
┣ 📄 README.md


---

## ▶️ How to Use

1. Download the `.pbix` file from this repository  
2. Open it using **Power BI Desktop**  
3. Use slicers to explore data by product, department, country, and time  
4. Analyze insights related to manufacturing efficiency and workforce performance  

---

## 🎓 Learning Outcomes

- Hands-on experience with Power BI dashboard development  
- Practical understanding of data modeling and DAX  
- Improved data visualization and storytelling skills  
- Exposure to manufacturing analytics and operational insights  

---

## 👤 Author

**Shivam Patidar**  
Aspiring Data Analyst | Power BI Enthusiast  


