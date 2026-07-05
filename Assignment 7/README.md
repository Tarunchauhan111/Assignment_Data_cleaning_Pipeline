# Delta Lake MERGE Implementation

## Project Overview
This project demonstrates how to use **Delta Lake** with **Apache Spark** to perform data cleaning, create Delta tables, and merge incremental data into a master dataset using the `MERGE` operation.

The project uses the **Superstore** dataset and performs ETL operations before updating the master table with new records.

---

## Technologies Used

- Apache Spark (PySpark)
- Delta Lake
- Databricks
- CSV Files

---

## Dataset

### Input Files
- `Superstore.csv` (Master Dataset)
- `superstore_incremental.csv` (Incremental Dataset)

---

## Steps Performed

### 1. Import Required Library
- Import Delta Lake library.

### 2. Read Master CSV
- Load the Superstore dataset.
- Infer schema automatically.

### 3. Rename Columns
- Replace spaces in column names with underscores (`_`) for Delta compatibility.

### 4. Data Cleaning
- Remove null values.
- Remove duplicate rows.
- Remove duplicate records based on:
  - `Order_ID`
  - `Product_ID`

### 5. Data Validation
- Count rows.
- Count columns.
- Display schema.
- Verify duplicate records.

### 6. Create Delta Table
- Save the cleaned master dataset as:
  ```
  superstore_master
  ```

### 7. Read Incremental Dataset
- Load incremental CSV data.
- Apply the same cleaning process.

### 8. Create Incremental Delta Table
- Save as:
  ```
  superstore_incremental_table
  ```

### 9. Merge Data
Merge the incremental table into the master table using:

- Match Condition:
  - `Order_ID`
  - `Product_ID`

Operations performed:
- Update existing records.
- Insert new records.

### 10. Verify Results
- Display merged data.
- Count final records.
- Check duplicate records after merge.

---

## Merge Logic

```python
main.Order_ID = inc.Order_ID
AND
main.Product_ID = inc.Product_ID
```

If a matching record exists:
- Update all columns.

If no matching record exists:
- Insert the new record.

---

## Output

The project produces:

- Clean master Delta table
- Clean incremental Delta table
- Successfully merged master table
- Duplicate-free final dataset

---

## Project Workflow

```
Superstore.csv
        │
        ▼
Data Cleaning
        │
        ▼
Create Master Delta Table
        │
        ▼
Read Incremental CSV
        │
        ▼
Data Cleaning
        │
        ▼
Create Incremental Delta Table
        │
        ▼
Delta MERGE
        │
        ▼
Updated Master Delta Table
```

---

## Learning Outcomes

- Reading CSV files using PySpark
- Data cleaning with Spark
- Handling duplicate records
- Creating Delta Tables
- Using Delta Lake MERGE operation
- Implementing incremental data loading
- Verifying data integrity after merge

---

## Folder Structure

```text
Assignment 7/
│
├── data7/
│   ├── Superstore.csv
│   └── superstore_incremental.csv
│
├── notebooks7/
│   └── delta_scd_assignment.ipynb
│
├── screenshots7/
│   └── Output of Assignment 7.pdf
│
└── README.md
```

---

## Conclusion

This assignment shows how Delta Lake makes incremental data processing easier by using the MERGE operation to handle updates and new records efficiently. Instead of processing the entire dataset every time, it only processes newly added or changed data, which helps make ETL pipelines faster, more efficient, and easier to scale.