PIC (Port d'Informació Científica) is a research computing facility in Barcelona supporting scientific groups that require substantial resources for storing and analyzing large datasets. We serve communities in particle physics (ATLAS, CMS, LHCb), astronomy, and cosmology (Euclid, CTA, MAGIC, DES).

**Infrastructure**: ~10,000 computing slots | 15 PB disk storage | 41 PB tape archive

![PIC Data Center](assets/datacenter.jpg){ style="max-height: 250px; width: 100%; object-fit: cover; border-radius: 8px;" }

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

For assistance, see [pic.es/help](https://www.pic.es/help/).

See also: [FAQ](getting-started/faq.md)
