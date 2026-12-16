# Tutorial: Managing Data at PIC

<div style="float: right; margin-left: 20px; max-width: 150px; text-align: center;">
  <img src="../assets/llama-thinking.jpg" alt="Dolly" style="border-radius: 10px; max-width: 100%;">
  <p style="font-size: 0.85em; color: #666; margin-top: 5px;"><em>"Let's keep your data safe and tidy!"</em> — Dolly</p>
</div>

Learn best practices for storing, organizing, and transferring data at PIC.

**Level**: Beginner
**Time**: 30 minutes

## Learning Objectives

By the end of this tutorial, you will be able to:

- Understand PIC storage systems
- Organize data effectively
- Monitor and manage quotas
- Transfer data efficiently

## Prerequisites

- PIC account with SSH access
- Basic command-line knowledge

## Part 1: Understanding PIC Storage

### Storage Types

| Storage | Path | Purpose | Quota |
|---------|------|---------|-------|
| HOME | `$HOME` | Personal files | 25 GB |
| Project | `/data/[project]/common` | Shared data | Varies |
| Scratch | `/data/[project]/scratch` | Temp processing | No limit |

### Connect and Explore

```bash
ssh username@ui.pic.es
```

```bash
# Your home directory
echo "Home: $HOME"
ls -la ~

# Check quota
quota -s
```

## Part 2: Organizing Your Data

### Recommended HOME Structure

```bash
mkdir -p ~/bin           # Personal scripts
mkdir -p ~/projects      # Project workspaces
mkdir -p ~/envs          # Virtual environments
mkdir -p ~/jobs          # HTCondor submit files
mkdir -p ~/temp          # Temporary files
```

Create the structure:

```bash
cd ~
mkdir -p bin projects envs jobs temp
ls -la
```

### Organizing Projects

```bash
# Example project structure
mkdir -p ~/projects/my_analysis/{data,scripts,results,notebooks}
tree ~/projects/my_analysis
```

Result:
```
my_analysis/
├── data/           # Input data (or symlinks)
├── scripts/        # Analysis scripts
├── results/        # Output files
└── notebooks/      # Jupyter notebooks
```

## Part 3: Working with Quotas

### Check Current Usage

```bash
# Overall quota
quota -s
```

Output example:
```
Disk quotas for user username:
     Filesystem  blocks   quota   limit   grace   files   quota   limit
       /nfs/pic   15000M  25600M  28160M           10234       0       0
```

### Find Large Files

```bash
# Size of directories in home
du -sh ~/* | sort -h
```

```bash
# Find files over 100MB
find ~ -size +100M -type f -exec ls -lh {} \;
```

### Common Quota Problems

```bash
# Check hidden directories
du -sh ~/.[!.]* 2>/dev/null | sort -h

# Common space hogs
du -sh ~/.cache ~/.local ~/.conda ~/.jupyter 2>/dev/null
```

### Cleanup Commands

```bash
# Clean package caches
rm -rf ~/.cache/pip/*
rm -rf ~/.local/share/Trash/*

# Clean old Jupyter checkpoints
find ~ -name ".ipynb_checkpoints" -type d -exec rm -rf {} + 2>/dev/null

# Clean Python cache
find ~ -name "__pycache__" -type d -exec rm -rf {} + 2>/dev/null
```

## Part 4: Using Project Storage

### Access Project Space

```bash
# Navigate to project storage
cd /data/yourproject/common

# Check available space
df -h .
```

### Best Practices for Shared Storage

```bash
# Create user directory in shared space
PROJECT_DIR=/data/yourproject/common
mkdir -p $PROJECT_DIR/$USER

# Create readme
echo "Owner: $USER" > $PROJECT_DIR/$USER/README
echo "Created: $(date)" >> $PROJECT_DIR/$USER/README
```

### Linking to Project Data

```bash
# Instead of copying, create symlinks
cd ~/projects/my_analysis
ln -s /data/yourproject/common/shared_data ./data

# Verify
ls -la data/
```

## Part 5: Using Scratch Storage

### Appropriate Use

Scratch is for:
- Temporary processing
- Large intermediate files
- Performance-critical I/O

NOT for:
- Long-term storage
- Important results
- Code or notebooks

### Working with Scratch

