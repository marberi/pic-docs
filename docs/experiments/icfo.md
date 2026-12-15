# ICFO

ICFO (Institut de Ciències Fotòniques / Institute of Photonic Sciences) collaborates with PIC for computational research in photonics and related fields.

## Overview

ICFO research areas include:

- Quantum information and photonics
- Nanophotonics and plasmonics
- Biophotonics and sensing
- Nonlinear optics
- Optical communications

## Resources at PIC

### Storage

ICFO data is stored at:
```
/data/icfo/common/   # Shared data
/data/icfo/scratch/  # Temporary processing
```

Structure:
```
/data/icfo/
├── common/
│   ├── data/           # Research data
│   ├── simulations/    # Simulation results
│   └── software/       # Specialized tools
└── scratch/            # Temporary processing
```

### Computing

Request ICFO computing resources:
```
+experiment = "icfo"
```

### GPU Resources

For GPU-intensive simulations:
```
request_gpus = 1
+experiment = "icfo"
```

## Getting Started

### Prerequisites

1. ICFO affiliation
2. PIC account with ICFO access
3. Relevant software knowledge

### Environment Setup

ICFO-specific software may be available in:

- `/data/icfo/common/software/`
- Conda environments
- Container images

```bash
# Example: Load ICFO environment
source /data/icfo/common/software/setup.sh
```

### JupyterHub

Select "ICFO" when launching JupyterHub for:

- Access to ICFO storage
- Appropriate accounting
- Pre-configured environments

## Common Use Cases

### Numerical Simulations

Many ICFO projects involve large-scale simulations:

```
# HTCondor submit file for simulation
executable = run_simulation.sh
arguments = $(params)

request_cpus = 8
request_memory = 32 GB
+flavour = "long"
+experiment = "icfo"

queue params from parameters.txt
```

### Data Analysis

```python
import numpy as np
import matplotlib.pyplot as plt

# Load simulation data
data = np.load('/data/icfo/common/simulations/results.npz')

# Analysis
...
```

### GPU Computing

For GPU-accelerated computations:

```
executable = gpu_simulation.sh

request_gpus = 1
request_memory = 16 GB
+experiment = "icfo"

queue
```

In JupyterHub, select GPU resources when starting your session.

## Software

### Commonly Used

- Python scientific stack (NumPy, SciPy, Matplotlib)
- MATLAB (via shared license)
- Quantum computing libraries
- Photonics simulation tools

### Installation

For custom software:

1. Use conda/pip in virtual environments
2. Install in project space if sharing
3. Use containers for complex dependencies

## Best Practices

1. **Optimize simulations** - Profile code before large runs
2. **Use checkpointing** - Save intermediate states for long simulations
3. **Manage data** - Clean up temporary files regularly
4. **Document workflows** - Enable reproducibility

## Support

For ICFO-specific issues:

1. Contact ICFO computing staff
2. Use ICFO internal communication channels
3. For PIC infrastructure: standard PIC support

## Related Documentation

- [HTCondor](../services/distributed-computing/htcondor.md) - Batch processing
- [JupyterHub](../services/user-interfaces/jupyterhub.md) - Interactive computing
- [GPU Computing](../services/distributed-computing/htcondor.md#gpu-resources) - GPU access
