# EMR-Azure-data-factory

ADF pipelines for transferring EMR data from SQL to Blob storage and archiving files

---

## Overview

This repository contains Azure Data Factory (ADF) pipelines for processing and managing EMR (Electronic Medical Records) data. The project includes multiple pipelines to handle different data workflows:

1. **CSV to SQL Tables**  
   Transfers EMR data from CSV files into SQL databases using parameterized pipelines for flexible ingestion.

2. **EMR Table to Blob Storage**  
   Copies data from EMR tables in multiple databases to Azure Blob container in Parquet format. The pipeline uses a configurable mapping table (`EMR_Table_Mapping`) to dynamically select source tables and destination paths, supporting scalable and maintainable data movement.

3. **Archiving Older Files**  
   Automates archiving of older CSV and processed files in Blob Storage. The pipeline identifies files based on configurable retention policies and moves them to designated archive folders, optimizing storage and compliance.

---

## Solution Details

- **Parameterization**: Pipelines are designed with parameters for source/destination, file types, and retention periods, enabling easy customization for different EMR systems.
- **Dynamic Mapping**: The mapping table allows administrators to add or update source tables and destinations without modifying pipeline logic.
- **Error Handling & Logging**: Each pipeline includes robust error handling and logging activities to ensure traceability and reliability.
- **Data Formats**: Supports CSV ingestion and Parquet export for efficient analytics and storage.
- **Archival Strategy**: Implements automated archival based on file age, with configurable thresholds for different file types.

---

## Architecture

The solution leverages Azure Data Factory for orchestrating data workflows, integrating with SQL databases and Azure Blob Storage.

![ADF EMR Data Flow](docs/Architecture.png)

---

## Pipeline Visuals

**EMR data to Azure Container:**

![Pipeline_part1](docs/Pipeline_part1.png)

![Pipeline_part2](docs/Pipeline_part2.png)

---

## Folder Structure

- `/pipelines` – Contains ADF pipeline JSON definitions.
- `/datasets` – Dataset configurations for SQL and Blob sources/destinations.
- `/linkedServices` – Linked service definitions for SQL and Blob connections.
- `/docs` – Architecture and pipeline diagrams.

---

## License

This project is licensed under the MIT License.

