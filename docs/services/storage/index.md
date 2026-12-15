# Storage

PIC provides multiple storage systems optimized for different use cases, from personal home directories to large-scale tape archives.

## Storage Systems Overview

| Storage | Purpose | Quota | Performance |
|---------|---------|-------|-------------|
| HOME | Personal files, configs | 25 GB | Standard |
| Project | Shared experiment data | Varies | Standard |
| Scratch | Temporary processing | No quota | High |
| Tape | Long-term archive | Varies | Slow access |

## Directory Structure

```
/nfs/pic.es/
├── user/
│   └── [first-letter]/
│       └── [username]/          # HOME directory
└── [experiment]/
    └── [project]/               # Project storage

/scratch/                         # High-speed temporary storage

/cvmfs/                           # Read-only software repository
```

## Storage Types

### HOME Directory

**Path**: `$HOME` or `/nfs/pic.es/user/[letter]/[username]`

- Personal files and configurations
- 25 GB default quota
- Backed up
- Persistent

Best for:
- Configuration files
- Small scripts
- Personal notebooks
- SSH keys

### Project Storage

**Path**: `/nfs/pic.es/[experiment]/[project]`

- Shared with team members
- Quota varies by project
- Persistent
- May be backed up

Best for:
- Shared datasets
- Code repositories
- Collaborative work
- Experiment data

### Scratch Storage

**Path**: `/scratch`

- High-performance storage
- No quota limits
- **Not persistent** - files may be purged
- Not backed up

Best for:
- Temporary processing
- Intermediate results
- Large temporary files
- Performance-critical I/O

!!! warning "Scratch is Temporary"
    Data on scratch is not guaranteed to persist. Always copy important results to permanent storage.

### Tape Storage

Large datasets can be stored on tape for long-term archival.

- Very large capacity
- Slow access (requires staging)
- Best for infrequently accessed data

See [File Systems](filesystems.md) for tape access details.

## Quotas

### Checking Your Quota

```bash
quota -s
```

### Default Quotas

| Storage | Default |
|---------|---------|
| HOME | 25 GB |
| Project | Varies |
| Scratch | Unlimited |

### When You Exceed Quota

Symptoms:
- "Disk quota exceeded" errors
- Write operations fail
- JupyterHub Error 500

Solutions:
1. Identify large files:
   ```bash
   du -sh ~/* | sort -h
   ```
2. Move data to project storage
3. Clean up temporary files
4. Request quota increase if needed

## Best Practices

### Where to Store What

| Data Type | Recommended Location |
|-----------|---------------------|
| Config files | HOME |
| Personal scripts | HOME |
| Shared data | Project storage |
| Processing temp files | Scratch |
| Large datasets | Project storage |
| Archives | Tape |

### Avoid Common Issues

1. **Don't fill HOME** - Keep large data in project storage
2. **Don't rely on scratch** - It's temporary
3. **Monitor quotas** - Check regularly
4. **Clean up** - Remove unneeded files

## Quick Reference

### Check Disk Usage

```bash
# Your quota
quota -s

# Directory size
du -sh directory/

# Filesystem space
df -h /nfs/pic.es/
```

### Find Large Files

```bash
# In home directory
du -sh ~/* | sort -h

# Find files over 1GB
find ~ -size +1G -type f
```

## Next Steps

- [File Systems](filesystems.md) - Detailed file system information
- [Data Transfer](data-transfer.md) - Moving data to/from PIC
