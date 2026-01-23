# Azure Data Analytics Mini Project (Azure + Power BI)

This repository contains a beginner-friendly **Azure Data Analytics mini project** that demonstrates how raw data stored in Azure can be transformed into meaningful insights using **Power BI Online**.

The project is designed for **students and beginners** to understand the **end-to-end data analytics workflow** without heavy coding.

---

## 🚀 Project Overview

In this project, we:
- Store raw sales data in Azure
- Securely access data using SAS
- Build a semantic model in Power BI
- Create calculated measures using DAX
- Visualize insights using interactive charts
- Build a dashboard for decision-making

---

## 🧱 Architecture Flow

CSV Data
↓
Azure Storage Account
↓
Blob Container (via SAS Access)
↓
Power BI Semantic Model
↓
Reports & Visualizations
↓
Dashboard

---

## 🛠️ Tools & Technologies Used

- **Azure Resource Group** – Organizes all Azure resources
- **Azure Storage Account** – Stores raw CSV data
- **Azure Blob Container** – Holds datasets
- **SAS (Shared Access Signature)** – Secure, time-limited access
- **Power BI Service (Online)** – Data visualization platform
- **Semantic Model (Power BI Dataset)** – Data modeling layer
- **DAX (Data Analysis Expressions)** – Business calculations

---

## 📊 Dataset Description

The dataset represents **sales transaction data** with high variation to support multiple visualizations.

**Columns used:**
- OrderID
- OrderDate
- City
- Region
- Product
- Category
- Price
- Quantity
- CustomerType
- PaymentMode

The dataset contains **200+ rows** to simulate real-world data.

---

## 🧮 DAX Measure Used

### Revenue Calculation

Revenue is calculated dynamically using DAX:


Revenue =
SUMX(
    Query,
    Query[Price] * Query[Quantity]
)
Explanation:
Calculates revenue row-by-row
Aggregates total revenue automatically
Avoids modifying raw data

📈 Visualizations Created
Bar Chart – Product vs Quantity
Pie Chart – Category-wise Revenue
Line Chart – Revenue over Time
Map Chart – City-wise Revenue
Dashboard – Single-page business overview

🎯 Learning Outcomes
After completing this project, you will understand:
Basics of cloud-based data analytics
How Azure Storage integrates with Power BI
What a semantic model is
How DAX enables business metrics
How dashboards support decision-making

🧠 Real-World Use Case
This project simulates how:
E-commerce platforms analyze sales data
Businesses track revenue trends
Management monitors city-wise and category-wise performance

📌 Future Enhancements
Automate ingestion using Azure Synapse Pipelines
Query large datasets using Serverless SQL Pools
Perform transformations using Apache Spark
Add KPIs like Profit, Discounts, and Returns
Scale dataset to thousands or millions of rows
👤 Author
JIMMY :)
Azure Data Analytics | Power BI | Cloud Fundamentals


