# HTCondor

<img src="../../assets/htcondor-logo.png" alt="HTCondor" style="height: 50px; margin-bottom: 15px;">

HTCondor is PIC's production batch system for job scheduling. It uses ClassAds technology to match workload requests with available resources.

## Overview

HTCondor operates on a fair-share principle, ensuring groups receive resources proportional to their quotas.

### How It Works

```mermaid
flowchart LR
    A[User] -->|condor_submit| B[Scheduler]
    B -->|queue| C[Central Manager]
    C -->|match| D[Worker Nodes]
    D -->|results| A

    style A fill:#e3f2fd,stroke:#1976D2,color:#1565C0
    style B fill:#e8f5e9,stroke:#388E3C,color:#2E7D32
    style C fill:#fff3e0,stroke:#F57C00,color:#E65100
    style D fill:#fce4ec,stroke:#C2185B,color:#AD1457
```

1. Users submit jobs from User Interfaces
2. Jobs are queued in the scheduler (schedd)
3. Central Manager matches jobs to Worker Nodes
4. Results are transferred back to the user

!!! info "Resource/Time Tradeoff"
    There is a strong correlation between requested resources and queue time. Request only what you need.

## Quick Start

### Minimal Submit File

```
executable = script.sh
queue
```

### Recommended Submit File

```
executable = script.sh
arguments = -c 1 -t 60

output = output.$(ClusterId).$(ProcId).txt
error = error.$(ClusterId).$(ProcId).txt
log = job.log

request_cpus = 1
request_memory = 2 GB
request_disk = 15 GB

queue
```

### Basic Workflow

```bash
# Submit job
condor_submit job.sub

# Monitor
condor_q

# Remove if needed
condor_rm jobid
```

!!! tip "Using Python in Jobs"
    For Python jobs, activate your virtual environment in the job script. See [Python Environments](../software/python-environments.md) for setup instructions.

## Resource Requests

### Default Allocation

| Resource | Default per Job |
|----------|-----------------|
| CPU | 1 core |
| Memory | 2 GB |
| Disk | 15 GB |

### Requesting Resources

```
request_cpus = 8
request_memory = 4 GB
request_disk = 30 GB
```

### GPU Resources

78 GPUs available (Tesla V100, RTX 4000 Ada, L40S):

```
request_gpus = 1
```

## Job Flavours (Walltime)

Flavours control maximum job runtime:

| Flavour | Walltime | Priority |
|---------|----------|----------|
| `short` | 3 hours | Highest |
| `medium` | 48 hours | Normal (default) |
| `long` | 96 hours | Lowest |

Set in submit file:
```
+flavour = "short"
```

!!! tip
    Use the shortest flavour that fits your job for faster scheduling.

## Job Variables

### Automatic Variables

| Variable | Description |
|----------|-------------|
| `$(ClusterId)` | Unique cluster ID |
| `$(ProcId)` | Process ID within cluster (0-based) |
| `$(ClusterId).$(ProcId)` | Full unique job ID |

### Using Variables

```
executable = script.sh
output = results/job.$(ClusterId).$(ProcId).out
error = results/job.$(ClusterId).$(ProcId).err
log = logs/job.$(ClusterId).log
queue 10
```

## Advanced Submission

### Queue Multiple Jobs

**Simple repetition:**
```
queue 5
```

**From a list:**
```
queue arg1,arg2 from list.txt
```

Where `list.txt` contains:
```
value1,value2
value3,value4
```

**From patterns:**
```
queue filename matching files *.dat
```

**Inline list:**
```
queue arg1 in (10 15 5 20)
```

### File Transfer

```
# Transfer specific output files
transfer_output_files = outputfile.txt, results/

# Rename files during transfer
transfer_output_remaps = "file.txt=outputs/renamed.txt"

# Transfer executable to worker node
+transfer_exec = true
```

### Environment Variables

```
# Set environment
environment = "PATH=$ENV(PATH);SOFT_DIR=/software/dteam/"

# Or use getenv to inherit
getenv = true
```

## DAGMan Workflows

For jobs with dependencies, use DAGMan (Directed Acyclic Graph Manager).

### Basic DAG

Create `workflow.dag`:
```
JOB A jobA.sub
JOB B jobB.sub
JOB C jobC.sub

PARENT A CHILD B
PARENT B CHILD C
```

Submit:
```bash
condor_submit_dag workflow.dag
```

### DAG with Scripts

```
JOB A jobA.sub
JOB B jobB.sub

PARENT A CHILD B

# Run script after A completes
SCRIPT POST A cleanup.sh

# Run script before B starts
SCRIPT PRE B setup.sh
```

### Monitoring DAGs

```bash
htcondor dag status dagid
condor_q -dag
```

## Containers

### Apptainer (Recommended)

Apptainer (successor to Singularity) provides containerized environments:

```
+SingularityImage = "/opt/apptainer-images/pic-centos7.sif"
```

