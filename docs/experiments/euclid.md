# Euclid

Euclid is an ESA space mission designed to explore the dark Universe. PIC serves as a Science Data Centre (SDC) for the Euclid collaboration.

## Overview

The Euclid mission aims to:

- Map the geometry of the dark Universe
- Investigate dark energy and dark matter
- Create a 3D map of the Universe

**Launch**: July 2023
**Mission duration**: 6+ years
**Survey area**: ~15,000 square degrees

## PIC's Role

PIC is one of the Euclid Science Data Centres (SDC-ES), responsible for:

- Data processing pipelines
- Data storage and distribution
- Computing resources for analysis
- Support for Spanish Euclid teams

## Resources at PIC

### Storage

Euclid data is stored at:
```
/data/euclid/common/   # Shared data
/data/euclid/scratch/  # Temporary processing
```

Structure:
```
/data/euclid/
├── common/
│   ├── data/           # Processed data products
│   ├── software/       # Euclid software
│   └── shared/         # Shared resources
└── scratch/            # Temporary processing
```

### Computing

Request Euclid computing resources in HTCondor:
```
+experiment = "euclid"
```

### Software

Euclid software is available through:

- **CVMFS**: `/cvmfs/euclid.in2p3.fr/`
- **Conda environments**: Pre-configured environments
- **Containers**: Apptainer/Singularity images

## Getting Started with Euclid

### Prerequisites

1. Euclid collaboration membership
2. PIC account with Euclid access
3. Familiarity with PIC infrastructure

### Environment Setup

Load the Euclid environment:
```bash
source /cvmfs/euclid.in2p3.fr/CentOS7/EDEN/setup.sh
```

Or use the provided conda environment:
```bash
eval "$(/data/euclid/software/miniforge3/bin/conda shell.bash hook)"
conda activate euclid-env
```

### JupyterHub

When starting JupyterHub, select "Euclid" as your experiment to:

- Access Euclid storage
- Use Euclid accounting
- Get pre-configured environment

## Data Access

### Official Data Products

Access Euclid data products through:

1. **Archive interfaces** - Official Euclid data portals
2. **Local storage** - Cached copies at PIC
3. **CosmoHub** - For public catalogs

### Pipeline Processing

If running Euclid pipelines:

1. Use provided container images
2. Follow pipeline documentation
3. Store outputs in designated areas

## Best Practices

### Storage

- Use project storage for large datasets
- Keep HOME for small files only
- Clean up temporary processing files

### Computing

- Use appropriate job flavours
- Request realistic resources
- Monitor job efficiency

### Collaboration

- Follow Euclid computing guidelines
- Document your workflows
- Share reusable code via GitLab

## Support

### Euclid Computing

- Euclid computing coordinators
- SDC-ES support channels
- Euclid documentation wiki

### PIC Infrastructure

- PIC user support
- This documentation
- Training sessions

## Resources

### Documentation

- Euclid Consortium internal wiki
- SDC-ES documentation
- Pipeline documentation

### Training

- Euclid computing tutorials
- PIC training sessions
- Collaboration workshops

## Related Documentation

- [HTCondor](../services/distributed-computing/htcondor.md) - Job submission
- [JupyterHub](../services/user-interfaces/jupyterhub.md) - Notebook analysis
- [CosmoHub](../services/other/cosmohub.md) - Data exploration
