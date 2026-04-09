# 📊 PlatinumRx Data Analyst Assignment

## 📌 Overview

This project demonstrates core data analysis skills across SQL, Excel, and Python as part of the PlatinumRx Data Analyst assessment.

The assignment focuses on:

* Database querying and analysis (SQL)
* Data manipulation and reporting (Excel)
* Basic scripting and logic implementation (Python)

---

## 🧰 Tools & Technologies

* SQL (MySQL / PostgreSQL)
* Microsoft Excel / Google Sheets
* Python (3.x)
* VS Code / Any SQL IDE

---

## 📂 Project Structure

```
Data_Analyst_Assignment/
│
├── SQL/
│   ├── 01_Hotel_Schema_Setup.sql
│   ├── 02_Hotel_Queries.sql
│   ├── 03_Clinic_Schema_Setup.sql
│   └── 04_Clinic_Queries.sql
│
├── Spreadsheets/
│   └── Ticket_Analysis.xlsx
│
├── Python/
│   ├── 01_Time_Converter.py
│   └── 02_Remove_Duplicates.py
│
└── README.md
```

---

## 🏨 SQL Analysis

### Hotel Management System

* Retrieved last booked room per user using window functions
* Calculated booking-level billing using joins and aggregations
* Filtered high-value bills using HAVING clause
* Identified most and least ordered items monthly
* Extracted second highest bill per month using ranking

### Clinic Management System

* Computed revenue by sales channel
* Identified top 10 customers by revenue contribution
* Calculated monthly profit/loss (Revenue - Expenses)
* Found most profitable clinic per city
* Determined second least profitable clinic per state

---

## 📊 Excel Analysis

### Data Mapping

* Used `XLOOKUP` / `VLOOKUP` to map ticket creation time into feedbacks dataset using `cms_id`

### Time-Based Analysis

* Created helper columns:

  * Same Day flag
  * Same Hour flag
* Used `INT()` and `HOUR()` functions for accurate comparison

### Aggregation

* Used Pivot Tables / COUNTIFS to generate outlet-wise ticket counts
* Identified operational efficiency trends

---

## 🐍 Python Scripts

### 1. Time Converter

* Converts minutes into readable format (hours + minutes)

### 2. Remove Duplicates

* Removes duplicate characters from a string using loops

---

## 📊 Key Concepts Used

* SQL Joins & Aggregations
* Window Functions (ROW_NUMBER, RANK)
* Excel Lookup Functions
* Conditional Logic in Excel
* Basic Python Loops & String Handling

---

## 📌 Assumptions

* Analysis performed for the year 2021 where applicable
* Missing expense values treated as zero
* Exact match used in lookup operations
* Time comparisons based on system datetime format

---


## 🚀 How to Run

### SQL

* Run schema setup scripts first
* Execute query files in order

### Excel

* Open `Ticket_Analysis.xlsx`
* Review formulas and pivot tables

### Python

```bash
python 01_Time_Converter.py
python 02_Remove_Duplicates.py
```

---

## 👨‍💻 Author

**Rishikesh Esargundi**

---

## ⭐ Notes

This project is designed to demonstrate practical data analysis skills including querying, data transformation, and business insight generation.
