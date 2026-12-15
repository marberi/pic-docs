# Experiments

PIC supports multiple scientific experiments and collaborations. This section provides experiment-specific information and resources.

## Supported Experiments

### Cosmology & Astrophysics

<div class="grid cards" markdown>

-   :material-telescope: **Euclid**

    ---

    ESA space mission to map the dark Universe.

    [:octicons-arrow-right-24: Euclid at PIC](euclid.md)

</div>

### Physics & Optics

<div class="grid cards" markdown>

-   :material-lightbulb: **ICFO**

    ---

    Institute of Photonic Sciences collaboration.

    [:octicons-arrow-right-24: ICFO at PIC](icfo.md)

</div>

## Experiment Resources

Each experiment at PIC typically has:

| Resource | Description |
|----------|-------------|
| **Storage** | Dedicated project storage space |
| **Computing** | HTCondor accounting group |
| **Software** | Experiment-specific tools |
| **Support** | Dedicated contacts |

## Joining an Experiment

To join an experiment at PIC:

1. **Contact your experiment coordinator** - They manage PIC access
2. **Request account** - Through official channels
3. **Get added to groups** - For storage and computing access
4. **Review documentation** - Experiment-specific setup

## Common Resources

### Storage Paths

Experiment data is typically stored at:
```
/nfs/pic.es/[experiment_name]/
```

### HTCondor Accounting

Jobs are assigned to experiment accounting groups:
```
+experiment = "experiment_name"
```

### Software

Experiment software may be available via:
- CVMFS: `/cvmfs/[experiment].cern.ch/`
- Local installations
- Container images

## Getting Help

For experiment-specific issues:

1. Check experiment documentation (links in each section)
2. Contact experiment computing coordinators
3. Contact PIC support for infrastructure issues

## Related Documentation

- [Getting Started](../getting-started/index.md) - General PIC setup
- [HTCondor](../services/distributed-computing/htcondor.md) - Job submission
- [Storage](../services/storage/index.md) - Data management
