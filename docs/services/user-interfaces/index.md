# User Interfaces

PIC provides multiple ways to access computing resources, each suited for different use cases.

## Available Interfaces

### Login Machines

**[Login Machines](login-machines.md)** provide SSH access to PIC infrastructure.

Best for:

- Job submission and monitoring
- File management
- Quick tests and debugging
- Data transfers

Connect via:
```bash
ssh username@ui.pic.es
```

### JupyterHub

**[JupyterHub](jupyterhub.md)** provides web-based access to Jupyter notebooks.

Best for:

- Interactive data analysis
- Visualization and plotting
- Code development
- Machine learning workflows
- GPU computing

Access at: [jupyter.pic.es](https://jupyter.pic.es)

## Choosing the Right Interface

| Task | Recommended Interface |
|------|----------------------|
| Submit batch jobs | Login Machines |
| Interactive notebooks | JupyterHub |
| Large-scale processing | HTCondor (via Login or Jupyter) |
| Quick file operations | Login Machines |
| GPU development | JupyterHub |
| Long-running scripts | HTCondor |

## Usage Guidelines

!!! warning "Login Nodes Are Shared Resources"
    Login machines are for interactive work, lightweight testing, and job orchestration only. **Compute-intensive tasks must be executed through HTCondor or JupyterHub**, not directly on login nodes.

## Quick Reference

### Login Machines

```bash
# Connect
ssh username@ui.pic.es

# Submit a job
condor_submit job.sub

# Check status
condor_q
```

### JupyterHub

1. Navigate to [jupyter.pic.es](https://jupyter.pic.es)
2. Select resources and project
3. Launch your session
4. Work in notebooks or terminals

## Next Steps

- [Login Machines](login-machines.md) - Detailed guide to SSH access
- [JupyterHub](jupyterhub.md) - Full JupyterHub documentation
