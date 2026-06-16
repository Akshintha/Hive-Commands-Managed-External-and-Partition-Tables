
# Hive Commands: Managed, External, and Partition Tables

This repository demonstrates commonly used Hive commands for creating and working with Managed Tables, External Tables, and Partition Tables.

---

## Managed Table

A Managed Table is fully controlled by Hive. When the table is dropped, both the metadata and the data are deleted.

### Create Managed Table

```sql
CREATE TABLE employee (
    emp_id INT,
    emp_name STRING,
    department STRING
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ',';
```

### View Tables

```sql
SHOW TABLES;
```

### Describe Table

```sql
DESCRIBE employee;
```

### Drop Table

```sql
DROP TABLE employee;
```

---

## External Table

An External Table stores only metadata in Hive. The data files remain in HDFS even if the table is dropped.

### Create External Table

```sql
CREATE EXTERNAL TABLE employee_ext (
    emp_id INT,
    emp_name STRING,
    department STRING
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
LOCATION '/user/hive/external/employee';
```

### Drop External Table

```sql
DROP TABLE employee_ext;
```

**Note:** Dropping an external table removes only the metadata; the data remains in HDFS.

---

## Partition Table

Partitioning divides large tables into smaller parts based on a partition column, improving query performance.

### Create Partition Table

```sql
CREATE TABLE sales (
    order_id INT,
    customer_name STRING,
    amount DOUBLE
)
PARTITIONED BY (year INT)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ',';
```

### Add Partition

```sql
ALTER TABLE sales
ADD PARTITION (year=2024);
```

### Load Data into Partition

```sql
LOAD DATA INPATH '/user/test/sales_2024.csv'
INTO TABLE sales
PARTITION (year=2024);
```

### Query Partition Data

```sql
SELECT * FROM sales
WHERE year = 2024;
```

---

## Comparison

| Feature | Managed Table | External Table | Partition Table |
|-----------|---------------|----------------|------------------|
| Data managed by Hive | Yes | No | Yes |
| Metadata stored in Hive | Yes | Yes | Yes |
| Data deleted on DROP | Yes | No | Depends on table type |
| Primary Use | Internal Hive storage | Existing HDFS data | Faster querying |

---

## Key Takeaways

- **Managed Tables:** Hive manages both metadata and data.
- **External Tables:** Hive manages only metadata; data stays in HDFS.
- **Partition Tables:** Improve performance by reducing the amount of data scanned during queries.
