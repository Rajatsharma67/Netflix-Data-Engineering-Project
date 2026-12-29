<p align="center">
  <img src="logo.png" alt="Netflix-inspired data engineering project logo" width="120" />
</p>

<h1 align="center">Netflix Data Engineering Project</h1>
<p align="center"><strong>Python ingestion · SQL Server · Content analytics</strong></p>
<p align="center">Explore an end-to-end workflow for loading Netflix titles, preparing relational data and answering content analytics questions.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas" />
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy" />
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
  <img src="https://img.shields.io/badge/T--SQL-333333?style=for-the-badge" alt="T-SQL" />
</p>
<p align="center">
  <a href="#overview">Overview</a> · <a href="#architecture">Architecture</a> · <a href="#project-files">Project files</a> · <a href="#getting-started">Getting started</a> · <a href="#analysis-questions">Analysis questions</a>
</p>

---

## Overview

This portfolio project uses the Netflix titles dataset to demonstrate CSV ingestion with pandas and SQLAlchemy, SQL Server table creation, and T-SQL preparation and analysis. The SQL examples explore content types, genres, countries, directors and movie duration.

## Architecture

<p align="center">
  <img src="architecture.svg" alt="Netflix CSV to pandas, SQLAlchemy and SQL Server raw table, followed by T-SQL preparation and analysis" width="100%" />
</p>

<details>
<summary>View the interactive data flow</summary>

```mermaid
flowchart LR
    A["netflix_titles.csv"] --> B["pandas DataFrame"]
    B --> C["SQLAlchemy load"]
    C --> D["SQL Server · netflix_raw"]
    D --> E["T-SQL preparation"]
    E --> F["Titles and genre tables"]
    F --> G["Analytical queries"]
    classDef source fill:#fce3e5,stroke:#c41e32,color:#5b1420
    classDef process fill:#e8e8ed,stroke:#696976,color:#202028
    class A source
    class B,C,D,E,F,G process
```

</details>

## Tech stack

| Technology | Role |
| :--- | :--- |
| Python | Run the ingestion script |
| pandas | Read and inspect the CSV |
| SQLAlchemy | Connect to SQL Server and write rows |
| SQL Server | Store raw and prepared tables |
| T-SQL | Cast dates, split genres, inspect duplicates and analyze content |

## Project files

```text
├── netflix_titles.csv          # Source dataset
├── netflix_data_extract.py     # CSV ingestion via pandas and SQLAlchemy
├── netflix_raw.sql             # SQL Server raw table DDL
├── netflix_data_analysis.sql   # Preparation and analytical SQL examples
├── 
│   ├── logo.svg
│   └── architecture.svg
└── README.md
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/Rajatsharma67/Netflix-Data-Engineering-Project.git
cd Netflix-Data-Engineering-Project
```

### 2. Install Python dependencies

```bash
python -m venv .venv
```

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

```bash
pip install pandas sqlalchemy pyodbc
```

### 3. Prepare SQL Server

1. Start a SQL Server instance and select a target database.
2. Install the Microsoft ODBC driver appropriate for your environment.
3. Run `netflix_raw.sql` in the target database to create the raw table.
4. Update the connection URL in `netflix_data_extract.py` to match your instance and driver. The checked-in script contains a machine-specific connection string. For pyodbc, use the `mssql+pyodbc` SQLAlchemy dialect and URL-encode connection parameters as needed.

Keep credentials outside source control. Ensure the Python connection points to the same database where you created the table.

### 4. Load and analyze

From the repository root, run the ingestion script.

```bash
python netflix_data_extract.py
```

The script appends to `netflix_raw`. Re-running it against an already loaded table can cause primary key conflicts. Decide how to handle existing rows before reloading.

Open `netflix_data_analysis.sql` in a SQL Server query editor and run the preparation and analysis sections as needed. Review date conversions and table creation first. Some analytical queries reference `netflix_directors` and `netflix_country`, which need to be prepared separately before those queries can run.

## Analysis questions

- Which directors have both movie and TV show credits?
- Which country has the most comedy movies in the dataset?
- Which director has the most movies added in each year?
- What is the average movie duration by genre?
- Which directors have worked on both comedy and horror movies?

## Contributing

Issues and pull requests are welcome. Improvements to repeatable loading, data validation and table preparation are especially useful.

---

<p align="center">Netflix-inspired content analytics · Data engineering portfolio project</p>
