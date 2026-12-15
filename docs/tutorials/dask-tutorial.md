# Tutorial: Parallel Computing with Dask

Learn to scale your Python data processing with Dask at PIC.

**Level**: Intermediate
**Time**: 60 minutes

## Learning Objectives

By the end of this tutorial, you will be able to:

- Understand when and why to use Dask
- Create Dask arrays and DataFrames
- Use Dask for parallel computation
- Monitor Dask execution with dashboards
- Run Dask jobs in HTCondor

## Prerequisites

- Completed JupyterHub tutorial
- Familiarity with NumPy and Pandas
- Python programming experience

## Part 1: Introduction to Dask

### Why Dask?

Dask is useful when:

- Data doesn't fit in memory
- Computation takes too long on one core
- You want to parallelize existing NumPy/Pandas code
- You need lazy evaluation

### Key Concepts

| Concept | Description |
|---------|-------------|
| **Lazy evaluation** | Operations build a task graph, computed on `.compute()` |
| **Chunking** | Data is split into smaller pieces |
| **Task graph** | Directed acyclic graph of operations |
| **Scheduler** | Coordinates task execution |

### Setup

Start JupyterHub with:
- 4+ CPUs
- 8+ GB Memory

Create a notebook and install Dask:

```python
# Already available in many environments
import dask
import dask.array as da
import dask.dataframe as dd
from dask.distributed import Client, LocalCluster

print(f"Dask version: {dask.__version__}")
```

## Part 2: Dask Arrays

### Creating Dask Arrays

```python
import numpy as np
import dask.array as da

# Create a large array (would use 80GB as NumPy!)
# With Dask, it's just a task graph
x = da.random.random((100000, 1000), chunks=(10000, 1000))

print(f"Array shape: {x.shape}")
print(f"Chunk shape: {x.chunksize}")
print(f"Type: {type(x)}")
print(f"Would use: {x.nbytes / 1e9:.2f} GB")
```

### Lazy Operations

```python
# Operations are lazy - no computation yet
y = x + x.T[:x.shape[0], :x.shape[1]]  # Adjust for shape
z = y.mean(axis=1)

# View the task graph
print(f"Number of tasks: {len(z.__dask_graph__())}")

# Visualize (optional)
# z.visualize()
```

### Computing Results

```python
%%time
# Now actually compute
result = z.compute()

print(f"Result shape: {result.shape}")
print(f"First 5 values: {result[:5]}")
```

### Comparison with NumPy

```python
# Small array - compare directly
import numpy as np

# NumPy version
np_arr = np.random.random((5000, 5000))

%%time
np_result = np_arr.mean(axis=1)
print(f"NumPy time for {np_arr.shape}")

# Dask version
da_arr = da.from_array(np_arr, chunks=(1000, 1000))

%%time
da_result = da_arr.mean(axis=1).compute()
print(f"Dask time for {da_arr.shape}")
```

## Part 3: Dask DataFrames

### Creating Dask DataFrames

```python
import pandas as pd
import dask.dataframe as dd

# Create sample data files
for i in range(5):
    df = pd.DataFrame({
        'id': range(i*10000, (i+1)*10000),
        'value': np.random.randn(10000),
        'category': np.random.choice(['A', 'B', 'C'], 10000)
    })
    df.to_csv(f'sample_data_{i}.csv', index=False)

print("Created 5 sample data files")
```

### Reading Data

```python
# Read all CSV files
ddf = dd.read_csv('sample_data_*.csv')

print(f"Columns: {ddf.columns.tolist()}")
print(f"Number of partitions: {ddf.npartitions}")
print(f"Type: {type(ddf)}")
```

### DataFrame Operations

```python
# Operations are lazy
result = (ddf
    .groupby('category')
    .agg({'value': ['mean', 'std', 'count']})
)

# View structure (no computation)
print(result)
```

```python
%%time
# Compute
computed = result.compute()
print(computed)
```

### More Complex Operations

```python
# Filter, transform, aggregate
result = (ddf
    [ddf['value'] > 0]  # Filter
    .assign(value_squared=lambda x: x['value'] ** 2)  # Transform
    .groupby('category')
    .agg({
        'value': 'mean',
        'value_squared': 'sum',
        'id': 'count'
    })
)

%%time
print(result.compute())
```

## Part 4: Distributed Computing

### Setting Up a Local Cluster

```python
from dask.distributed import Client, LocalCluster

# Create a cluster with available resources
cluster = LocalCluster(
    n_workers=4,
    threads_per_worker=1,
    memory_limit='2GB'
)

client = Client(cluster)
print(client)
print(f"Dashboard: {client.dashboard_link}")
```

