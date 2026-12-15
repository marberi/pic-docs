# Frequently Asked Questions

## Account & Access

### How do I get a PIC account?
Contact your experiment or project coordinator. They will request an account on your behalf through the official process.

### I forgot my password. How do I reset it?
Contact PIC user support to request a password reset.

### Why can't I log in to CosmoHub with my PIC credentials?
CosmoHub currently requires separate registration. Register at [cosmohub.pic.es](https://cosmohub.pic.es) even if you have a PIC account.

### My SSH connection keeps timing out. What can I do?
Add these settings to your `~/.ssh/config`:
```
Host pic
    HostName ui.pic.es
    ServerAliveInterval 60
    ServerAliveCountMax 3
```

### How much do PIC services cost?
PIC assesses service costs annually. See the [pricing information](https://www.pic.es/costs/) for current rates and cost recovery details.

## HTCondor Jobs

### Why is my job stuck in idle state?
Several possible reasons:

1. **Insufficient resources available** - Your requirements may be hard to satisfy
2. **High demand** - Other jobs with higher priority are running

Diagnose with:
```bash
condor_q -better-analyze jobid
```

### My job was held. What does that mean?
Check the hold reason:
```bash
condor_q -hold jobid
```

Common reasons:

| Hold Reason | Cause | Solution |
|-------------|-------|----------|
| Walltime exceeded | Job ran longer than flavour allows | Use longer flavour or optimize code |
| Memory exceeded | Used more memory than requested | Request more memory |
| Disk quota exceeded | Exceeded disk space | Clean up files or request more disk |

Release a held job:
```bash
condor_release jobid
```

### How do I request GPU resources?
Add to your submit file:
```
request_gpus = 1
```

### What's the maximum walltime for a job?
Depends on the job flavour:

| Flavour | Walltime | Priority |
|---------|----------|----------|
| short | 3 hours | Highest |
| medium (default) | 48 hours | Normal |
| long | 96 hours | Lowest |

Set with: `+flavour = "long"`

### How many jobs can I submit?
- Maximum total jobs: 5,000
- Maximum per submission: 2,500

## JupyterHub

### Why do I get a 504 Gateway Timeout?
Possible causes:

1. **Previous session issues** - Try clearing workspaces:
   ```bash
   rm -rf ~/.jupyter/lab/workspaces/*
   ```
2. **Resource allocation timeout** - Try again in a few minutes

### Why does my JupyterHub session stop unexpectedly?
- Sessions timeout after **2 hours of inactivity**
- Maximum session duration is **48 hours**

### My conda environment is very slow. Why?
Conda environments on network storage can be slow. Store environments on SSD:
```bash
# Use local storage for conda
export CONDA_ENVS_PATH=/data/[project]/scratch/$USER/conda/envs
```

### How do I install custom packages?
Create a virtual environment:
```bash
python -m venv ~/myenv
source ~/myenv/bin/activate
pip install package_name
```

Register as a Jupyter kernel:
```bash
pip install ipykernel
python -m ipykernel install --user --name=myenv
```

## Storage

### I'm getting "Disk quota exceeded" errors. What do I do?
1. Check your quota:
   ```bash
   quota -s
   ```
2. Find large files:
   ```bash
   du -sh ~/* | sort -h
   ```
3. Move large data to project storage
4. Clean up temporary files

### Where should I store large datasets?
- **Project storage**: For shared data (`/data/[project]/common`)
- **Scratch**: For temporary processing (`/data/[project]/scratch`)
- **HOME**: Only for small files and configurations

### How do I check if a file is on tape?
```bash
cat ".(get)(filename)(locality)"
```
- `ONLINE`: File is on disk
- `NEARLINE`: File is on tape (needs staging)

## Software & Environment

### Why doesn't my CentOS 7 application work?
Default OS changed to AlmaLinux 9 in March 2024. Use Apptainer containers for legacy compatibility:

```
+SingularityImage = "/opt/apptainer-images/pic-centos7.sif"
```

### How do I use ROOT in JupyterHub?
ROOT requires special environment setup. Add to your notebook:
```python
import os
os.environ['PATH'] = '/cvmfs/sft.cern.ch/lcg/releases/ROOT/6.28.00/x86_64-centos7-gcc11-opt/bin:' + os.environ['PATH']
```

### Where can I find installed software?
Check CVMFS:
```bash
ls /cvmfs/sft.cern.ch/lcg/releases/
```

## Kerberos

### My Kerberos ticket expired. How do I renew it?
```bash
# Renew existing ticket (if still valid)
kinit -R

# Get a new ticket
kinit_pic
```

### How long are Kerberos tickets valid?
- Initial validity: 24 hours
- Maximum renewable: 5 days

## Still Need Help?

If your question isn't answered here:

1. Check the relevant service documentation
2. Search this documentation site
3. Contact PIC support: [pic.es/help](https://www.pic.es/help/)
