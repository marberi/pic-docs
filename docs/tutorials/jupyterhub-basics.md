# Tutorial: Working with JupyterHub

<div style="float: right; margin-left: 20px; max-width: 150px; text-align: center;">
  <img src="../assets/llama-happy.jpg" alt="Dolly" style="border-radius: 10px; max-width: 100%;">
  <p style="font-size: 0.85em; color: #666; margin-top: 5px;"><em>"Notebooks are my favourite!"</em> — Dolly</p>
</div>

Learn to effectively use JupyterHub for interactive computing at PIC.

**Level**: Beginner
**Time**: 45 minutes

## Learning Objectives

By the end of this tutorial, you will be able to:

- Start and manage JupyterHub sessions
- Create and use virtual environments
- Use JupyterLab extensions effectively
- Work with GPU resources
- Run notebooks as batch jobs

## Prerequisites

- PIC account
- Web browser
- Basic Python knowledge

## Part 1: Getting Started

### Step 1: Access JupyterHub

1. Navigate to [jupyter.pic.es](https://jupyter.pic.es)
2. Log in with your PIC credentials
3. Wait for the login page to load

### Step 2: Configure Your Session

You'll see options for:

- **CPUs**: Number of cores (1-8+)
- **Memory**: RAM allocation (2GB-32GB+)
- **GPU**: Optional GPU access
- **Experiment**: Your accounting group

For this tutorial, select:
- 2 CPUs
- 4 GB Memory
- No GPU (unless you want to try GPU section)
- Your experiment

### Step 3: Start Session

Click "Start" and wait (~1 minute) for your session to initialize.

### Step 4: Explore the Interface

JupyterLab interface includes:

- **File Browser** (left panel) - Navigate files
- **Launcher** (main area) - Create notebooks, terminals
- **Menu Bar** (top) - File, Edit, View, etc.
- **Extension Panels** - Git, Dask, etc.

## Part 2: Your First Notebook

### Step 1: Create a Notebook

1. Click the "+" button or **File** → **New** → **Notebook**
2. Select Python 3 kernel
3. A new notebook opens

### Step 2: Basic Operations

In the first cell, type and run (Shift+Enter):

```python
print("Hello from JupyterHub!")
import sys
print(f"Python version: {sys.version}")
```

### Step 3: Explore System Info

```python
import os

print("Environment Information:")
print(f"User: {os.environ.get('USER')}")
print(f"Home: {os.environ.get('HOME')}")
print(f"Hostname: {os.uname().nodename}")

# Check available CPUs
import multiprocessing
print(f"Available CPUs: {multiprocessing.cpu_count()}")
```

### Step 4: Check Available Memory

```python
import psutil

memory = psutil.virtual_memory()
print(f"Total Memory: {memory.total / (1024**3):.1f} GB")
print(f"Available Memory: {memory.available / (1024**3):.1f} GB")
```

### Step 5: Save Your Notebook

- **Ctrl+S** or **File** → **Save Notebook**
- Rename: Right-click tab → **Rename Notebook**

## Part 3: Creating Virtual Environments

### Step 1: Open Terminal

**File** → **New** → **Terminal**

### Step 2: Create a Virtual Environment

```bash
# Navigate to home
cd ~

# Create environment
python -m venv tutorial-env

# Activate it
source tutorial-env/bin/activate
```

### Step 3: Install Packages

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

### Step 4: Register as Jupyter Kernel

```bash
pip install ipykernel
python -m ipykernel install --user --name=tutorial-env --display-name="Tutorial Environment"
```

### Step 5: Use Your New Kernel

1. Create a new notebook
2. Click the kernel name in top-right
3. Select "Tutorial Environment"

Verify:

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

print("All packages imported successfully!")
print(f"NumPy version: {np.__version__}")
print(f"Pandas version: {pd.__version__}")
```

## Part 4: Data Visualization

### Step 1: Create Sample Data

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Generate sample data
np.random.seed(42)
n_points = 1000

data = pd.DataFrame({
    'x': np.random.randn(n_points),
    'y': np.random.randn(n_points),
    'category': np.random.choice(['A', 'B', 'C'], n_points)
})

data['size'] = np.abs(data['x'] * data['y']) * 50
data.head()
```

### Step 2: Create Visualizations

```python
fig, axes = plt.subplots(1, 3, figsize=(15, 5))

# Scatter plot
for cat in data['category'].unique():
    subset = data[data['category'] == cat]
    axes[0].scatter(subset['x'], subset['y'], label=cat, alpha=0.6)
axes[0].set_title('Scatter Plot by Category')
axes[0].legend()

# Histogram
data['x'].hist(bins=30, ax=axes[1], alpha=0.7)
axes[1].set_title('Distribution of X')

# Box plot
data.boxplot(column='y', by='category', ax=axes[2])
axes[2].set_title('Y by Category')

plt.tight_layout()
plt.show()
```

## Part 5: Using JupyterLab Extensions

### Git Extension

1. Click the **Git** icon in the left sidebar
2. Clone a repository or initialize new one
3. Stage, commit, push changes through GUI

### Variable Inspector

1. **View** → **Activate Command Palette**
2. Search "Variable Inspector"
3. Opens panel showing all variables

### Table of Contents

1. Use markdown headings in your notebook
2. **View** → **Table of Contents**
3. Navigate easily through your notebook

## Part 6: GPU Computing (Optional)

If you started with GPU resources:

### Check GPU Availability

```python
import os

gpu_id = os.environ.get('CUDA_VISIBLE_DEVICES')
print(f"Assigned GPU: {gpu_id}")
```

### Test with PyTorch (if available)

```python
import torch

print(f"CUDA available: {torch.cuda.is_available()}")
if torch.cuda.is_available():
    print(f"Device name: {torch.cuda.get_device_name(0)}")
    print(f"Memory: {torch.cuda.get_device_properties(0).total_memory / 1e9:.2f} GB")
```

### Simple GPU Operation

```python
if torch.cuda.is_available():
    # Create tensors on GPU
    x = torch.randn(1000, 1000, device='cuda')
    y = torch.randn(1000, 1000, device='cuda')

    # Matrix multiplication
    z = torch.mm(x, y)

    print(f"Result shape: {z.shape}")
    print("GPU computation successful!")
```

## Part 7: Working with PIC Storage

### Access Project Storage

```python
import os

# List available project directories (example)
project_path = '/data/yourproject/common/'

if os.path.exists(project_path):
    print("Files in project directory:")
    for item in os.listdir(project_path)[:10]:
        print(f"  {item}")
```

### Save Results to Project Storage

```python
# Save processed data
output_path = os.path.expanduser('~/tutorial_output/')
os.makedirs(output_path, exist_ok=True)

data.to_csv(f'{output_path}/processed_data.csv', index=False)
print(f"Data saved to {output_path}/processed_data.csv")
```

## Part 8: Proper Session Shutdown

**Important**: Always properly shut down your session.

1. Save all work
2. **File** → **Hub Control Panel**
3. Click **Stop My Server**
4. Click **Logout** in upper right

!!! warning
    Sessions timeout after 2 hours of inactivity and have a 48-hour maximum duration.

## Exercises

### Exercise 1: Custom Environment

Create a new virtual environment with:
- scipy
- statsmodels
- plotly

Register it as a Jupyter kernel and test plotting with plotly.

### Exercise 2: Data Analysis

Using the sample data from Part 4:
1. Calculate summary statistics by category
2. Fit a linear regression
3. Plot results

### Exercise 3: File Operations

Write a notebook that:
1. Lists files in your HOME directory
2. Calculates total disk usage
3. Displays largest files

## Troubleshooting

### "Disk quota exceeded"

```bash
# In terminal
du -sh ~/* | sort -h
# Clean up large files
```

### Kernel dies

- Reduce memory usage
- Request more memory in next session
- Break computation into smaller parts

### Session won't start

- Clear browser cache
- Try incognito window
- Wait and retry

## Summary

You've learned:

- Starting and configuring JupyterHub sessions
- Creating and using virtual environments
- Data visualization in notebooks
- Using JupyterLab extensions
- Proper session management

## Next Steps

- [JupyterHub Reference](../services/user-interfaces/jupyterhub.md) - Full documentation
- [Dask Tutorial](dask-tutorial.md) - Parallel computing
- [HTCondor from Notebooks](first-htcondor-job.md) - Run notebooks as jobs
