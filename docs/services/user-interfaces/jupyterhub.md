# JupyterHub

JupyterHub at **jupyter.pic.es** provides web-based access to Jupyter notebooks with CPU and GPU resources.

```mermaid
flowchart LR
    A[Browser] -->|HTTPS| B[JupyterHub]
    B -->|spawns| C[HTCondor]
    C -->|allocates| D[Worker Node]
    D <-->|access| E[(Storage)]

    style A fill:#1e73be,color:#fff
    style B fill:#F37626,color:#fff
    style C fill:#4CAF50,color:#fff
    style D fill:#FF9800,color:#fff
    style E fill:#9C27B0,color:#fff
```

## Quick Start

1. Navigate to [jupyter.pic.es](https://jupyter.pic.es)
2. Log in with your PIC credentials
3. Select hardware (CPU/GPU) and project
4. Click Start to launch your session
5. Work with notebooks, consoles, or terminals

## Service Policies

!!! warning "Important Limits"
    | Limit | Value |
    |-------|-------|
    | Maximum session duration | 48 hours |
    | Idle timeout | 2 hours without activity |

JupyterHub is designed for **development and small-scale testing**, not large-scale data processing. For production workloads, use HTCondor.

## Session Management

### Starting a Session

1. Select your hardware configuration:
    - **CPU cores**: Number of processors
    - **Memory**: RAM allocation
    - **GPU**: Optional GPU access
2. Choose your experiment/project
3. Click Start

The system submits your request to HTCondor, typically initializing within one minute.

### Proper Shutdown

To properly end your session and free resources:

1. **File** → **Hub Control Panel**
2. Click **Stop My Server**
3. Click **Logout** in upper right corner

!!! tip
    Always properly shut down to avoid issues and free resources for others.

## Available Tools

### Notebooks and Consoles

- **Python notebooks** - Standard Jupyter notebooks
- **Python consoles** - Interactive Python sessions
- **Bash terminals** - Command-line access

### Kernel Options

- **ipykernel** - Standard Python kernel
- **XPython 3.9** - Enhanced kernel with integrated debugging
- **Custom kernels** - Your own environments

## Python Virtual Environments

### Prebuilt Environment

A shared environment with common packages is available:

```
/data/jupyter/software/envs/master
```

Includes: NumPy, Pandas, Matplotlib, Scikit-learn, Dask, and more.

### Creating Custom Environments

#### Option 1: Using venv (Recommended)

```bash
# Create environment
python -m venv ~/myenv

# Activate
source ~/myenv/bin/activate

# Install packages
pip install numpy pandas matplotlib

# Register as Jupyter kernel
pip install ipykernel
python -m ipykernel install --user --name=myenv --display-name="My Environment"
```

#### Option 2: Using Conda/Mamba

First, initialize conda:
```bash
eval "$(/data/astro/software/miniforge3/bin/conda shell.bash hook)"
```

Then create an environment:
```bash
conda create -n myenv python=3.10 numpy pandas
conda activate myenv

# Register as Jupyter kernel
pip install ipykernel
python -m ipykernel install --user --name=myenv
```

!!! warning "Performance Tip"
    Store environments on SSD storage for best performance. Network storage ("hard drive" locations) can cause significant slowdowns.

### Shared Environments

For team collaboration, store environments in project-specific paths:
```bash
python -m venv /data/[project]/common/shared_env
```

## JupyterLab Extensions

### Remote Desktop

Access GUI applications through VNC sessions directly in JupyterLab.

### Visual Studio Integration

Code editor integration available through the VS Code extension.

### Remote Clipboard

Transfer text between JupyterHub and your local machine bidirectionally.

### Jupytext

Synchronize notebooks with text files for better version control:

- Automatically save notebooks as `.py` or `.md` files
- Track changes in git more easily
- Edit notebooks in any text editor

### Git Extension

Repository management GUI:

- Clone repositories
- Commit changes
- Push and pull
- View diffs

### Variable Inspector

Monitor variables interactively:

- View all defined variables
- Inspect values and types
- Track changes in real-time

### Jupyter Server Proxy

Access web services running on your JupyterHub server:

```
https://jupyter.pic.es/user/[username]/proxy/{port}/
```

## GPU Computing

### Requesting GPU Resources

Select GPU resources when starting your session.

### Verifying GPU Assignment

Check which GPU is assigned:
```python
import os
print(os.environ.get('CUDA_VISIBLE_DEVICES'))
```

### GPU Dashboard

Monitor GPU utilization through the built-in dashboard extension.

### Available GPUs

| Model | Count |
|-------|-------|
| Tesla V100 | Multiple |
| RTX 4000 Ada | Multiple |
| L40S | Multiple |

**Total**: 78 GPUs available across the cluster

## Advanced Topics

### ROOT Framework

ROOT requires special environment configuration due to Cling JIT compilation:

```python
import os

# Set required environment variables
root_path = '/cvmfs/sft.cern.ch/lcg/releases/ROOT/6.28.00/x86_64-centos7-gcc11-opt'
os.environ['PATH'] = f"{root_path}/bin:" + os.environ['PATH']
os.environ['CONDA_BUILD_SYSROOT'] = '/cvmfs/sft.cern.ch/lcg/releases/gcc/11.2.0/x86_64-centos7/lib64'
```

### SageMath

Available for symbolic calculations. Requires custom `kernel.json` configuration.

### Dask Integration

Built-in Dask extension for parallel computing clusters. See [Dask documentation](../distributed-computing/dask.md).

### Singularity/Apptainer Images

Custom container images can serve as Jupyter kernels if they contain Python and ipykernel.

### HTCondor Integration

Developed notebooks can be converted to run as HTCondor batch jobs.

## Troubleshooting

### "Disk quota exceeded" or Error 500

**Cause**: HOME folder quota (25GB) exceeded.

**Solution**:
```bash
# Check usage
du -sh ~/*

# Clean up
rm -rf ~/.local/share/Trash/*
rm -rf ~/.cache/*
```

### 504 Gateway Timeout

**Solutions**:

1. Check logs:
   ```bash
   cat ~/.jupyter/*.log
   ```

2. Clean workspaces:
   ```bash
   rm -rf ~/.jupyter/lab/workspaces/*
   ```

3. Wait and retry

### XSRF Cookie Errors

**Solution**:

1. Clear all browser cookies for `jupyter.pic.es`
2. Close all JupyterHub tabs
3. Reopen and log in

### X509 Proxy Issues

Use full paths for X509 proxies:
```
/nfs/pic.es/user/[letter]/[user]/x509up_u[id]
```

### Slow Conda Environments

**Cause**: Environment stored on network storage.

**Solution**: Use SSD storage:
```bash
export CONDA_ENVS_PATH=/data/[project]/scratch/$USER/conda/envs
```

## Best Practices

1. **Proper shutdown** - Always use Hub Control Panel to stop your server
2. **Monitor session time** - Be aware of 48-hour limit
3. **Stay active** - Save work before 2-hour idle timeout
4. **Use SSD for environments** - Better performance for conda/pip
5. **Clean HOME regularly** - Prevent quota issues
6. **Save notebooks** - Autosave may not catch everything

## Related Documentation

- [HTCondor](../distributed-computing/htcondor.md) - Run notebooks as batch jobs
- [Dask](../distributed-computing/dask.md) - Parallel computing
- [Storage](../storage/index.md) - File system information
