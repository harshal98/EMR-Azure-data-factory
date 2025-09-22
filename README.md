# EMR-Azure-data-factory
ADF pipelines for transferring EMR data from SQL to Blob storage and archiving files

This repository contains Azure Data Factory (ADF) pipelines for processing and managing EMR data. The project includes multiple pipelines to handle different data workflows:

1. **CSV to SQL Tables**: Transfers EMR data from CSV files into SQL databases.
2. **EMR Table to Blob Storage**: Copies data from EMR tables in multiple databases to Azure Blob container in Parquet format using a configurable table for dynamic source and destination mapping.
3. **Archiving Older Files**: Automates archiving of older CSV and processed files in Blob Storage.

Architechture:
![ADF EMR Data Flow](docs/Architecture.png)

EMR data to Azure Container:
![Pipeline_part1](docs/Pipeline_part1.png)

![Pipeline_part2](docs/Pipeline_part2.png)