### Using the Dashboard

Open the dashboard link in a new tab. You'll see:

- **Status** - Cluster overview
- **Tasks** - Real-time task execution
- **Workers** - Worker status and memory
- **Graph** - Task graph visualization

### Running Computations

```python
# Large computation
x = da.random.random((50000, 1000), chunks=(5000, 1000))
y = x @ x.T  # Matrix multiplication

%%time
# Watch the dashboard during computation
z = y.mean().compute()
print(f"Result: {z}")
```

### Cleanup

```python
client.close()
cluster.close()
```

## Part 5: Best Practices

### Choosing Chunk Size

```python
# Rule of thumb: chunks of 100MB-200MB
data_size_gb = 10
chunk_size_mb = 100

# Calculate number of chunks
n_chunks = int(data_size_gb * 1000 / chunk_size_mb)
print(f"For {data_size_gb}GB data, use ~{n_chunks} chunks")
```

### Persist vs Compute

```python
cluster = LocalCluster(n_workers=4)
client = Client(cluster)

# Create data
df = dd.read_csv('sample_data_*.csv')

# Persist keeps data in memory on workers
df = df.persist()

# Multiple operations reuse persisted data
%%time
mean = df['value'].mean().compute()
std = df['value'].std().compute()
print(f"Mean: {mean:.4f}, Std: {std:.4f}")

client.close()
cluster.close()
```

### Avoid Anti-patterns

```python
# BAD: Computing inside loops
# for i in range(100):
#     result = df.iloc[i].compute()  # Very slow!

# GOOD: Single compute
results = df.head(100).compute()

# BAD: Many small tasks
# df.apply(lambda x: x + 1)  # Row-by-row is slow

# GOOD: Vectorized operations
df['value'] + 1
```

## Part 6: Dask in HTCondor

### Create a Dask Script

Create `dask_analysis.py`:

```python
#!/usr/bin/env python
"""
Dask analysis script for HTCondor
"""
import sys
import dask.dataframe as dd
from dask.distributed import Client, LocalCluster

def main(input_pattern, output_file):
    # Setup local cluster
    cluster = LocalCluster(
        n_workers=4,
        threads_per_worker=1,
        memory_limit='4GB'
    )
    client = Client(cluster)

    try:
        # Read and process data
        df = dd.read_csv(input_pattern)

        result = (df
            .groupby('category')
            .agg({'value': ['mean', 'std', 'count']})
            .compute())

        # Save results
        result.to_csv(output_file)
        print(f"Results saved to {output_file}")

    finally:
        client.close()
        cluster.close()

if __name__ == '__main__':
    if len(sys.argv) != 3:
        print("Usage: dask_analysis.py <input_pattern> <output_file>")
        sys.exit(1)

    main(sys.argv[1], sys.argv[2])
```

### Create HTCondor Submit File

Create `dask_job.sub`:

```
executable = /usr/bin/python3
arguments = dask_analysis.py "data/*.csv" results.csv

transfer_input_files = dask_analysis.py, data/

output = dask.$(ClusterId).out
error = dask.$(ClusterId).err
log = dask.log

request_cpus = 8
request_memory = 16 GB
request_disk = 10 GB

+flavour = "medium"

queue
```

### Submit

```bash
condor_submit dask_job.sub
```

## Exercises

### Exercise 1: Large Array Processing

Create a Dask array representing a 10GB dataset and:
1. Calculate mean, std, min, max
2. Apply a custom function
3. Time the computation

### Exercise 2: Multiple CSV Processing

Using the sample files:
1. Add a new column based on existing columns
2. Filter and aggregate
3. Save results to Parquet format

### Exercise 3: Optimize Performance

Take the following slow code and optimize it:

```python
results = []
for partition in ddf.partitions:
    result = partition.compute()
    results.append(result['value'].mean())
```

## Summary

You've learned:

- Creating Dask arrays and DataFrames
- Lazy evaluation and task graphs
- Distributed computing with clusters
- Best practices for Dask
- Running Dask in HTCondor

## Next Steps

- [Dask Reference](../services/distributed-computing/dask.md) - Full documentation
- [PIC GitLab Dask Examples](https://gitlab.pic.es/computing/dask) - More notebooks
- [Spark Tutorial](../services/distributed-computing/spark.md) - Alternative for big data

## Cleanup

```python
# Remove sample files
import os
for i in range(5):
    os.remove(f'sample_data_{i}.csv')
```
