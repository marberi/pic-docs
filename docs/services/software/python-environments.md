# Python Environments

Python virtual environments allow you to install custom packages and manage dependencies for your projects. Environments created here can be used in JupyterHub, HTCondor jobs, and interactive sessions on login machines.

## Prebuilt Environment

A shared environment with common scientific packages is available:

```
/data/jupyter/software/envs/master
```

Includes: NumPy, Pandas, Matplotlib, Scikit-learn, Dask, and more.

To use in a script or job:
```bash
source /data/jupyter/software/envs/master/bin/activate
python your_script.py
```

## Creating Custom Environments

### Option 1: Using venv (Recommended)

```bash
# Create environment
python -m venv ~/myenv

# Activate
source ~/myenv/bin/activate

# Install packages
pip install numpy pandas matplotlib

# Deactivate when done
deactivate
```

### Option 2: Using Conda/Mamba

First, initialize conda:
```bash
eval "$(/data/astro/software/miniforge3/bin/conda shell.bash hook)"
```

Then create an environment:
```bash
conda create -n myenv python=3.10 numpy pandas
conda activate myenv
```

## Using Environments in Different Contexts

### In JupyterHub

Register your environment as a Jupyter kernel:

```bash
source ~/myenv/bin/activate
pip install ipykernel
python -m ipykernel install --user --name=myenv --display-name="My Environment"
```

Then select "My Environment" when creating a new notebook or switching kernels.

### In HTCondor Jobs

Activate the environment in your job script:

```bash
#!/bin/bash
source ~/myenv/bin/activate
python my_analysis.py
```

Or in your submit file, include the environment:
```
executable = run.sh
transfer_input_files = my_analysis.py
```

### On Login Machines

Simply activate and use:
```bash
source ~/myenv/bin/activate
python my_script.py
```

## Shared Environments

For team collaboration, store environments in project-specific paths:

```bash
# Create shared environment
python -m venv /data/[project]/common/shared_env

# Team members can activate it
source /data/[project]/common/shared_env/bin/activate
```

## Performance Tips

!!! warning "Storage Location Matters"
    Store environments on SSD storage for best performance. Network storage can cause significant slowdowns, especially for conda environments.

For conda environments, use project scratch:
```bash
export CONDA_ENVS_PATH=/data/[project]/scratch/$USER/conda/envs
```

## Managing Environments

### List installed packages
```bash
pip list
# or
conda list
```

### Export environment
```bash
pip freeze > requirements.txt
# or
conda env export > environment.yml
```

### Recreate from export
```bash
pip install -r requirements.txt
# or
conda env create -f environment.yml
```

### Remove environment
```bash
# venv
rm -rf ~/myenv

# conda
conda env remove -n myenv
```

## Troubleshooting

### "Module not found" errors

Ensure the environment is activated:
```bash
which python  # Should show your environment path
```

### Slow conda operations

Move environments to faster storage:
```bash
export CONDA_ENVS_PATH=/data/[project]/scratch/$USER/conda/envs
export CONDA_PKGS_DIRS=/data/[project]/scratch/$USER/conda/pkgs
```

### Kernel not showing in JupyterHub

Re-register the kernel:
```bash
source ~/myenv/bin/activate
python -m ipykernel install --user --name=myenv --display-name="My Environment"
```

Then refresh JupyterHub or restart your session.

## Related Documentation

- [JupyterHub](../user-interfaces/jupyterhub.md) - Interactive notebooks
- [HTCondor](../distributed-computing/htcondor.md) - Batch job submission
- [Login Machines](../user-interfaces/login-machines.md) - Interactive access
