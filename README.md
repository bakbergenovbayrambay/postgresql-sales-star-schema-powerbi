# 🗄️ PostgreSQL Multi-Dimensional Analytics (Power BI)

![Dashboard Preview](dashboard_preview.png.png)

## 📌 Project Overview
An interactive Business Intelligence solution integrating **PostgreSQL** relational database architecture with **Microsoft Power BI**. Core business dimension datasets were structured and linked inside PostgreSQL, connected directly to Power BI via the PostgreSQL database connector, and transformed into an analytical dashboard.

## 🏗️ Data Architecture & Relational Model
The data model connects core business dimension entities inside PostgreSQL to enable cross-entity filtering and structural analysis:
* `Dim_Branch` — Store locations, regional distribution, and branch attributes.
* `Dim_Channel` — Sales and distribution channels breakdown.
* `Dim_Customer` — Customer demographics, segmentation, and profile metrics.
* `Dim_Payment` — Payment methods and transaction categories.
* `Dim_Product` — Product catalog, categories, and pricing structure.

![Data Model](data_model.png.png)

## 🛠️ Technical Workflow & Skills Applied
* **Database Engineering (PostgreSQL):** Designed relational tables, established primary/foreign key constraints, and loaded structured dimension datasets into PostgreSQL.
* **ETL & Power BI Integration:** Connected Power BI Desktop directly to PostgreSQL (`Get Data -> PostgreSQL database`), validated entity relationships, and standardized data types.
* **DAX & Interactive Reporting:** Created calculated measures, dynamic KPI cards, and cross-filtering slicers across branches, customer segments, products, channels, and payment types.

## 📂 Repository Structure
* `Sales_StarSchema_Dashboard.pbix` — Power BI Desktop report connected to PostgreSQL.
* `Dim_*.csv` — Source dimension datasets loaded into PostgreSQL.
* `dashboard_preview.png.png` — Visual snapshot of the Power BI dashboard.
* `data_model.png.png` — Relational schema diagram in Power BI.