### Building Containers

Convert Docker images:
```bash
apptainer build myimage.sif docker://python:3.10-slim
```

### Legacy CentOS 7 Support

Since March 2024, default OS is AlmaLinux 9. For CentOS 7 compatibility:

```
+SingularityImage = "/opt/apptainer-images/pic-centos7.sif"
```

## Monitoring Commands

### condor_q

View your jobs:
```bash
condor_q                              # Your jobs
condor_q -all                         # All jobs
condor_q -hold                        # Held jobs
condor_q -const "RequestCpus > 1"    # Filter by requirements
```

Analyze idle jobs:
```bash
condor_q -analyze jobid
condor_q -better-analyze jobid       # Detailed analysis
```

### condor_status

View cluster state:
```bash
condor_status                         # All slots
condor_status -avail                  # Available slots
condor_status -compact                # Summary view
```

### Other Commands

| Command | Purpose |
|---------|---------|
| `condor_wait job.log` | Wait for job completion |
| `condor_history` | View completed jobs |
| `condor_tail jobid` | View output during execution |
| `condor_ssh_to_job jobid` | SSH to running job |
| `condor_release jobid` | Release held job |
| `condor_hold jobid` | Hold a job |

### htcondor Unified Interface

Modern unified command interface:
```bash
htcondor job submit file.sub
htcondor job status jobid
htcondor dag status dagid
```

## Common Hold Reasons

| Hold Reason | Cause | Solution |
|-------------|-------|----------|
| Walltime exceeded | Job ran longer than flavour allows | Use longer flavour |
| Memory exceeded | Used more memory than requested | Request more memory |
| CPU overuse | Used more cores than requested | Request more CPUs |
| Excessive restarts | Over 15 resets | Check quota/disk space |

Release a held job:
```bash
condor_release jobid
```

## Accounting & Priority

### Automatic Group Assignment

Your primary user group becomes your Accounting Group automatically.

### Override Accounting Group

```
+experiment = "virgo"
```

### User Priority

Higher value = higher priority within your group:
```
+PriorityValue = 10
```

## Large-Scale Submissions

### Submission Limits

| Limit | Value |
|-------|-------|
| Maximum total jobs | 5,000 |
| Maximum per submission | 2,500 |

### Late Materialization

For very large submissions, limit concurrent jobs:

```
max_materialize = 100     # Limit jobs in queue
max_idle = 50             # Limit idle jobs
```

This submits jobs on-demand rather than all at once.

## Kerberos Authentication

Kerberos tickets are generated automatically via SSH.

| Property | Value |
|----------|-------|
| Validity | 24 hours |
| Renewable | Up to 5 days |

Renew:
```bash
kinit -R          # Renew existing
kinit_pic         # Get new (web auth)
```

## Example Submit Files

### Basic Python Script

```
universe = vanilla
executable = /usr/bin/python3
arguments = myscript.py

transfer_input_files = myscript.py, data.csv
transfer_output_files = results.csv

output = job.$(ClusterId).out
error = job.$(ClusterId).err
log = job.log

request_cpus = 1
request_memory = 4 GB

queue
```

### GPU Job

```
universe = vanilla
executable = train.sh

request_gpus = 1
request_memory = 16 GB

+flavour = "long"

output = train.$(ClusterId).out
error = train.$(ClusterId).err
log = train.log

queue
```

### Parameter Sweep

```
universe = vanilla
executable = simulate.sh
arguments = $(param)

output = results/job.$(ClusterId).$(ProcId).out
error = results/job.$(ClusterId).$(ProcId).err
log = sweep.log

request_cpus = 1
request_memory = 2 GB

queue param in (0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8 0.9 1.0)
```

### Container Job

```
universe = vanilla
executable = analysis.sh

+SingularityImage = "/opt/apptainer-images/pic-centos7.sif"

output = job.out
error = job.err
log = job.log

queue
```

## Troubleshooting

### Job Stays Idle

```bash
condor_q -better-analyze jobid
```

Common causes:
- Requested resources too high
- No matching slots available
- Cluster busy

### Job Held

```bash
condor_q -hold -af HoldReason
```

After fixing the issue:
```bash
condor_release jobid
```

### Job Failed

Check error output:
```bash
cat job.err
```

Check job history:
```bash
condor_history -l jobid
```

## Migration from PBS/Torque

| Torque/PBS | HTCondor |
|------------|----------|
| `qsub` | `condor_submit` |
| `qdel` | `condor_rm` |
| `qstat` | `condor_q` |
| `qhold` | `condor_hold` |
| `qrls` | `condor_release` |

Key differences:
- HTCondor has no static queues
- Uses dynamic matching and flavour-based walltime
- ClassAds for requirements specification

## Related Documentation

- [Dask](dask.md) - For Python parallel computing
- [JupyterHub](../user-interfaces/jupyterhub.md) - Run notebooks as batch jobs
- [Storage](../storage/index.md) - Data management
