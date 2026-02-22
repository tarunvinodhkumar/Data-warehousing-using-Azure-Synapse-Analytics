📊 Data Warehousing with Azure Synapse Analytics
📌 Project Name

Bootcamp Project 3 – Customer Transaction Data Warehouse

📖 Project Overview

A financial institution requires a modern cloud-based data warehouse solution to consolidate customer transaction data for business intelligence and reporting.

This project demonstrates an end-to-end implementation of a Data Warehouse using Azure Synapse Analytics, integrating raw data ingestion, transformation, SCD Type 1 implementation, SQL pool optimization techniques, and Power BI reporting.

🏗️ Architecture

Data Flow Architecture:

Raw CSV data → Bronze Layer (ADLS Gen2)

Dataflows → Transform & Clean

Delta Tables → Silver Layer

SCD Type 1 Implementation

Serverless SQL Views → Gold Layer

Dedicated SQL Pool → Optimized Warehouse Tables

Power BI → Reporting & Insights

🛠️ Tools & Technologies

Azure Synapse Analytics

Azure Data Lake Storage Gen2

Power BI

Delta Lake

Serverless SQL Pool

Dedicated SQL Pool

📂 Dataset

Dataset downloaded from:
https://www.modelingonlineauctions.com/datasets

The CSV files were directly uploaded into the Bronze container of ADLS Gen2.

🔄 Step-by-Step Implementation
1️⃣ Data Ingestion

Uploaded CSV datasets to Bronze container in ADLS Gen2

Used wildcard path in Synapse Dataflows to ingest multiple CSV files

Performed:

Null checks

Duplicate removal using Window functions

Data cleansing

2️⃣ Delta Conversion

Converted raw CSV files into Delta format

Stored transformed data in the Silver container

3️⃣ SCD Type 1 Implementation

Created SCD Type 1 logic using Dataflows

Used Dedicated SQL Pool table as source

Implemented overwrite logic (Type 1 behavior)

Stored final output as Delta table

To enable Managed Identity access:

CREATE USER tarunsynapse2 FROM EXTERNAL PROVIDER;
EXEC sp_addrolemember 'db_datareader', 'tarunsynapse2';
4️⃣ Serverless SQL Pool – Gold Layer Views

Created views on top of Delta tables using OPENROWSET.

Example:

CREATE VIEW gold_Swaroski AS
SELECT Seller, Bidder, Weight
FROM OPENROWSET(
    BULK 'https://<storage-account>.dfs.core.windows.net/silver/Swaroski_Delta/',
    FORMAT = 'DELTA'
) AS result;

These views were connected directly to Power BI for reporting.

🗄️ Dedicated SQL Pool Implementation

Created 3 tables with different distribution strategies:

🔹 1. REPLICATE Distribution (Small Dimension Table)
DISTRIBUTION = REPLICATE
CLUSTERED COLUMNSTORE INDEX

Best for:

Small dimension tables

Frequently joined tables

🔹 2. ROUND_ROBIN Distribution
DISTRIBUTION = ROUND_ROBIN
CLUSTERED COLUMNSTORE INDEX

Best for:

Staging tables

Even data distribution

🔹 3. HASH Distribution (Fact Table)
DISTRIBUTION = HASH(auctionid)
CLUSTERED COLUMNSTORE INDEX

Best for:

Large fact tables

Optimized joins

High performance queries

Primary Key & Foreign Key relationships were defined among dimension and fact tables.

📊 Power BI Reporting

Connected Serverless SQL Pool views to Power BI

Built interactive dashboards

Generated:

Seller Insights

Bidder Analysis

Auction Performance Metrics

🚀 Key Learnings

Implemented Medallion Architecture (Bronze → Silver → Gold)

Designed optimized distributed tables in Dedicated SQL Pool

Implemented SCD Type 1 logic

Built Delta-based lakehouse solution

Integrated Synapse with Power BI

Understood distribution strategies in MPP systems

📌 Project Highlights

✔ End-to-End Azure Data Engineering Project
✔ Real-world financial transaction modeling
✔ Delta Lake Implementation
✔ Serverless & Dedicated SQL Pool usage
✔ Performance optimization techniques
✔ Business Intelligence integration

📎 Future Improvements

Implement SCD Type 2

Add incremental loading

Implement partitioning strategy

Add CI/CD pipeline

Monitor with Azure Monitor & Log Analytics

👨‍💻 Author

Tarun Vinodh Kumar
Azure Data Engineer
Passionate about Data Engineering & Cloud Analytics
