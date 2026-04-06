# What is a Data Warehouse?

A **Data Warehouse (DW)** is defined as:

> A subject-oriented, integrated, time-variant, and non-volatile collection of data in support of management’s decision-making process.

## Key Characteristics

- **Subject-oriented**  
  Data is organized around key business subjects (e.g., sales, customers), rather than specific applications.

- **Integrated**  
  Data is collected and unified from multiple heterogeneous sources (databases, files, APIs), ensuring consistency in format and naming.

- **Time-variant**  
  Historical data is stored, enabling analysis over time (e.g., trends, changes, forecasting).

- **Non-volatile**  
  Data is stable: once loaded, it is not frequently updated or deleted, but mainly read and analyzed.

---

# Important Components

## ETL (Extract, Transform, Load)

ETL is the core process that moves and prepares data for the Data Warehouse:

- **Extract** → Retrieve data from source systems  
- **Transform** → Clean, standardize, and enrich the data  
- **Load** → Store the processed data into the Data Warehouse  

This process ensures that the Data Warehouse becomes a **single source of truth**.

---

## Data Movement Concept

Data originates from a **source system** and is moved to a **target system** (typically a database table in the Data Warehouse).

---

## Data Extraction

### Extraction Methods

- **Pull** → The system actively retrieves data from the source  
- **Push** → The source system sends data to the target  

### Extraction Types

- **Full extraction** → Entire dataset is extracted each time  
- **Incremental extraction** → Only new or changed data is extracted  

### Common Extraction Techniques

- Database querying (SQL)
- File parsing (CSV, JSON, etc.)
- API calls
- Event-based streaming (e.g., Kafka)
- Change Data Capture (CDC)
- Web scraping

---

# Project Approach

In this project, we use:

- **Pull-based extraction**
- **Full data extraction from files**
- **Batch processing**
- **Full load strategy using _Truncate & Insert_**
- **Transformations applied during processing**
- **SCD Type 1 (Slowly Changing Dimension Type 1)**  
  → Existing data is overwritten with new values (no history preserved)