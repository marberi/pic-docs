# CosmoHub

CosmoHub is a web application for interactive exploration, analysis, and distribution of large cosmological datasets hosted at PIC.

## Overview

CosmoHub enables users to:

- **Explore** cosmological datasets through a web interface
- **Query** data without downloading entire datasets
- **Preview** results interactively
- **Export** selected data subsets

**Access**: [cosmohub.pic.es](https://cosmohub.pic.es)

## Account Registration

!!! warning "Separate Account Required"
    CosmoHub and PIC currently have separate account systems. You must register separately for CosmoHub even if you have a PIC account.

### Registration Steps

1. Navigate to [cosmohub.pic.es](https://cosmohub.pic.es)
2. Click on Register/Sign Up
3. Complete the registration form
4. Verify your email
5. Wait for account approval (may require experiment affiliation)

!!! info "Future Integration"
    Work is ongoing to unify authentication through a single PIC-based login mechanism.

## Available Datasets

CosmoHub hosts data products from major cosmology experiments, including:

- Simulation catalogs
- Survey data products
- Derived catalogs
- Cross-matched datasets

Specific datasets depend on your access permissions and experiment affiliations.

## Using CosmoHub

### Web Interface

1. **Log in** at [cosmohub.pic.es](https://cosmohub.pic.es)
2. **Browse** available catalogs
3. **Select** a dataset
4. **Define** your query or selection
5. **Preview** results
6. **Export** data if needed

### Query Capabilities

CosmoHub allows SQL-like queries:

- Select specific columns
- Apply filters and conditions
- Perform aggregations
- Join related catalogs

### Data Export

Export data in various formats:

- CSV
- FITS
- Parquet
- HDF5

## Integration with PIC

### Accessing CosmoHub Data in Jobs

If you've exported data from CosmoHub:

1. Download to your local machine
2. Transfer to PIC storage:
   ```bash
   scp downloaded_data.fits username@ui.pic.es:~/data/
   ```
3. Use in your jobs

### Large Dataset Workflows

For very large datasets:

1. Use CosmoHub to identify the subset you need
2. Apply filters to reduce data volume
3. Export only necessary columns
4. Transfer and process at PIC

## Best Practices

### Efficient Queries

1. **Select only needed columns** - Don't retrieve entire rows
2. **Apply filters early** - Reduce data before processing
3. **Use previews** - Check query results before full export
4. **Paginate large results** - Don't try to view millions of rows

### Data Management

1. **Document your queries** - Save query definitions
2. **Note dataset versions** - Datasets may be updated
3. **Check data quality** - Review metadata and documentation
4. **Clean up exports** - Remove old downloads

## Technical Details

### Backend

CosmoHub is built on:

- **Hadoop** - Distributed data storage and processing
- **Web interface** - Interactive data exploration
- **SQL engine** - Query processing

### Data Format

Most datasets are stored in formats optimized for analytical queries:

- Columnar storage for efficient filtering
- Compressed for storage efficiency
- Indexed for fast queries

## Troubleshooting

### Login Issues

- Verify you're using CosmoHub credentials (not PIC)
- Check if account is activated
- Reset password if needed

### Query Timeout

- Simplify query (fewer columns, more filters)
- Try smaller data subset first
- Contact support for very large queries

### Export Failed

- Check available quota
- Reduce export size
- Try different format

## Support

For CosmoHub-specific issues:

1. Check CosmoHub documentation
2. Contact CosmoHub support through the web interface
3. Report technical issues

## Related Documentation

- [Data Transfer](../storage/data-transfer.md) - Moving data to PIC
- [Storage](../storage/index.md) - Where to store downloaded data
- [HTCondor](../distributed-computing/htcondor.md) - Processing CosmoHub data
