# Modeling Time Series Data: Indexing and Partitioning in PostgreSQL

## About the Project
This project explores how to organize and query time series data efficiently in PostgreSQL. Using two datasets—location temperature logs (`location_temp`) and server resource metrics (`utilization`)—the scripts test when database indexes improve query speed, how column order in composite indexes affects execution plans, and how table partitioning reduces query costs.

## Tools Used
* PostgreSQL
* pgAdmin
* `EXPLAIN` and `EXPLAIN ANALYZE` query planner tools

## Files in this Repository
* `01.Modeling Time Series Data - Indexing_script.txt` - Loads location temperature records and tests single-column and composite indexes across broad and narrow time windows.
* `02.01.Modeling Time Series Data - Partitioning Data_script.txt` - Builds a range-partitioned version of the temperature table (`location_temp_p`) split into 12 two-hour buckets across the day (`event_hour`), with local indexes on each partition.
* `02.02.Modeling Time Series Data - Querying Partitioned Table_script.txt` - Compares query planner cost estimates between the original table and the partitioned table when filtering by timestamp versus partition key.
* `02.03.Modeling Time Series Data - Indexing - Utilization dataset_script.txt` - Loads server CPU and memory utilization logs and tests how column order in multi-column indexes impacts index usage.

## Key Findings
* **Index Selectivity Matters:** Indexes speed up queries when filtering for a narrow subset of rows (such as a specific `location_id` or a 20-minute window). When querying across a full day or all locations, PostgreSQL skips the index in favor of a sequential scan.
* **Partitioning Lowers Query Cost When Aligned with Filters:** Querying the partitioned temperature table using the `event_hour` partition key (`WHERE event_hour BETWEEN 0 AND 4`) cut the estimated query cost from 34,090.84 down to 14,449.74. Filtering only by `event_time` did not trigger partition pruning.
* **Composite Index Column Order Is Critical:** On the server utilization table, indexing `(event_time, server_id)` allowed PostgreSQL to use the index when filtering by `event_time`. Reversing the column order to `(server_id, event_time)` caused the planner to ignore the index completely for time-range queries.

## How to Run
1. Install PostgreSQL and pgAdmin, and create a schema named `time_series`.
2. Place `location_temp.txt` and `utilization.txt` in your local directory and update the `COPY` file paths if needed.
3. Run the scripts in order (`01` through `02.03`) in pgAdmin to compare the `EXPLAIN` execution plans and query costs.
