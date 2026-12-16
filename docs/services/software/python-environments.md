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

### Using Micromamba (Recommended)

Micromamba is pre-installed and provides fast environment management with access to conda-forge packages.

```bash
# Create environment
micromamba create -n myenv python=3.11 numpy pandas

# Activate
micromamba activate myenv

# Install additional packages
micromamba install scikit-learn matplotlib

# Deactivate when done
micromamba deactivate
```

!!! tip "Why Micromamba?"
    Micromamba is significantly faster than conda for solving dependencies and installing packages. It uses the same package repositories (conda-forge) but with better performance.

### Using venv

For simple pip-only environments:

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

## Using Environments in Different Contexts

### In JupyterHub

Register your environment as a Jupyter kernel:

```bash
# For micromamba
micromamba activate myenv
micromamba install ipykernel
python -m ipykernel install --user --name=myenv --display-name="My Environment"

# For venv
source ~/myenv/bin/activate
pip install ipykernel
python -m ipykernel install --user --name=myenv --display-name="My Environment"
```

Then select "My Environment" when creating a new notebook or switching kernels.

### In HTCondor Jobs

Activate the environment in your job script:

```bash
#!/bin/bash
# For micromamba
eval "$(micromamba shell hook --shell bash)"
micromamba activate myenv
python my_analysis.py

# For venv
source ~/myenv/bin/activate
python my_analysis.py
```

In your submit file:
```
executable = run.sh
transfer_input_files = my_analysis.py
```

### On Login Machines

Simply activate and use:
```bash
# For micromamba
micromamba activate myenv
python my_script.py

# For venv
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
    Store environments on SSD storage for best performance. Network storage can cause significant slowdowns.

For micromamba environments, use project scratch:
```bash
export MAMBA_ROOT_PREFIX=/data/[project]/scratch/$USER/micromamba
```

## Managing Environments

### List installed packages
```bash
pip list
# or for micromamba
micromamba list
```

### Export environment
```bash
# venv
pip freeze > requirements.txt

# micromamba
micromamba env export -n myenv > environment.yml
```

### Recreate from export
```bash
# venv
pip install -r requirements.txt

# micromamba
micromamba env create -f environment.yml
```

### List environments
```bash
micromamba env list
```

### Remove environment
```bash
# venv
rm -rf ~/myenv

# micromamba
micromamba env remove -n myenv
```

## Troubleshooting

### "Module not found" errors

Ensure the environment is activated:
```bash
which python  # Should show your environment path
```

### Slow environment operations

Move environments to faster storage:
```bash
export MAMBA_ROOT_PREFIX=/data/[project]/scratch/$USER/micromamba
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
