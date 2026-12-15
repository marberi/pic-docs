# Account Setup

This guide covers setting up your PIC account and configuring your environment.

## Account Types

### PIC Account
Your main PIC account provides access to:

- Login machines (`ui.pic.es`)
- HTCondor batch system
- JupyterHub (`jupyter.pic.es`)
- GitLab (`gitlab.pic.es`)
- Storage systems

### CosmoHub Account

!!! warning "Separate Registration Required"
    CosmoHub currently requires separate registration. Even with a PIC account, you must register separately at [cosmohub.pic.es](https://cosmohub.pic.es). Work is ongoing to unify authentication.

## SSH Configuration

### Basic SSH Access

Connect to PIC login machines:

```bash
ssh username@ui.pic.es
```

### Recommended SSH Configuration

Add to your `~/.ssh/config`:

```
Host pic
    HostName ui.pic.es
    User your_username
    ForwardAgent yes
    ServerAliveInterval 60
```

Then connect simply with:

```bash
ssh pic
```

### SSH Key Setup

1. Generate an SSH key pair (if you don't have one):
   ```bash
   ssh-keygen -t ed25519 -C "your_email@example.com"
   ```

2. Copy your public key to PIC:
   ```bash
   ssh-copy-id username@ui.pic.es
   ```

## Kerberos Authentication

PIC uses Kerberos for authentication in many services.

### Ticket Properties

- **Validity**: 24 hours
- **Renewable**: Up to 5 days
- **Auto-generated**: Via SSH login

### Managing Tickets

Check your ticket status:
```bash
klist
```

Renew an existing ticket:
```bash
kinit -R
```

Get a new ticket (requires web authentication):
```bash
kinit_pic
```

## Environment Configuration

### Shell Configuration

PIC uses bash as the default shell. Common environment customizations can be added to `~/.bashrc`:

```bash
# Example .bashrc additions
alias sq='condor_q'
alias sqa='condor_q -all'

# Add custom paths
export PATH=$PATH:$HOME/bin
```

### Module System

Some software is available through environment modules:

```bash
# List available modules
module avail

# Load a module
module load python/3.10

# Unload a module
module unload python/3.10
```

## Storage Quotas

### Default Quotas

| Storage Type | Default Quota |
|--------------|---------------|
| HOME | 25 GB |
| Project Space | Varies by project |
| Scratch | No quota (temporary) |

### Checking Usage

Check your quota status:

```bash
quota -s
```

!!! tip
    If you encounter "Disk quota exceeded" errors, check your HOME usage and consider moving large files to project storage.

## Next Steps

- [First Steps](first-steps.md) - Start using PIC services
- [Login Machines](../services/user-interfaces/login-machines.md) - Learn about login nodes
- [JupyterHub](../services/user-interfaces/jupyterhub.md) - Access JupyterHub
