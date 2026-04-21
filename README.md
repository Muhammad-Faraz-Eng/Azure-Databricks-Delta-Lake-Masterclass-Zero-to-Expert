# Delta Lake Masterclass

This workspace contains a sequence of hands-on notebooks for learning Delta Lake concepts and common table operations in Spark or Databricks.

## Contents

- `codes/` - notebook-based lessons covering Delta Lake features and maintenance tasks.
- `data/shoppinginvoices/` - sample parquet data used by the notebooks.

## Notebook Index

1. `00 DML Operations On Delta Tables.ipynb` - insert, update, delete, and merge patterns.
2. `01 Time Travel & Versioning.ipynb` - query historical table versions and restore data.
3. `02 Schema Validation.ipynb` - enforce schema expectations and handle mismatches.
4. `03 Schema Evolution.ipynb` - evolve table structure over time.
5. `04 Parquet To Delta.ipynb` - convert existing parquet data into Delta format.
6. `05 Deletion Vectors.ipynb` - understand deletion vectors and how they affect table storage.
7. `06 Shallow & Deep Clones.ipynb` - create clones for development and recovery workflows.
8. `07 OPTIMIZE VACUUM.ipynb` - compact files and clean up old table data.
9. `08 ZORDER.ipynb` - improve data skipping with Z-order clustering.
10. `09 Liquid Clustering.ipynb` - explore modern clustering strategies in Delta Lake.

## Sample Data

The `data/shoppinginvoices/` folder contains three parquet partitions:

- `invoices_1_100.parquet`
- `invoices_101_200.parquet`
- `invoices_201_99457.parquet`

## Prerequisites

- A Spark environment with Delta Lake support.
- Access to the notebook runtime used by your course or lab environment.
- The sample data available at the paths referenced inside the notebooks.

## How To Use

1. Open the notebooks in `codes/` in order.
2. Run the cells against a Delta-capable Spark environment.
3. Use the sample parquet files in `data/shoppinginvoices/` when a notebook expects input data.

## Notes

- The notebooks are ordered from core table operations to more advanced Delta Lake features.
- If you are using Databricks, set the notebook cluster before running the exercises.