# Data Transfer

Methods for transferring data to and from PIC computing infrastructure.

## Transfer Methods Overview

| Method | Best For | Speed |
|--------|----------|-------|
| SCP/SFTP | Small files | Moderate |
| rsync | Synchronization | Moderate |
| GridFTP | Large files | Fast |
| BBCP | Very large files | Very fast |
| Web (CosmoHub) | Cosmological data | Via browser |

## SCP/SFTP

### Basic SCP

Upload to PIC:
```bash
scp localfile.txt username@ui.pic.es:~/
scp -r local_directory username@ui.pic.es:~/
```

Download from PIC:
```bash
scp username@ui.pic.es:~/remotefile.txt ./
scp -r username@ui.pic.es:~/remote_directory ./
```

### SFTP Interactive

```bash
sftp username@ui.pic.es
```

SFTP commands:
```
ls              # List remote files
lls             # List local files
cd directory    # Change remote directory
lcd directory   # Change local directory
get file        # Download file
put file        # Upload file
mget *.txt      # Download multiple files
mput *.dat      # Upload multiple files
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
scp file pic:~/
```

## rsync

rsync is ideal for synchronizing directories and resuming interrupted transfers.

### Basic Synchronization

Upload:
```bash
rsync -avz local_directory/ username@ui.pic.es:~/remote_directory/
```

Download:
```bash
rsync -avz username@ui.pic.es:~/remote_directory/ local_directory/
```

### Useful Options

| Option | Description |
|--------|-------------|
| `-a` | Archive mode (preserves permissions, times) |
| `-v` | Verbose output |
| `-z` | Compress during transfer |
| `-P` | Progress and partial (resume) |
| `--delete` | Delete files not in source |
| `-n` | Dry run (show what would happen) |

### Common Patterns

**Sync with progress and resume:**
```bash
rsync -avzP local/ username@ui.pic.es:~/remote/
```

**Preview changes (dry run):**
```bash
rsync -avzn local/ username@ui.pic.es:~/remote/
```

**Mirror exactly (delete extra files):**
```bash
rsync -avz --delete local/ username@ui.pic.es:~/remote/
```

**Exclude files:**
```bash
rsync -avz --exclude='*.tmp' --exclude='.git/' local/ remote/
```

## GridFTP

For large-scale data transfers, GridFTP provides high-performance parallel transfers.

### Prerequisites

- Valid X509 certificate
- GridFTP client installed

### Basic Usage

```bash
# Generate proxy
grid-proxy-init

# Transfer
globus-url-copy file:///local/path gsiftp://gridftp.pic.es/remote/path
```

## Large File Considerations

### Compression

Compress before transfer for text-based data:
```bash
# Compress
tar -czvf archive.tar.gz directory/

# Transfer
scp archive.tar.gz username@ui.pic.es:~/

# Extract on remote
ssh username@ui.pic.es "tar -xzvf ~/archive.tar.gz"
```

### Splitting Large Files

For very large files:
```bash
# Split
split -b 1G largefile.dat largefile_

# Transfer parts
scp largefile_* username@ui.pic.es:~/

# Reassemble on remote
ssh username@ui.pic.es "cat largefile_* > largefile.dat"
```

### Resuming Interrupted Transfers

rsync automatically handles resume:
```bash
rsync -avzP large_file username@ui.pic.es:~/
# If interrupted, run the same command again
```

## Transfer Within PIC

### Between Storage Systems

```bash
# From HOME to project
cp -r ~/data /nfs/pic.es/myexperiment/project/

# To scratch
cp large_file.dat /scratch/$USER/

# Back from scratch
cp /scratch/$USER/results.dat ~/results/
```

### Best Practices

1. **Use scratch for staging** - Copy data to scratch before intensive processing
2. **Clean up after** - Remove temporary copies when done
3. **Use rsync for large directories** - Better than cp for many files

## HTCondor File Transfer

HTCondor can transfer files to/from worker nodes.

### Input Files

```
# Submit file
transfer_input_files = data.csv, script.py, config/
```

### Output Files

```
transfer_output_files = results.csv, output/
```

### Transfer Options

```
# Rename during transfer
transfer_output_remaps = "output.txt=results/output_$(ClusterId).txt"

# Transfer executable
+transfer_exec = true
```

## Best Practices

### Before Transfer

1. **Compress if appropriate** - Text files compress well
2. **Check available space** - `quota -s` on remote
3. **Use screen/tmux** - For long transfers

### During Transfer

1. **Monitor progress** - Use `-P` flag
2. **Check network** - Transfers may fail on unstable connections

### After Transfer

1. **Verify integrity** - Compare file sizes or checksums
2. **Clean up** - Remove source copies if no longer needed

### Checksum Verification

Generate checksums:
```bash
# Local
md5sum file > file.md5

# Remote
ssh username@ui.pic.es "md5sum ~/file"

# Compare
```

Or use sha256:
```bash
sha256sum file
```

## Troubleshooting

### Transfer is Slow

- Check network connection
- Try compression (`-z` with rsync)
- Use different transfer method
- Transfer during off-peak hours

### Transfer Interrupted

With rsync:
```bash
# Just run the same command again
rsync -avzP ...
```

With scp (no built-in resume):
```bash
# Use rsync instead for large files
```

### Permission Denied

- Check destination directory permissions
- Verify group membership
- Check quota

### "No space left on device"

- Check quota: `quota -s`
- Clean up unnecessary files
- Use different storage location

## Related Documentation

- [File Systems](filesystems.md) - Storage locations
- [HTCondor](../distributed-computing/htcondor.md) - Job file transfer
- [CosmoHub](../other/cosmohub.md) - Web-based data access
