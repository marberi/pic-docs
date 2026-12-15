# File Systems

Detailed information about PIC's file systems and storage options.

## NFS Storage

### HOME Directory

**Path**: `/nfs/pic.es/user/[first-letter]/[username]`

**Environment**: `$HOME`

| Property | Value |
|----------|-------|
| Default quota | 25 GB (negotiable) |
| Backup | 2 copies + 8-day snapshot history |
| Performance | Standard |
| Retention after closure | 12 months |

Typical contents:
- `.bashrc`, `.profile` configuration
- SSH keys (`~/.ssh/`)
- Personal scripts
- Small notebooks

### Software Area

**Path**: Project-specific

| Property | Value |
|----------|-------|
| Default quota | 50 GB (negotiable) |
| Backup | 2 copies + 8-day snapshot history |
| Performance | High IOPS (optimized for small files) |

For shared software installations within a project.

### Project Storage (Common)

**Path**: `/data/[project]/common`

| Property | Value |
|----------|-------|
| Default quota | 5 TB (negotiable) |
| Backup | 2 copies + 15-day snapshot history |
| Performance | Standard |
| Retention after closure | 30 days |

Access is managed per experiment/project.

## Scratch Storage

**Path**: `/data/[project]/scratch`

| Property | Value |
|----------|-------|
| Default quota | 5 TB |
| Backup | Single copy, **no backup** |
| Performance | High (SSD) |
| Retention after closure | 30 days |

!!! danger "No Backup Protection"
    Scratch storage has no backup protection. Data is stored as a single copy only. Always copy important results to common storage.

### Recommended Use

```bash
# Create a working directory
mkdir -p /data/myproject/scratch/$USER/job_123

# Work there
cd /data/myproject/scratch/$USER/job_123

# Copy results when done
cp results.dat /data/myproject/common/results/
```

## CVMFS

**Path**: `/cvmfs`

CERN Virtual Machine File System provides read-only access to software repositories.

| Property | Value |
|----------|-------|
| Access | Read-only |
| Content | Software distributions |
| Availability | All nodes |

Common repositories:
- `/cvmfs/sft.cern.ch/` - CERN software
- `/cvmfs/atlas.cern.ch/` - ATLAS software
- `/cvmfs/cms.cern.ch/` - CMS software

## External Data (dCache)

Large-volume storage for data requiring remote access.

| Property | Value |
|----------|-------|
| Scale | 100s to 1000s of TB (case-by-case) |
| Architecture | Write-once-read-many (WORM) |
| Protocols | HTTP/WebDAV, XRootD |
| Backup | Single copy default; replication configurable |
| Retention after closure | 30 days |

## Tape Storage

Long-term archival storage for infrequently accessed data.

| Property | Value |
|----------|-------|
| Access frequency | Data accessed ≤1x annually |
| Recommended file size | 10 GB+ per file |
| Location | On-site only |
| Access time | Minutes to hours |
| Backup | Multiple copies available upon request |

!!! tip "Optimize for Tape"
    Bundle small files into large archives (10 GB+) before storing on tape for best performance.

### Checking Tape Status

Verify if a directory uses tape storage:

```bash
grep "" $(cat ".(tags)()")
```

**Tape-backed folder** (NEARLINE):
```
AccessLatency: NEARLINE
RetentionPolicy: CUSTODIAL
```

**Disk-only folder** (ONLINE):
```
AccessLatency: ONLINE
RetentionPolicy: REPLICA
```

### Checking File Locality

Determine where a specific file is stored:

```bash
cat ".(get)(filename)(locality)"
```

Results:
- `ONLINE` - File is on disk, immediately accessible
- `NEARLINE` - File is on tape, needs staging
- `ONLINE_AND_NEARLINE` - File is on both disk and tape

### Staging Files from Tape

Files on tape must be staged (copied to disk) before access:

```bash
# Check locality
cat ".(get)(myfile.dat)(locality)"
# If NEARLINE, staging is needed

# Access will trigger automatic staging
# This may take minutes to hours depending on file size
```

!!! tip "Plan Ahead"
    When working with tape data, check file locality in advance and allow time for staging.

## Storage Environment Variables

| Variable | Description |
|----------|-------------|
| `$HOME` | Home directory |
| `$USER` | Username |
| `$SCRATCH` | Scratch directory (if set) |

## Permission Management

### File Permissions

```bash
# View permissions
ls -la file

# Change permissions
chmod 644 file      # rw-r--r--
chmod 755 script.sh # rwxr-xr-x

# Change ownership (if allowed)
chown user:group file
```

### Group Access

```bash
# Add group read access
chmod g+r file

# Add group write access to directory
chmod g+w directory/

# Set group for new files
chmod g+s directory/
```

## Backup and Recovery

### What's Backed Up

| Storage | Backup | Snapshots |
|---------|--------|-----------|
| HOME | 2 copies | 8-day history |
| Software Area | 2 copies | 8-day history |
| Project Common | 2 copies | 15-day history |
| Project Scratch | Single copy | None |
| External Data | Configurable | None |
| Tape | Multiple copies available | N/A |

### Requesting File Recovery

If you accidentally delete important files from backed-up storage, contact PIC support with:
- Full file path
- Approximate deletion time
- File importance

## Quota Management

### Check Current Usage

```bash
# Overall quota
quota -s

# Specific directory size
du -sh /path/to/directory

# Detailed breakdown
du -sh ~/* | sort -h
```

### Requesting Quota Increase

Contact your experiment coordinator or PIC support with:
- Current usage
- Justification for increase
- Expected data growth

## Performance Considerations

### I/O Best Practices

1. **Use scratch for temporary files** - Better performance
2. **Avoid many small files** - Batch operations when possible
3. **Use parallel I/O** - For large data processing
4. **Copy to local** - For intensive read operations

### File Format Recommendations

| Use Case | Recommended Format |
|----------|-------------------|
| Tabular data | Parquet, HDF5 |
| Arrays | HDF5, NumPy NPZ |
| General | Compressed tar |
| Images | Standard formats |

## Troubleshooting

### "Disk quota exceeded"

1. Check quota: `quota -s`
2. Find large files: `du -sh ~/* | sort -h`
3. Clean up or move data

### "Permission denied"

1. Check file permissions: `ls -la file`
2. Check group membership: `groups`
3. Request access if needed

### Slow File Access

1. Check if file is on tape: `cat ".(get)(file)(locality)"`
2. Consider copying to scratch
3. Check storage system status

## Related Documentation

- [Data Transfer](data-transfer.md) - Moving data
- [HTCondor](../distributed-computing/htcondor.md) - Job file transfer
- [Data Management Policy](https://www.pic.es/policies/data-management-policy/) - Official PIC data policy
