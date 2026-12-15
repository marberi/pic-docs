PIC is a scientific computing infrastructure providing resources for data-intensive research.

## Connect

```bash
ssh username@ui.pic.es
```

For interactive notebooks, go to [jupyter.pic.es](https://jupyter.pic.es).

## New to PIC?

1. **[Getting Started](getting-started/index.md)** - Account setup and first steps
2. **[Your First HTCondor Job](tutorials/first-htcondor-job.md)** - Submit your first batch job
3. **[Storage Overview](services/storage/index.md)** - Understand file systems and quotas

## Submit a Job

Create a submit file `job.sub`:

```
executable = script.sh
output = job.$(ClusterId).out
error = job.$(ClusterId).err
log = job.log

request_cpus = 1
request_memory = 2 GB

queue
```

Submit and monitor:

```bash
condor_submit job.sub
condor_q
```

See [HTCondor documentation](services/distributed-computing/htcondor.md) for GPU jobs, workflows, and advanced options.

## Storage

| Path | Purpose | Quota |
|------|---------|-------|
| `$HOME` | Personal files, configs | 25 GB |
| `/data/[project]/common` | Shared project data | Varies |
| `/data/[project]/scratch` | Temporary processing | No limit |

Check your usage:

```bash
quota -s
du -sh ~/* | sort -h
```

See [File Systems](services/storage/filesystems.md) and [Data Transfer](services/storage/data-transfer.md).

## Computing Services

| Service | Description |
|---------|-------------|
| [HTCondor](services/distributed-computing/htcondor.md) | Batch job scheduling (CPU/GPU) |
| [JupyterHub](services/user-interfaces/jupyterhub.md) | Interactive notebooks |
| [Dask](services/distributed-computing/dask.md) | Distributed Python |
| [Spark](services/distributed-computing/spark.md) | Large-scale data processing |

## Common Commands

| Command | Purpose |
|---------|---------|
| `condor_submit file.sub` | Submit a job |
| `condor_q` | View your jobs |
| `condor_rm jobid` | Remove a job |
| `condor_q -hold` | View held jobs |
| `condor_history` | View completed jobs |

## Support

**General support**: [contact@pic.es](mailto:contact@pic.es) | +34 93 581 41 09

**Experiment-specific contacts**: [pic.es/help](https://www.pic.es/help/)

See also: [FAQ](getting-started/faq.md)
