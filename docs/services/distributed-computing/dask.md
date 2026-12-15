# Dask

Dask is a parallel computing framework for scaling Python applications. It enables distributed calculations with NumPy arrays, Pandas DataFrames, and custom computations.

## Overview

Dask provides:

- **Familiar APIs** - Works with NumPy, Pandas, and Scikit-learn
- **Parallel execution** - Scale to multiple cores or cluster nodes
- **Lazy evaluation** - Build computation graphs before executing
- **Dynamic scheduling** - Adapts to available resources

## Getting Started

### Installation

Dask is available in the shared JupyterHub environment and can be used in HTCondor jobs.

### Basic Usage

```python
import dask.array as da
import dask.dataframe as dd

# Create a Dask array
x = da.random.random((10000, 10000), chunks=(1000, 1000))
result = x.mean().compute()

# Read CSV files in parallel
df = dd.read_csv('data/*.csv')
result = df.groupby('column').mean().compute()
```

## Dask on JupyterHub

### Using the Dask Extension

JupyterHub includes a built-in Dask extension:

1. Launch JupyterHub session
2. Access Dask Dashboard through extension
3. Create clusters directly in notebooks

### Local Cluster

For single-node parallel computing:

```python
from dask.distributed import Client, LocalCluster

# Create a local cluster
cluster = LocalCluster(n_workers=4, threads_per_worker=2)
client = Client(cluster)

# Your code here
result = some_dask_operation.compute()

# Cleanup
client.close()
cluster.close()
```

### Dashboard

Access the Dask dashboard to monitor:

- Task execution
- Worker status
- Memory usage
- Task graphs

In JupyterHub, the dashboard is available through the Dask extension or at the dashboard URL.

## Dask Collections

### Dask Arrays

Scale NumPy operations:

```python
import dask.array as da

# Create from existing array
x = da.from_array(numpy_array, chunks=(1000, 1000))

# Create random array
x = da.random.random((10000, 10000), chunks=(1000, 1000))

# Perform operations
y = x.T @ x
z = da.linalg.svd(y)
result = z[0].compute()
```

### Dask DataFrames

Scale Pandas operations:

```python
import dask.dataframe as dd

# Read multiple files
df = dd.read_csv('data/*.csv')
df = dd.read_parquet('data/')

# Familiar Pandas operations
result = df.groupby('category').agg({
    'value': 'mean',
    'count': 'sum'
}).compute()
```

### Dask Bags

For unstructured data:

```python
import dask.bag as db

# Process text files
bag = db.read_text('logs/*.txt')
result = bag.map(parse_line).filter(lambda x: x['status'] == 'error').compute()
```

## Dask with HTCondor

### Running Dask Jobs

You can run Dask applications as HTCondor jobs:

```
# dask_job.sub
executable = run_dask.sh
output = dask.$(ClusterId).out
error = dask.$(ClusterId).err
log = dask.log

request_cpus = 8
request_memory = 16 GB

queue
```

`run_dask.sh`:
```bash
#!/bin/bash
source ~/myenv/bin/activate
python my_dask_script.py
```

### Dask Script Example

```python
# my_dask_script.py
from dask.distributed import Client, LocalCluster
import dask.dataframe as dd

if __name__ == '__main__':
    # Use local cluster with available cores
    cluster = LocalCluster()
    client = Client(cluster)

    # Process data
    df = dd.read_parquet('/path/to/data/')
    result = df.groupby('id').sum().compute()
    result.to_csv('output.csv')

    client.close()
    cluster.close()
```

## Best Practices

### Chunking

Choose appropriate chunk sizes:

```python
# Good: Chunks of 100-200 MB
x = da.from_array(data, chunks=(10000, 10000))

# Bad: Too small (overhead)
x = da.from_array(data, chunks=(100, 100))

# Bad: Too large (memory issues)
x = da.from_array(data, chunks=(1000000, 1000000))
```

### Memory Management

```python
# Persist intermediate results
df = df.persist()

# Check memory usage
client.cluster.dashboard_link
```

### Avoid Common Pitfalls

```python
# Bad: Many small tasks
for i in range(1000):
    result = df.iloc[i].compute()

# Good: Single operation
results = df.head(1000).compute()

# Bad: Calling compute repeatedly
mean = df['col'].mean().compute()
std = df['col'].std().compute()

# Good: Single compute
result = dask.compute(df['col'].mean(), df['col'].std())
```

## Example Workflows

### Large CSV Processing

```python
import dask.dataframe as dd

# Read all CSVs
df = dd.read_csv('data/*.csv',
                  dtype={'id': 'int64', 'value': 'float64'})

# Process
result = (df
    .dropna()
    .groupby('category')
    .agg({'value': ['mean', 'std', 'count']})
    .compute())

result.to_csv('summary.csv')
```

### Image Processing

```python
import dask.array as da
from dask_image.imread import imread

# Load images
images = imread('images/*.png')

# Process in parallel
processed = images.map_blocks(process_function)
result = processed.compute()
```

### Machine Learning

```python
from dask_ml.preprocessing import StandardScaler
from dask_ml.linear_model import LogisticRegression

# Scale features
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

# Train model
model = LogisticRegression()
model.fit(X_scaled, y)
```

## Resources

### PIC GitLab Repository

Practical notebooks demonstrating Dask at PIC are available in the GitLab repository:

```
https://gitlab.pic.es/computing/dask
```

### Official Documentation

- [Dask Documentation](https://docs.dask.org/)
- [Dask Examples](https://examples.dask.org/)

## Related Documentation

- [JupyterHub](../user-interfaces/jupyterhub.md) - Dask extension
- [HTCondor](htcondor.md) - Running Dask batch jobs
- [Spark](spark.md) - Alternative for big data
