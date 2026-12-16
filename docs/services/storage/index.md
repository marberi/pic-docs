# Storage

PIC provides multiple storage systems optimized for different use cases, from personal home directories to large-scale tape archives.

```mermaid
flowchart TB
    subgraph User Access
        UI[Login Nodes]
        JH[JupyterHub]
        WN[Worker Nodes]
    end

    subgraph Storage Systems
        HOME[HOME\n25 GB]
        COMMON[Project Common\n5 TB]
        SCRATCH[Project Scratch\n5 TB]
        DCACHE[dCache\n100s TB]
        TAPE[Tape Archive\n41 PB]
    end

    UI --> HOME
    UI --> COMMON
    UI --> SCRATCH
    JH --> HOME
    JH --> COMMON
    JH --> SCRATCH
    WN --> COMMON
    WN --> SCRATCH
    WN --> DCACHE
    DCACHE <--> TAPE

    style HOME fill:#e8f5e9,stroke:#388E3C,color:#2E7D32
    style COMMON fill:#e3f2fd,stroke:#1976D2,color:#1565C0
    style SCRATCH fill:#fff3e0,stroke:#F57C00,color:#E65100
    style DCACHE fill:#f3e5f5,stroke:#7B1FA2,color:#6A1B9A
    style TAPE fill:#eceff1,stroke:#546E7A,color:#37474F
```

## Storage Systems Overview

| Storage | Purpose | Default Quota | Backup |
|---------|---------|---------------|--------|
| HOME | Personal files, configs | 25 GB | Yes (2 copies + 8-day snapshots) |
| Project Common | Shared experiment data | 5 TB | Yes (2 copies + 15-day snapshots) |
| Project Scratch | Temporary processing | 5 TB | No |
| External Data (dCache) | Large-scale I/O | Case-by-case | Configurable |
| Tape Archive | Long-term storage | Per-project | Multiple copies available |

## Directory Structure

```
/nfs/pic.es/user/
└── [first-letter]/
    └── [username]/              # HOME directory

/data/[project]/
├── common/                      # Shared project storage
└── scratch/                     # High-performance temporary storage

/cvmfs/                          # Read-only software repository
```

## Storage Types

### HOME Directory

**Path**: `$HOME` or `/nfs/pic.es/user/[letter]/[username]`

| Property | Value |
|----------|-------|
| Default quota | 25 GB (negotiable) |
| Backup | 2 copies + 8-day snapshot history |
| Retention after account closure | 12 months |

Best for:
- Source code and configuration files
- Small scripts
- Personal notebooks
- SSH keys

### Project Storage (Common)

**Path**: `/data/[project]/common`

| Property | Value |
|----------|-------|
| Default quota | 5 TB (negotiable) |
| Backup | 2 copies + 15-day snapshot history |
| Retention after group closure | 30 days |

Best for:
- Shared datasets
- Code repositories
- Collaborative work
- Experiment data

### Project Scratch

**Path**: `/data/[project]/scratch`

| Property | Value |
|----------|-------|
| Default quota | 5 TB |
| Backup | Single copy, **no backup protection** |
| Retention after group closure | 30 days |

Best for:
- Temporary processing
- Intermediate results
- Large temporary files
- Performance-critical I/O

!!! warning "Scratch Has No Backup"
    Data on scratch is stored as a single copy with no backup protection. Always copy important results to common storage.

### External Data (dCache)

For large-volume data requiring remote access.

| Property | Value |
|----------|-------|
| Scale | 100s to 1000s of TB (case-by-case) |
| Architecture | Write-once-read-many (WORM) |
| Protocols | HTTP/WebDAV, XRootD |
| Backup | Single copy default; replication configurable |
| Retention after group closure | 30 days |

Best for:
- Large input/output datasets
- Data requiring remote access
- Experiment data distribution

### Tape Archive

For long-term storage of infrequently accessed data.

| Property | Value |
|----------|-------|
| Access frequency | Data accessed ≤1x annually |
| Recommended file size | 10 GB+ per file |
| Location | On-site only |
| Backup | Multiple copies available upon request |

Best for:
- Archival data
- Raw data preservation
- Infrequently accessed large datasets

!!! tip "Optimize for Tape"
    Tape storage works best with large files (10 GB+). Consider bundling small files into archives before storing on tape.

See [File Systems](filesystems.md) for tape access details.

## Quotas

### Checking Your Quota

```bash
quota -s
```

### Default Quotas

| Storage | Default | Negotiable |
|---------|---------|------------|
| HOME | 25 GB | Yes |
| Project Common | 5 TB | Yes |
| Project Scratch | 5 TB | Yes |
| Software Area | 50 GB | Yes |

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

## User Responsibilities

Users are responsible for:

- **Determining backup needs** - Assess which data requires protection
- **Access control** - Configure appropriate permissions for shared data
- **Version control** - Maintain versioning for important files
- **Data extraction** - Extract data within retention windows before account/group closure

!!! warning "Retention Deadlines"
    After account closure, HOME data is retained for 12 months. After group closure, project data is retained for only 30 days. Extract important data before these deadlines.

## Best Practices

### Where to Store What

| Data Type | Recommended Location |
|-----------|---------------------|
| Config files | HOME |
| Personal scripts | HOME |
| Shared data | Project Common |
| Processing temp files | Scratch |
| Large datasets | Project Common or dCache |
| Archives (infrequent access) | Tape |

### Avoid Common Issues

1. **Don't fill HOME** - Keep large data in project storage
2. **Don't rely on scratch** - No backup protection
3. **Monitor quotas** - Check regularly with `quota -s`
4. **Clean up** - Remove unneeded files
5. **Use large files for tape** - Bundle small files into 10 GB+ archives

## Quick Reference

### Check Disk Usage

```bash
# Your quota
quota -s

# Directory size
du -sh directory/

# Filesystem space
df -h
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
- [Data Management Policy](https://www.pic.es/policies/data-management-policy/) - Official PIC data policy
