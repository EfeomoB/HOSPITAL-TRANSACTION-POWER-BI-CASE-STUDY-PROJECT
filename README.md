<img width="1024" height="1024" alt="Generated Image October 18, 2025 - 6_59PM" src="https://github.com/user-attachments/assets/7bcd9d9f-03c7-498e-86b3-7aceace8989c" />

# 🏥 Hospital Transaction Power BI Dashboard

![Power BI](https://img.shields.io/badge/PowerBI-Dashboard-blue?logo=power-bi)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Data Analysis](https://img.shields.io/badge/Domain-Healthcare%20Finance-orange)

## 📊 Project Overview

This project focuses on developing an **interactive Power BI dashboard** for **City Hospital**, designed to provide a **centralized view of financial and operational performance**.  

City Hospital, a respected healthcare institution, faced challenges in making **data-driven decisions** due to the lack of unified reporting and visibility across financial and clinical operations.

As the **Data Analyst**, my mission was to build a Power BI dashboard that helps management:
- Track financial KPIs (Revenue, Expenses, Profit, Profit Margin)
- Analyze trends over time
- Identify top-performing specialties, doctors, and patients
- Optimize resource allocation and operational efficiency

---

## 🧩 Problem Statement

> City Hospital lacked a centralized view of its financial performance, making it difficult to identify trends, optimize resource allocation, and make data-driven decisions.

**Goal:** Transform raw hospital transaction data into insightful, actionable dashboards for strategic decision-making.

---

## 🧠 Steps Taken

### 1. Data Modeling
- Established relationships between fact and dimension tables.
- Designed a **logical data model** for efficient querying and reporting.

### 2. Data Cleaning & Integration
- Identified and corrected missing, duplicate, and inconsistent values.
- Used Power Query to detect and handle null values.
- Ensured all datasets were accurate and standardized before modeling.

### 3. DAX Calculations
- Created calculated measures for:
  - Total Revenue  
  - Total Expenses  
  - Total Profit  
  - Profit Margin (%)  
  - Revenue per Procedure, Specialty, and Doctor

### 4. Dashboard Building
- Developed **two interactive dashboards** focusing on:
  1. **Financial Performance**
  2. **Operational Analysis**

---

## 📚 Data Dictionary

| Field Name | Description |
|-------------|-------------|
| **TransactionID** | Unique identifier for each hospital transaction |
| **Date** | Date of transaction |
| **RevenueAmount** | Revenue generated from the transaction |
| **ExpensesAmount** | Expense incurred for the transaction |
| **Doctor_FirstName / Doctor_LastName** | Name of the attending doctor |
| **Doctor_Gender** | Gender of the doctor |
| **Specialty** | Doctor’s area of medical expertise |
| **PatientID** | Unique identifier for the patient |
| **Patients_FirstName / LastName / Gender** | Patient details |
| **ProcedureName** | Name of medical procedure performed |
| **Category** | Category of the procedure (e.g., Surgery, Radiology) |
| **LocationID / City / State / Country / PostalCode** | Location information for the hospital |

---

## 📈 Key Performance Indicators (KPIs)

- 💰 **Total Revenue, Expenses & Profit**
- 📊 **Profit Margin (%)**
- 🧑‍⚕️ **Total Number of Doctors**
- 🧍‍♀️ **Total Number of Patients**
- ⚕️ **Revenue by Specialty**
- 💼 **Revenue by Procedure Category**
- 📆 **Revenue Trends Over Time**

---

## 📉 Dashboard Insights

### **Dashboard 1 – Financial Performance**
- Revenue trends over time  
- Top performing specialties  
- Profit margin breakdown by procedure  
- Revenue and expenses by category  

### **Dashboard 2 – Operational Analysis**
- Top revenue-generating doctors  
- Top 5 patients by revenue impact  
- Doctor and patient distribution by specialty  
- Gender distribution of doctors and patients  
- Trends in patient visits over time  

---

## 🧩 Null Value Handling

In Power Query:
1. Navigate to **View > Column Quality**
2. Use the **Valid / Error / Empty** indicators to locate null values
3. Filter or replace nulls to ensure data integrity before modeling

---

## 🖥️ Technologies Used

- **Microsoft Power BI**
- **Power Query**
- **DAX (Data Analysis Expressions)**
- **Data Modeling**
- **Healthcare Financial Data**

---

## 🏆 Outcomes & Recommendations

✅ Delivered an automated, interactive Power BI dashboard  
✅ Improved visibility into financial and operational metrics  
✅ Enabled City Hospital’s management to:
- Identify high-performing specialties  
- Optimize doctor allocations  
- Improve cost efficiency through profit tracking
  
## Performance and Revenue Dashboard

<img width="1738" height="881" alt="Revenue for Hospital Transaction" src="https://github.com/user-attachments/assets/785bb898-40a2-498f-b92f-30d57d045df1" />
<img width="1708" height="877" alt="Performance for hospital transaction" src="https://github.com/user-attachments/assets/75acecf9-fedd-4b70-9e72-6127de03608b" />
