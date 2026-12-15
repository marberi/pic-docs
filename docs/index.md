# Welcome to PIC Documentation

**PIC (Port d'Informació Científica)** is a scientific computing infrastructure providing resources for data-intensive research. This documentation covers all aspects of using PIC's computing services.

## Quick Links

<div class="grid cards" markdown>

-   :material-login: **Getting Started**

    ---

    New to PIC? Start here to set up your account and learn the basics.

    [:octicons-arrow-right-24: Get started](getting-started/index.md)

-   :material-console: **User Interfaces**

    ---

    Access PIC through login machines or JupyterHub.

    [:octicons-arrow-right-24: Access options](services/user-interfaces/index.md)

-   :material-server: **HTCondor**

    ---

    Submit and manage batch jobs on our computing cluster.

    [:octicons-arrow-right-24: Learn HTCondor](services/distributed-computing/htcondor.md)

-   :material-database: **Storage**

    ---

    Manage your data across different storage systems.

    [:octicons-arrow-right-24: Storage options](services/storage/index.md)

</div>

## Available Services

### User Interfaces
- **[Login Machines](services/user-interfaces/login-machines.md)** - SSH access for interactive work and job management
- **[JupyterHub](services/user-interfaces/jupyterhub.md)** - Web-based Jupyter notebooks with CPU/GPU access

### Distributed Computing
- **[HTCondor](services/distributed-computing/htcondor.md)** - Production batch system for job scheduling
- **[Dask](services/distributed-computing/dask.md)** - Parallel computing in Python
- **[Spark](services/distributed-computing/spark.md)** - Large-scale data processing

### Storage
- **[File Systems](services/storage/filesystems.md)** - HOME, project spaces, and scratch storage
- **[Data Transfer](services/storage/data-transfer.md)** - Moving data to and from PIC

### Other Services
- **[GitLab](services/other/gitlab.md)** - Code repository hosting
- **[CosmoHub](services/other/cosmohub.md)** - Cosmological data exploration platform

## Need Help?

If you encounter issues or have questions:

1. Check the [FAQ](getting-started/faq.md)
2. Review the relevant service documentation
3. Contact PIC support

## Recent Updates

- **2026** - Documentation migrated to MkDocs
- **March 2024** - Default OS changed to AlmaLinux 9
- **2024** - GPU resources expanded (Tesla V100, RTX 4000 Ada, L40S)
