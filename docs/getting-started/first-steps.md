# First Steps at PIC

This guide walks you through the essential first tasks when starting at PIC.

## Connecting to PIC

### Via SSH

```bash
ssh username@ui.pic.es
```

The login machines (`ui.pic.es`) are your gateway to all PIC services.

### Via JupyterHub

1. Navigate to [jupyter.pic.es](https://jupyter.pic.es)
2. Log in with your PIC credentials
3. Select your desired resources (CPU/GPU) and project

## Understanding the File System

### Directory Structure

```
/nfs/pic.es/
├── user/
│   └── [first-letter]/
│       └── [username]/     # Your HOME directory
└── [experiment]/
    └── [project]/          # Project storage
```

### Key Locations

| Variable | Path | Purpose |
|----------|------|---------|
| `$HOME` | `/nfs/pic.es/user/[l]/[user]` | Personal files, configs |
| Project | `/data/[project]/common` | Shared project data |
| Scratch | `/data/[project]/scratch` | Temporary high-speed storage |
| CVMFS | `/cvmfs` | Read-only software repository |

## Running Your First Job

### 1. Create a Test Script

Create a file `hello.sh`:

```bash
#!/bin/bash
echo "Hello from $(hostname)"
echo "Running as $(whoami)"
echo "Current time: $(date)"
sleep 10
echo "Job completed!"
```

Make it executable:

```bash
chmod +x hello.sh
```

### 2. Create a Submit File

Create `hello.sub`:

```
# HTCondor submit file
executable = hello.sh
output = hello.$(ClusterId).$(ProcId).out
error = hello.$(ClusterId).$(ProcId).err
log = hello.log

# Request resources
request_cpus = 1
request_memory = 1 GB
request_disk = 1 GB

# Submit one job
queue 1
```

### 3. Submit the Job

```bash
condor_submit hello.sub
```

You'll see output like:
```
Submitting job(s).
1 job(s) submitted to cluster 12345.
```

### 4. Monitor the Job

Check job status:
```bash
condor_q
```

Watch the log file:
```bash
condor_wait hello.log
```

### 5. View Results

Once completed, check the output:
```bash
cat hello.12345.0.out
```

## Using JupyterHub

### Starting a Session

1. Go to [jupyter.pic.es](https://jupyter.pic.es)
2. Select your resources:
    - **CPU**: Number of cores
    - **Memory**: RAM allocation
    - **GPU**: Optional GPU access
3. Choose your experiment/project
4. Click "Start"

### Session Limits

!!! warning "Important Limits"
    - **Maximum session duration**: 48 hours
    - **Idle timeout**: 2 hours without activity

### Proper Shutdown

To properly end your session:

1. File → Hub Control Panel
2. Click "Stop My Server"
3. Click Logout in upper right

## Essential Commands

### HTCondor

| Command | Purpose |
|---------|---------|
| `condor_submit file.sub` | Submit a job |
| `condor_q` | View your jobs |
| `condor_q -all` | View all jobs |
| `condor_rm jobid` | Remove a job |
| `condor_history` | View completed jobs |

### File Management

| Command | Purpose |
|---------|---------|
| `quota -s` | Check disk quota |
| `du -sh directory` | Check directory size |
| `df -h .` | Check filesystem space |

## Best Practices

1. **Don't run heavy computations on login nodes** - Use HTCondor or JupyterHub
2. **Monitor your quota** - HOME has limited space
3. **Use descriptive job names** - Makes tracking easier
4. **Save your submit files** - Useful for reproducing runs
5. **Check job logs** - Essential for debugging

## Next Steps

- [HTCondor Guide](../services/distributed-computing/htcondor.md) - Master job submission
- [JupyterHub Guide](../services/user-interfaces/jupyterhub.md) - Explore JupyterHub features
- [Storage Guide](../services/storage/index.md) - Manage your data
