# Login Machines

The login machines at **ui.pic.es** are the primary access point to PIC's computing infrastructure.

## Overview

Login machines provide interactive SSH access for:

- Submitting and managing HTCondor jobs
- Developing and testing submission scripts
- Accessing file systems (HOME, project spaces, scratch, CVMFS)
- Reviewing job outputs and logs
- Data transfers

## Connecting

### Basic SSH Connection

```bash
ssh username@ui.pic.es
```

### SSH Configuration

Add to your `~/.ssh/config` for easier access:

```
Host pic
    HostName ui.pic.es
    User your_username
    ForwardAgent yes
    ServerAliveInterval 60
    ServerAliveCountMax 3
```

Then connect with:
```bash
ssh pic
```

### X11 Forwarding

For graphical applications:

```bash
ssh -X username@ui.pic.es
```

Or add to SSH config:
```
Host pic
    HostName ui.pic.es
    User your_username
    ForwardX11 yes
```

## Available Resources

Once connected, you have access to:

### File Systems

| Path | Purpose |
|------|---------|
| `$HOME` | Personal directory (25GB quota) |
| `/nfs/pic.es/user/[letter]/[user]` | Full HOME path |
| `/data/[project]/common` | Project storage |
| `/data/[project]/scratch` | High-performance temporary storage |
| `/cvmfs` | Read-only software repository |

### Computing Resources

From login nodes, you can:

- Submit jobs to **HTCondor** batch system
- Use **Dask** for parallel Python computing
- Access **Spark** for big data processing
- Connect to **JupyterHub** sessions

## Usage Guidelines

!!! danger "Important Restrictions"
    Login nodes are shared resources. **Do not run compute-intensive tasks directly on them.**

### Allowed Activities

- Job submission and monitoring
- File operations (copying, organizing)
- Code editing and compilation
- Brief testing and debugging
- Data transfers

### Prohibited Activities

- Long-running computations
- Memory-intensive processing
- CPU-intensive calculations
- Large parallel operations

**All heavy computing must go through HTCondor or JupyterHub.**

## Essential Commands

### HTCondor Job Management

```bash
# Submit a job
condor_submit job.sub

# Check your jobs
condor_q

# Check all jobs
condor_q -all

# Remove a job
condor_rm jobid

# View completed jobs
condor_history
```

### File Management

```bash
# Check quota
quota -s

# Check directory size
du -sh directory/

# List files with details
ls -lah
```

### Session Management

```bash
# Check Kerberos ticket
klist

# Renew ticket
kinit -R

# Get new ticket
kinit_pic
```

## Kerberos Authentication

PIC uses Kerberos for secure authentication.

### Ticket Lifetime

| Property | Value |
|----------|-------|
| Initial validity | 24 hours |
| Maximum renewable | 5 days |
| Auto-generated | Via SSH login |

### Managing Tickets

```bash
# Check ticket status
klist

# Renew existing ticket
kinit -R

# Get new ticket (web authentication)
kinit_pic
```

## Troubleshooting

### Connection Issues

**SSH connection refused:**
- Check if you're on the correct network
- Verify your username
- Ensure your account is active

**Connection timeout:**
- Add `ServerAliveInterval 60` to SSH config
- Check your network connection

### Authentication Issues

**Kerberos ticket expired:**
```bash
# Renew if within window
kinit -R

# Otherwise get new ticket
kinit_pic
```

**Permission denied:**
- Verify your username
- Check password
- Ensure account is active

### Session Issues

**Session freezes:**
- May be network issue - try reconnecting
- Use `~.` to force disconnect SSH

**Can't run programs:**
- Check if software module is loaded
- Verify file permissions

## Best Practices

1. **Use SSH keys** - More secure and convenient than passwords
2. **Configure SSH** - Add settings to `~/.ssh/config`
3. **Don't run heavy jobs** - Use HTCondor
4. **Monitor your quota** - Regularly check usage
5. **Keep tickets valid** - Renew before expiry

## Related Documentation

- [HTCondor](../distributed-computing/htcondor.md) - Batch job submission
- [JupyterHub](jupyterhub.md) - Web-based notebooks
- [Storage](../storage/index.md) - File system details
