# Getting Started with PIC

Welcome to PIC (Port d'Informació Científica). This guide will help you get up and running with our computing infrastructure.

## What is PIC?

PIC is a scientific computing center that provides:

- **High-performance computing** resources through the HTCondor batch system
- **Interactive computing** via JupyterHub with CPU and GPU access
- **Large-scale storage** including disk and tape systems
- **Collaboration tools** like GitLab and CosmoHub

## Prerequisites

Before you begin, ensure you have:

1. **A PIC account** - Request access through your experiment or project
2. **SSH client** - For accessing login machines
3. **Web browser** - For JupyterHub and web-based services

## Quick Start Guide

### Step 1: Log in to PIC

Connect to the login machines via SSH:

```bash
ssh username@ui.pic.es
```

You'll be prompted for your password or use Kerberos authentication.

### Step 2: Explore your environment

Once logged in, you'll have access to:

| Path | Description |
|------|-------------|
| `$HOME` | Your personal home directory (25GB quota) |
| `/nfs/pic.es/user/[letter]/[username]` | Full path to home |
| Project spaces | Experiment-specific storage |
| `/data/[project]/scratch` | Temporary high-performance storage |

### Step 3: Submit your first job

Create a simple submit file `test.sub`:

```bash
executable = /bin/hostname
output = test.out
error = test.err
log = test.log
queue
```

Submit it to HTCondor:

```bash
condor_submit test.sub
```

Monitor your job:

```bash
condor_q
```

## Next Steps

- [Account Setup](account-setup.md) - Configure your environment
- [First Steps](first-steps.md) - Learn the basics of using PIC
- [FAQ](faq.md) - Common questions and answers

## Getting Help

If you need assistance:

1. Check this documentation
2. Review the [FAQ](faq.md)
3. Contact PIC user support