```bash
# Create working directory
mkdir -p /data/[project]/scratch/$USER/job_123
cd /data/[project]/scratch/$USER/job_123

# Copy input data
cp /data/yourproject/common/input.dat ./

# Run processing
# ... your commands ...

# Copy results back
cp results.dat /data/yourproject/common/results/

# Clean up
rm -rf /data/[project]/scratch/$USER/job_123
```

### HTCondor with Scratch

```bash
# In job script
#!/bin/bash
WORK=/data/[project]/scratch/$USER/$_CONDOR_JOB_ID
mkdir -p $WORK
cd $WORK

# Process here
# ...

# Copy results
cp output.dat $_CONDOR_SCRATCH_DIR/

# Clean up
rm -rf $WORK
```

## Part 6: Data Transfer

### Transfer To PIC

**Small files (SCP):**
```bash
# From local machine
scp file.txt username@ui.pic.es:~/data/
```

**Directories (rsync):**
```bash
rsync -avzP local_dir/ username@ui.pic.es:~/remote_dir/
```

### Transfer From PIC

```bash
# Single file
scp username@ui.pic.es:~/results.txt ./

# Directory with progress
rsync -avzP username@ui.pic.es:~/results/ ./local_results/
```

### Resume Interrupted Transfers

```bash
# rsync automatically resumes
rsync -avzP username@ui.pic.es:~/large_file.dat ./

# If interrupted, run same command again
```

### SSH Config for Easier Transfers

Add to `~/.ssh/config`:

```
Host pic
    HostName ui.pic.es
    User your_username
```

Then use:
```bash
scp file.txt pic:~/
rsync -avzP dir/ pic:~/dir/
```

## Part 7: Data Formats

### Choosing File Formats

| Use Case | Recommended | Why |
|----------|-------------|-----|
| Tabular data | Parquet | Compressed, columnar |
| Arrays | HDF5, NPZ | Efficient for numerics |
| Configuration | YAML, JSON | Human readable |
| Archives | tar.gz | Standard, compressed |

### Converting Formats

```python
import pandas as pd

# CSV to Parquet
df = pd.read_csv('data.csv')
df.to_parquet('data.parquet')

# Check size reduction
import os
csv_size = os.path.getsize('data.csv')
parquet_size = os.path.getsize('data.parquet')
print(f"CSV: {csv_size/1e6:.1f} MB")
print(f"Parquet: {parquet_size/1e6:.1f} MB")
print(f"Reduction: {(1-parquet_size/csv_size)*100:.0f}%")
```

### Compressing Data

```bash
# Compress directory
tar -czvf archive.tar.gz directory/

# Extract
tar -xzvf archive.tar.gz
```

## Part 8: Automation

### Regular Cleanup Script

Create `~/bin/cleanup.sh`:

```bash
#!/bin/bash
# Cleanup script for PIC home directory

echo "Current usage:"
quota -s

echo ""
echo "Cleaning caches..."
rm -rf ~/.cache/pip/* 2>/dev/null
rm -rf ~/.local/share/Trash/* 2>/dev/null

echo "Cleaning Python caches..."
find ~ -name "__pycache__" -type d -exec rm -rf {} + 2>/dev/null
find ~ -name "*.pyc" -delete 2>/dev/null

echo "Cleaning Jupyter checkpoints..."
find ~ -name ".ipynb_checkpoints" -type d -exec rm -rf {} + 2>/dev/null

echo ""
echo "Updated usage:"
quota -s
```

Make executable:
```bash
chmod +x ~/bin/cleanup.sh
```

Run periodically:
```bash
~/bin/cleanup.sh
```

## Exercises

### Exercise 1: Organize a Project

Create a complete project structure for a data analysis project with:
- README file
- Script for data download
- Results directory
- Notebook placeholder

### Exercise 2: Quota Analysis

Write a script that:
1. Reports current quota usage
2. Lists top 10 largest files
3. Identifies potential cleanup targets

### Exercise 3: Transfer Workflow

Practice transferring:
1. Single file to PIC
2. Directory to PIC
3. Files from PIC
4. Resume an interrupted transfer

## Summary

You've learned:

- PIC storage types and their purposes
- Organizing data effectively
- Managing quotas
- Efficient data transfer
- Best practices for data formats

## Next Steps

- [Storage Reference](../services/storage/index.md) - Detailed documentation
- [Data Transfer Guide](../services/storage/data-transfer.md) - More transfer methods
- [HTCondor Tutorial](first-htcondor-job.md) - Processing data in jobs
