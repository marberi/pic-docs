# Distributed Computing

PIC provides multiple frameworks for distributed computing, each suited for different workloads.

## Available Systems

### HTCondor

**[HTCondor](htcondor.md)** is PIC's production batch system for job scheduling.

Best for:

- Batch processing
- Parameter sweeps
- Long-running computations
- Production workloads
- Independent parallel tasks

### Dask

**[Dask](dask.md)** is a parallel computing framework for Python.

Best for:

- Scaling NumPy and Pandas operations
- Interactive parallel computing
- Data analysis pipelines
- Machine learning workflows

### Spark

**[Spark](spark.md)** is for large-scale data processing.

Best for:

- Big data processing
- Distributed SQL queries
- Streaming data
- Large-scale ETL pipelines

## Choosing the Right System

| Use Case | Recommended |
|----------|-------------|
| Independent batch jobs | HTCondor |
| Interactive Python | Dask |
| Big data analytics | Spark |
| GPU computing | HTCondor or JupyterHub |
| Workflow dependencies | HTCondor DAGMan |
| Scaling pandas/numpy | Dask |

## Resource Allocation

### Default Resources (HTCondor)

| Resource | Default per CPU |
|----------|-----------------|
| CPU cores | 1 |
| Memory | 2 GB |
| Disk | 15 GB |

### GPU Resources

78 GPUs available across the cluster:

| Model | Availability |
|-------|--------------|
| Tesla V100 | Production |
| RTX 4000 Ada | Available |
| L40S | Available |

## Quick Examples

### HTCondor Job

```bash
# submit.sub
executable = script.sh
output = output.txt
log = job.log
queue
```

```bash
condor_submit submit.sub
```

### Dask Cluster

```python
from dask.distributed import Client

client = Client()  # Local cluster
# Or connect to scheduler
client = Client('scheduler:8786')
```

### Spark Session

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("MyApp") \
    .getOrCreate()
```

## Monitoring

### HTCondor

```bash
condor_q           # View queue
condor_status      # View cluster
condor_history     # View completed jobs
```

### Dask

Access the Dask dashboard through JupyterLab extension or at the scheduler's dashboard port.

## Next Steps

- [HTCondor](htcondor.md) - Full batch system documentation
- [Dask](dask.md) - Python parallel computing
- [Spark](spark.md) - Big data processing
