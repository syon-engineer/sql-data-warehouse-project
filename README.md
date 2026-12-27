# SQL Data Warehouse Project

## Project Overview
This project focuses on building a modern Data Warehouse using **Microsoft SQL Server**. It demonstrates the complete data warehousing process, including data extraction, transformation, loading (ETL), data modelling, and analytics.

The objective is to transform raw data from different sources into structured, reliable, and meaningful information that can support business intelligence and decision-making.

## Project Objectives
- Design and build a modern SQL-based Data Warehouse.
- Integrate data from multiple data sources.
- Perform ETL processes (Extract, Transform, Load).
- Clean and transform raw data.
- Implement data modelling techniques.
- Develop analytical queries to generate business insights.

## Data Architecture

This project follows the **Medallion Architecture** approach:

- **Bronze Layer:** Stores raw data collected from source systems.
- **Silver Layer:** Cleans, validates, and standardises the data.
- **Gold Layer:** Stores business-ready data for reporting and analytics.

## Technologies Used
- **Microsoft SQL Server** – Database management and data warehousing.
- **SQL** – Data extraction, transformation, and querying.
- **Git & GitHub** – Version control and project management.

## Repository Structure

```text
sql-data-warehouse-project/
│
├── dataset/
│   └── Raw datasets
│
├── docs/
│   └── Project documentation
│
├── scripts/
│   └── SQL scripts
│
├── README.md
└── LICENSE
```

## Project Workflow
1. Collect raw data from different source systems.
2. Load the data into the Bronze Layer.
3. Clean and transform the data in the Silver Layer.
4. Apply business rules and data modelling in the Gold Layer.
5. Perform analytical queries to generate business insights.

## Project Status
🚧 Currently in Development.

More features, SQL scripts, documentation, and analytical insights will be added as the project progresses.

## Author
**syon-engineer**

GitHub: https://github.com/syon-engineer

---

*This project is being developed as part of my Data Engineering learning journey.*
