# Port d'Informació Científica

PIC is a scientific computing infrastructure providing resources for data-intensive research.

## Quick Access

| Resource | URL |
|----------|-----|
| Login machines | `ui.pic.es` |
| JupyterHub | [jupyter.pic.es](https://jupyter.pic.es) |
| GitLab | [gitlab.pic.es](https://gitlab.pic.es) |
| CosmoHub | [cosmohub.pic.es](https://cosmohub.pic.es) |
| Support contacts | [pic.es/help](https://www.pic.es/help/) |

## New Users

If you're new to PIC, start here:

1. **[Getting Started](getting-started/index.md)** - Account setup and first steps
2. **[Login Machines](services/user-interfaces/login-machines.md)** - Connect via SSH
3. **[Your First HTCondor Job](tutorials/first-htcondor-job.md)** - Submit your first batch job
4. **[Storage Overview](services/storage/index.md)** - Understand file systems and quotas

## Top Documentation

| Topic | Description |
|-------|-------------|
| [HTCondor](services/distributed-computing/htcondor.md) | Job submission, resource requests, GPU jobs, DAGMan workflows |
| [JupyterHub](services/user-interfaces/jupyterhub.md) | Interactive notebooks, environments, extensions |
| [Dask](services/distributed-computing/dask.md) | Parallel Python with HTCondor integration |
| [Data Transfer](services/storage/data-transfer.md) | Moving data to and from PIC |
| [FAQ](getting-started/faq.md) | Common questions and troubleshooting |

## Services

### Computing

- **[HTCondor](services/distributed-computing/htcondor.md)** - Batch job scheduling with fair-share allocation
- **[JupyterHub](services/user-interfaces/jupyterhub.md)** - Interactive notebooks with CPU/GPU access
- **[Dask](services/distributed-computing/dask.md)** - Distributed Python computing
- **[Spark](services/distributed-computing/spark.md)** - Large-scale data processing

### Storage

- **[File Systems](services/storage/filesystems.md)** - HOME (25GB), project spaces, scratch, tape
- **[Data Transfer](services/storage/data-transfer.md)** - SCP, rsync, best practices

### Collaboration

- **[GitLab](services/other/gitlab.md)** - Code repository hosting
- **[CosmoHub](services/other/cosmohub.md)** - Cosmological data exploration

## Code Samples

Example scripts and notebooks are available in the PIC GitLab:

- [gitlab.pic.es/services/code-samples](https://gitlab.pic.es/services/code-samples)

## Support

**General support**: [contact@pic.es](mailto:contact@pic.es) | +34 93 581 41 09

**Experiment-specific contacts**: [pic.es/help](https://www.pic.es/help/)

Before contacting support:

1. Check the [FAQ](getting-started/faq.md)
2. Search this documentation
3. Review [troubleshooting guides](getting-started/faq.md#htcondor-jobs)
