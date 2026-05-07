# Hotel Booking Data Warehouse & Business Intelligence Project

## Overview
This project was developed for the IT3021 – Data Warehousing and Business Intelligence module.  
The project demonstrates the complete implementation of a Business Intelligence solution using a Hotel Booking dataset.

The solution includes:

- Data Warehouse Design
- ETL Development using SSIS
- SSAS Cube Implementation
- OLAP Operations
- Power BI Reporting & Dashboards

---

## Technologies Used

- Microsoft SQL Server
- SQL Server Integration Services (SSIS)
- SQL Server Analysis Services (SSAS)
- Power BI
- Microsoft Excel
- Visual Studio / SSDT

---

## Project Features

### Data Warehouse
- Star Schema Design
- Fact and Dimension Tables
- Surrogate Keys
- Referential Integrity
- Slowly Changing Dimensions

### ETL Process
- Data Extraction from Multiple Sources
- Data Transformation
- Data Cleaning & Standardization
- Fact and Dimension Loading

### SSAS Cube
- Cube Creation
- Measures & Calculated Measures
- Hierarchies
- Aggregations

### OLAP Operations
- Roll-Up
- Drill-Down
- Slice
- Dice
- Pivot

### Power BI Reports
- Market Distribution Matrix
- Interactive Dashboard
- Hierarchical Drill-Down
- Drill-Through Reports

---

## Data Sources

The project uses hotel booking datasets from:

- City Hotel Dataset
- Resort Hotel Dataset

The datasets were integrated and transformed into a centralized data warehouse.

---

## Data Warehouse Architecture

### Fact Table
- FactBooking

### Dimension Tables
- DimCustomer
- DimRoom
- DimDate
- DimMarketSegment
- DimBookingStatus
- DimHotel

---

## OLAP & Reporting

The SSAS Cube enables multidimensional analysis and supports business intelligence reporting using Power BI.

Implemented reports include:

1. Global Market Distribution Matrix
2. Interactive Segment & Capacity Dashboard
3. Hierarchical Market Category Drill-Down
4. Granular Booking Detail Drill-Through

---

## Project Objectives

- Demonstrate Data Warehouse implementation
- Perform ETL using SSIS
- Build SSAS Cubes for analytical processing
- Demonstrate OLAP operations
- Create interactive Power BI dashboards

---

## Repository Structure

```bash
├── Dataset/
├── SQL Scripts/
├── SSIS Packages/
├── SSAS Cube/
├── PowerBI Reports/
├── Screenshots/
├── Documentation/
└── README.md
