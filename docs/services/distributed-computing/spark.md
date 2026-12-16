# Apache Spark

<img src="../../assets/spark-logo.svg" alt="Apache Spark" style="height: 50px; margin-bottom: 15px;">

Apache Spark is a unified analytics engine for large-scale data processing. At PIC, Spark can be used through JupyterHub or HTCondor.

## Overview

Spark provides:

- **Speed** - In-memory computing for fast data processing
- **SQL** - Structured data processing with Spark SQL
- **Streaming** - Process real-time data streams
- **ML** - Machine learning library (MLlib)
- **Graph** - Graph processing (GraphX)

## Getting Started

### SparkSession

The entry point for all Spark functionality:

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("MyApplication") \
    .getOrCreate()

# Your Spark code here

spark.stop()
```

### Basic DataFrame Operations

```python
# Read data
df = spark.read.csv("data.csv", header=True, inferSchema=True)
df = spark.read.parquet("data.parquet")

# Operations
df.select("col1", "col2").show()
df.filter(df["value"] > 100).show()
df.groupBy("category").count().show()

# Write data
df.write.parquet("output/")
```

## Spark on JupyterHub

### Starting a Spark Session

In JupyterHub, configure Spark for local execution:

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("JupyterNotebook") \
    .config("spark.driver.memory", "4g") \
    .config("spark.executor.memory", "4g") \
    .getOrCreate()
```

### Configuration

Adjust resources based on your JupyterHub allocation:

```python
spark = SparkSession.builder \
    .appName("Analysis") \
    .config("spark.driver.memory", "8g") \
    .config("spark.executor.memory", "8g") \
    .config("spark.driver.maxResultSize", "2g") \
    .getOrCreate()
```

## Spark on HTCondor

### Submit File

```
# spark_job.sub
executable = run_spark.sh
output = spark.$(ClusterId).out
error = spark.$(ClusterId).err
log = spark.log

request_cpus = 8
request_memory = 32 GB
request_disk = 50 GB

+flavour = "medium"

queue
```

### Runner Script

```bash
#!/bin/bash
# run_spark.sh

# Set up environment
export SPARK_HOME=/path/to/spark
export PATH=$SPARK_HOME/bin:$PATH

# Run Spark application
spark-submit \
    --master local[*] \
    --driver-memory 8g \
    --executor-memory 8g \
    my_spark_app.py
```

### Spark Application

```python
# my_spark_app.py
from pyspark.sql import SparkSession

def main():
    spark = SparkSession.builder \
        .appName("BatchJob") \
        .getOrCreate()

    # Read data
    df = spark.read.parquet("/path/to/input/")

    # Process
    result = df.groupBy("category").agg(
        {"value": "sum", "count": "mean"}
    )

    # Write output
    result.write.parquet("/path/to/output/")

    spark.stop()

if __name__ == "__main__":
    main()
```

## Spark SQL

### SQL Queries

```python
# Register DataFrame as temp view
df.createOrReplaceTempView("my_table")

# Run SQL queries
result = spark.sql("""
    SELECT category,
           COUNT(*) as count,
           AVG(value) as avg_value
    FROM my_table
    GROUP BY category
    ORDER BY count DESC
""")

result.show()
```

### Reading SQL Tables

```python
# Read from JDBC
df = spark.read.format("jdbc") \
    .option("url", "jdbc:postgresql://host:5432/db") \
    .option("dbtable", "table_name") \
    .option("user", "username") \
    .option("password", "password") \
    .load()
```

## DataFrame Operations

### Common Transformations

```python
from pyspark.sql.functions import col, sum, avg, count, when

# Select and filter
df.select("col1", "col2").filter(col("value") > 10)

# Add columns
df.withColumn("new_col", col("value") * 2)

# Conditional logic
df.withColumn("category",
    when(col("value") > 100, "high")
    .when(col("value") > 50, "medium")
    .otherwise("low"))

# Aggregations
df.groupBy("category").agg(
    count("*").alias("total"),
    avg("value").alias("avg_value"),
    sum("value").alias("sum_value")
)

# Joins
df1.join(df2, df1["id"] == df2["id"], "left")
```

### Window Functions

```python
from pyspark.sql.window import Window
from pyspark.sql.functions import row_number, rank, lag

window = Window.partitionBy("category").orderBy("date")

df.withColumn("row_num", row_number().over(window)) \
  .withColumn("rank", rank().over(window)) \
  .withColumn("prev_value", lag("value", 1).over(window))
```

## Machine Learning with MLlib

### Pipeline Example

```python
from pyspark.ml import Pipeline
from pyspark.ml.feature import VectorAssembler, StandardScaler
from pyspark.ml.classification import LogisticRegression

# Prepare features
assembler = VectorAssembler(
    inputCols=["feature1", "feature2", "feature3"],
    outputCol="features"
)

scaler = StandardScaler(
    inputCol="features",
    outputCol="scaled_features"
)

lr = LogisticRegression(
    featuresCol="scaled_features",
    labelCol="label"
)

# Create pipeline
pipeline = Pipeline(stages=[assembler, scaler, lr])

# Train
model = pipeline.fit(train_df)

# Predict
predictions = model.transform(test_df)
```

## Performance Optimization

### Partitioning

```python
# Check partitions
df.rdd.getNumPartitions()

# Repartition
df = df.repartition(100)
df = df.repartition("category")  # By column

# Coalesce (reduce partitions)
df = df.coalesce(10)
```

### Caching

```python
# Cache in memory
df.cache()

# Persist with storage level
from pyspark import StorageLevel
df.persist(StorageLevel.MEMORY_AND_DISK)

# Unpersist when done
df.unpersist()
```

### Broadcast Joins

```python
from pyspark.sql.functions import broadcast

# Small table should be broadcast
result = large_df.join(broadcast(small_df), "key")
```

## Best Practices

### Memory Configuration

```python
spark = SparkSession.builder \
    .config("spark.driver.memory", "8g") \
    .config("spark.executor.memory", "8g") \
    .config("spark.memory.fraction", "0.8") \
    .config("spark.memory.storageFraction", "0.3") \
    .getOrCreate()
```

### Avoid Common Issues

```python
# Bad: Collect large datasets
all_data = df.collect()  # OutOfMemory risk

# Good: Work with distributed operations
result = df.groupBy("key").count()

# Bad: Many small files
df.write.parquet("output/")  # Creates many files

# Good: Coalesce before writing
df.coalesce(10).write.parquet("output/")
```

### File Formats

| Format | Use Case |
|--------|----------|
| Parquet | General purpose, columnar |
| ORC | Hive-optimized columnar |
| JSON | Schema flexibility |
| CSV | Compatibility |

```python
# Parquet is recommended
df.write.parquet("data.parquet")
df = spark.read.parquet("data.parquet")
```

## Troubleshooting

### Out of Memory

- Increase driver/executor memory
- Reduce data size with filters early
- Use disk-based persistence
- Repartition to distribute data

### Slow Jobs

- Check partition sizes (aim for 128MB-256MB)
- Avoid shuffles when possible
- Use broadcast for small tables
- Cache intermediate results

### Debugging

```python
# View execution plan
df.explain(True)

# View physical plan
df.explain("formatted")
```

## Resources

- [Spark Documentation](https://spark.apache.org/docs/latest/)
- [PySpark API](https://spark.apache.org/docs/latest/api/python/)

## Related Documentation

- [Dask](dask.md) - Python alternative for data processing
- [HTCondor](htcondor.md) - Running Spark batch jobs
- [JupyterHub](../user-interfaces/jupyterhub.md) - Interactive Spark
