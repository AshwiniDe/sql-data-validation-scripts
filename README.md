# SQL Data Validation Scripts

A collection of SQL scripts for **data migration validation**, **data quality checks**, and **report testing** — based on real-world QA experience validating large-scale migrations to Google Cloud Platform (BigQuery).

> These scripts use generic, non-confidential patterns applicable to any data migration or ETL validation project.

---

## 📁 Project Structure

```
sql-data-validation-scripts/
├── 01_row_count_validation.sql
├── 02_null_check_validation.sql
├── 03_duplicate_check.sql
├── 04_data_type_validation.sql
├── 05_aggregation_comparison.sql
├── 06_referential_integrity_check.sql
├── 07_date_range_validation.sql
├── 08_report_kpi_validation.sql
└── README.md
```

---

## 📋 Scripts

### 01 — Row Count Validation
Verify that the migrated table has the same number of rows as the source.

```sql
-- Row count comparison between source and target
SELECT
  'source_table'  AS table_name,
  COUNT(*)        AS row_count
FROM source_schema.source_table

UNION ALL

SELECT
  'target_table'  AS table_name,
  COUNT(*)        AS row_count
FROM target_schema.target_table;

-- Pass condition: both counts must be equal
```

---

### 02 — Null Check Validation
Identify unexpected nulls in critical columns after migration.

```sql
SELECT
  COUNT(*)                                         AS total_rows,
  COUNTIF(customer_id   IS NULL)                   AS null_customer_id,
  COUNTIF(order_date    IS NULL)                   AS null_order_date,
  COUNTIF(product_code  IS NULL)                   AS null_product_code,
  COUNTIF(amount        IS NULL)                   AS null_amount
FROM target_schema.orders_table;

-- Pass condition: all null counts = 0 for NOT NULL columns
```

---

### 03 — Duplicate Check
Detect duplicate records on primary key columns.

```sql
SELECT
  customer_id,
  order_id,
  COUNT(*) AS duplicate_count
FROM target_schema.orders_table
GROUP BY customer_id, order_id
HAVING COUNT(*) > 1
ORDER BY duplicate_count DESC;

-- Pass condition: query returns 0 rows
```

---

### 04 — Data Type and Format Validation
Validate that values conform to expected formats.

```sql
-- Check date format consistency (YYYY-MM-DD)
SELECT
  order_date,
  COUNT(*) AS record_count
FROM target_schema.orders_table
WHERE REGEXP_CONTAINS(CAST(order_date AS STRING), r'^\d{4}-\d{2}-\d{2}$') = FALSE
GROUP BY order_date;

-- Check email format
SELECT
  customer_email
FROM target_schema.customers
WHERE REGEXP_CONTAINS(customer_email, r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$') = FALSE;
```

---

### 05 — Aggregation Comparison
Compare SUM/AVG/COUNT aggregations between source and target.

```sql
-- Source aggregations
SELECT
  'source' AS env,
  SUM(revenue)    AS total_revenue,
  AVG(revenue)    AS avg_revenue,
  COUNT(order_id) AS total_orders
FROM source_schema.sales_table

UNION ALL

-- Target aggregations
SELECT
  'target' AS env,
  SUM(revenue)    AS total_revenue,
  AVG(revenue)    AS avg_revenue,
  COUNT(order_id) AS total_orders
FROM target_schema.sales_table;

-- Pass condition: values match within acceptable tolerance (e.g. 0.01%)
```

---

### 06 — Referential Integrity Check
Ensure foreign key relationships are preserved after migration.

```sql
-- Find orders with no matching customer record
SELECT
  o.order_id,
  o.customer_id
FROM target_schema.orders_table o
LEFT JOIN target_schema.customers c
  ON o.customer_id = c.customer_id
WHERE c.customer_id IS NULL;

-- Pass condition: query returns 0 rows
```

---

### 07 — Date Range Validation
Confirm migrated data falls within expected date boundaries.

```sql
SELECT
  MIN(order_date) AS earliest_date,
  MAX(order_date) AS latest_date,
  COUNTIF(order_date < '2015-01-01') AS records_before_range,
  COUNTIF(order_date > CURRENT_DATE()) AS records_after_today
FROM target_schema.orders_table;

-- Pass condition: min/max match source; out-of-range counts = 0
```

---

### 08 — Report KPI Validation
Side-by-side comparison of KPIs between legacy report output and migrated data.
Mirrors the Cognos → Tableau validation approach.

```sql
-- Compare monthly revenue KPI: legacy vs migrated
WITH legacy_kpi AS (
  SELECT
    FORMAT_DATE('%Y-%m', report_date) AS month,
    SUM(revenue)                       AS total_revenue
  FROM legacy_schema.monthly_report
  GROUP BY month
),
migrated_kpi AS (
  SELECT
    FORMAT_DATE('%Y-%m', order_date) AS month,
    SUM(revenue)                      AS total_revenue
  FROM target_schema.orders_table
  GROUP BY month
)
SELECT
  l.month,
  l.total_revenue                                  AS legacy_revenue,
  m.total_revenue                                  AS migrated_revenue,
  ABS(l.total_revenue - m.total_revenue)           AS variance,
  ROUND(
    ABS(l.total_revenue - m.total_revenue)
    / NULLIF(l.total_revenue, 0) * 100, 2
  )                                                AS variance_pct
FROM legacy_kpi l
JOIN migrated_kpi m USING (month)
ORDER BY l.month;

-- Pass condition: variance_pct < 0.01 for all months
```

---

## ✅ Validation Checklist

| Check | Script | Pass Condition |
|---|---|---|
| Row counts match | 01 | Source = Target count |
| No unexpected nulls | 02 | All null counts = 0 |
| No duplicates on PK | 03 | 0 rows returned |
| Correct data formats | 04 | 0 invalid format rows |
| Aggregations match | 05 | Variance < 0.01% |
| Referential integrity | 06 | 0 orphan records |
| Date ranges valid | 07 | Min/Max within bounds |
| KPIs match legacy | 08 | Variance < 0.01% |

---

## 💡 Use Cases

- ETL pipeline validation
- Data warehouse migration QA (e.g. on-premise → BigQuery/GCP)
- BI report testing (Cognos → Tableau, SSRS → Power BI)
- Ongoing data quality monitoring

---

## 👩‍💻 Author

**Ashwini Deshpande** — ISTQB Certified QA Engineer  
[LinkedIn](https://www.linkedin.com/in/dashwini) 
