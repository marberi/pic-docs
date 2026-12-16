# Dask

<img src="../../assets/dask-logo.svg" alt="Dask" style="height: 50px; margin-bottom: 15px;">

Dask is a parallel computing framework for scaling Python applications. At PIC, Dask integrates with HTCondor to distribute work across the computing cluster.

## Quick Start

### Using JupyterHub Extension

The easiest way to start a Dask cluster:

1. Open JupyterHub at [jupyter.pic.es](https://jupyter.pic.es)
2. Click the **Dask** tab in the left sidebar
3. Click **+ NEW** to create a cluster
4. Use the shortcuts:
    - **<>** - Insert client code into notebook
    - **SCALE** - Adjust number of workers
    - **SHUTDOWN** - Terminate cluster

### Using Python

```python
from pic_jupyterhub.dask_condor import SecureHTCondor
from dask.distributed import Client

# Create cluster
cluster = SecureHTCondor()
cluster.scale(2)  # Start 2 workers

# Connect client
client = Client(cluster)

# Your Dask code here
# ...

# Clean up
cluster.close()
```

## Creating Clusters

### Default Environment (Recommended)

Use the `pic_jupyterhub` module for automatic security configuration:

```python
from pic_jupyterhub.dask_condor import SecureHTCondor
from dask.distributed import Client

cluster = SecureHTCondor()
cluster.scale(4)
client = Client(cluster)
```

### Custom Environment

If you need a custom environment with specific packages:

```python
from dask_jobqueue import HTCondorCluster
from dask.distributed import Client

cluster = HTCondorCluster(
    cores=1,
    memory='2GB',
    disk='10 GB',
    job_extra_directives={'getenv': 'True'}
)
cluster.scale(2)
client = Client(cluster)
```

Required packages in your environment: `dask-jobqueue`, `ipykernel`, `numpy`, `pandas`, `bokeh`

### Connect to Existing Cluster

```python
from dask.distributed import Client

client = Client("tls://192.168.100.5:42166")
```

## GPU Workers

Request GPU resources by adding `+RequestGpus` to job directives:

```python
from dask_jobqueue import HTCondorCluster

cluster = HTCondorCluster(
    cores=1,
    memory='2GB',
    disk='10 GB',
    job_extra_directives={
        'getenv': 'True',
        '+RequestGpus': 1
    }
)
cluster.scale(2)
```

## Dashboard

Monitor your Dask cluster through the dashboard:

```
https://jupyter.pic.es/user/{username}/proxy/{PORT}/status
```

Default port is 8787. The dashboard shows:
- Task progress
- Worker status
- Memory usage
- Task graph

## Security

!!! danger "Important"
    Always enable security when launching a Dask cluster. Without encryption, attackers could impersonate users and access sensitive data.

### Automatic Security (Recommended)

When using `SecureHTCondor` or the JupyterHub extension, security is configured automatically via environment variables:

```
DASK_DISTRIBUTED__COMM__REQUIRE_ENCRYPTION=true
DASK_DISTRIBUTED__COMM__TLS__SCHEDULER__CERT=${HOME}/.config/dask/security/cert.pem
DASK_DISTRIBUTED__COMM__TLS__CA_FILE=${HOME}/.config/dask/security/ca_file.pem
DASK_DISTRIBUTED__COMM__TLS__CLIENT__KEY=${HOME}/.config/dask/security/key.pem
```

### Temporary Security

For custom clusters, use temporary certificates:

```python
from distributed.security import Security
from dask_jobqueue import HTCondorCluster

temp_sec = Security.temporary()

cluster = HTCondorCluster(
    cores=1,
    memory='2GB',
    disk='10 GB',
    job_extra_directives={'getenv': 'True'},
    security=temp_sec
)
```

### Using Existing Certificates

```python
from distributed.security import Security

sec = Security(
    require_encryption=True,
    tls_ca_file=ca_file,
    tls_client_cert=cert_file,
    tls_client_key=key_file,
    tls_worker_cert=cert_file,
    tls_worker_key=key_file,
    tls_scheduler_cert=cert_file,
    tls_scheduler_key=key_file
)
```

## Configuration

Dask configuration files are located in `~/.config/dask/`:

- `distributed.yaml` - Distributed settings
- `jobqueue.yaml` - HTCondor job settings
- `dask-labextension.yaml` - JupyterLab extension settings

Access configuration programmatically:

```python
import dask

# Get configuration
dask.config.get('distributed.comm')

# Set configuration
dask.config.set({'distributed.worker.memory.target': 0.8})
```

## Examples

### DataFrame Operations

```python
import dask.dataframe as dd
import pandas as pd

# Create Dask DataFrame
df = pd.DataFrame({'x': range(1000), 'y': range(1000)})
ddf = dd.from_pandas(df, npartitions=10)

# Parallel operations
result = ddf.groupby('x').sum().compute()
```

### Array Operations

```python
import dask.array as da
import numpy as np

# Create Dask array
data = np.random.random((1000, 1000))
a = da.from_array(data, chunks=(100, 100))

# Parallel computation
b = a.max(axis=1)[::-1] + 10
result = b[:10].compute()
```

### Large-Scale Computation

```python
import dask.array as da

# Large random matrix (would be 7GB as NumPy array)
x = da.random.random((30_000, 30_000), chunks=(1000, 1000))

# Distributed computation
y = x + x.T
result = y.sum().compute()
```

## Troubleshooting

### Version Mismatches

Ensure major and minor versions match between your client environment and cluster workers.

### Security Issues

**SSL files don't exist:**
Launch cluster via the JupyterHub extension or `pic_jupyterhub` module to auto-generate certificates.

**Corrupted certificate files:**
```bash
rm -rf ~/.config/dask/security/*
```
Then restart your cluster to regenerate certificates.

**Configuration mismatch:**
Verify encryption settings are consistent between client and workers.

### Stuck Tasks

Retire problematic workers:

```python
client.retire_workers(names=['SecureHTCondor-1'], close_workers=True)
```

### Debugging

Enable HTCondor log redirection in your Dask configuration:

```yaml
# ~/.config/dask/jobqueue.yaml
jobqueue:
  htcondor:
    log-directory: ~/dask-logs/
```

For single-threaded debugging, use the synchronous scheduler:

```python
import dask
with dask.config.set(scheduler='synchronous'):
    result = my_computation.compute()
```

## Resources

- [PIC Dask Examples](https://gitlab.pic.es/services/code-samples/-/tree/main/computing/dask) - Notebooks and code samples
- [Dask Documentation](https://docs.dask.org/) - Official Dask docs
- [Dask-Jobqueue](https://jobqueue.dask.org/) - HTCondor integration docs

## Related Documentation

- [HTCondor](htcondor.md) - Batch job submission
- [JupyterHub](../user-interfaces/jupyterhub.md) - Dask extension
- [Spark](spark.md) - Alternative for big data
