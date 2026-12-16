# Tutorial: Your First HTCondor Job

<div style="float: right; margin-left: 20px; max-width: 150px; text-align: center;">
  <img src="../assets/llama-standing.jpg" alt="Dolly" style="border-radius: 10px; max-width: 100%;">
  <p style="font-size: 0.85em; color: #666; margin-top: 5px;"><em>"Ready to run your first job? Let's go!"</em> — Dolly</p>
</div>

Learn to submit and manage batch jobs on PIC's HTCondor cluster.

**Level**: Beginner
**Time**: 30 minutes

## Learning Objectives

By the end of this tutorial, you will be able to:

- Create and submit an HTCondor job
- Monitor job status
- Retrieve and analyze results
- Handle common issues

## Prerequisites

- PIC account with SSH access
- Basic command-line knowledge
- Familiarity with shell scripts (helpful)

## Step 1: Connect to PIC

Open your terminal and connect:

```bash
ssh username@ui.pic.es
```

Create a working directory:

```bash
mkdir -p ~/tutorials/htcondor
cd ~/tutorials/htcondor
```

## Step 2: Create a Simple Script

Let's create a script that performs a simple task. Create `hello.sh`:

```bash
cat > hello.sh << 'EOF'
#!/bin/bash

echo "========================================"
echo "Hello from HTCondor!"
echo "========================================"
echo ""
echo "Job Information:"
echo "  Hostname: $(hostname)"
echo "  User: $(whoami)"
echo "  Date: $(date)"
echo "  Working Directory: $(pwd)"
echo ""
echo "Environment:"
echo "  CONDOR_JOB_ID: $_CONDOR_JOB_ID"
echo ""
echo "System Info:"
echo "  Kernel: $(uname -r)"
echo "  CPUs: $(nproc)"
echo "  Memory: $(free -h | grep Mem | awk '{print $2}')"
echo ""
echo "========================================"
echo "Job completed successfully!"
echo "========================================"
EOF
```

Make it executable:

```bash
chmod +x hello.sh
```

Test it locally:

```bash
./hello.sh
```

## Step 3: Create a Submit File

Create `hello.sub`:

```bash
cat > hello.sub << 'EOF'
# HTCondor submit file for hello world job

# The script to run
executable = hello.sh

# Output files
output = hello.$(ClusterId).$(ProcId).out
error = hello.$(ClusterId).$(ProcId).err
log = hello.log

# Resource requests
request_cpus = 1
request_memory = 1 GB
request_disk = 1 GB

# Submit one job
queue 1
EOF
```

## Step 4: Submit the Job

```bash
condor_submit hello.sub
```

You'll see output like:
```
Submitting job(s).
1 job(s) submitted to cluster 12345.
```

Note the cluster ID (12345 in this example).

## Step 5: Monitor the Job

### Check Job Status

```bash
condor_q
```

Output shows your jobs:
```
OWNER    BATCH_NAME    SUBMITTED   DONE   RUN    IDLE   TOTAL
user     ID: 12345    12/15 10:30    _      1      _       1
```

### Wait for Completion

```bash
condor_wait hello.log
```

This blocks until the job finishes.

### View Job in Queue While Running

```bash
condor_q -nobatch
```

## Step 6: Check Results

Once completed, view the output:

```bash
cat hello.12345.0.out
```

You should see the system information from the worker node.

Check for errors:

```bash
cat hello.12345.0.err
```

Review the log:

```bash
cat hello.log
```

## Step 7: Multiple Jobs

Let's submit multiple jobs with different parameters.

Create `multi.sh`:

```bash
cat > multi.sh << 'EOF'
#!/bin/bash
# Script that takes a parameter

NUMBER=$1
echo "Processing job number: $NUMBER"
echo "Running on: $(hostname)"

# Simulate some work
sleep $((NUMBER * 2))

echo "Job $NUMBER completed at $(date)"
EOF

chmod +x multi.sh
```

Create `multi.sub`:

```bash
cat > multi.sub << 'EOF'
executable = multi.sh
arguments = $(Process)

output = multi.$(ClusterId).$(ProcId).out
error = multi.$(ClusterId).$(ProcId).err
log = multi.log

request_cpus = 1
request_memory = 1 GB
request_disk = 1 GB

# Submit 5 jobs
queue 5
EOF
```

Submit:

```bash
condor_submit multi.sub
```

Watch progress:

```bash
watch -n 2 condor_q
```

## Step 8: Jobs with Input Files

Create a data processing example.

Create some input data:

```bash
echo "1,Alice,30" > data_1.csv
echo "2,Bob,25" > data_2.csv
echo "3,Charlie,35" > data_3.csv
```

Create `process.sh`:

```bash
cat > process.sh << 'EOF'
#!/bin/bash
INPUT=$1
OUTPUT="result_$(basename $INPUT)"

echo "Processing: $INPUT"
echo "Output: $OUTPUT"

# Process the CSV
while IFS=, read -r id name age; do
    echo "$name is $age years old" >> $OUTPUT
done < $INPUT

echo "Done processing $INPUT"
EOF

chmod +x process.sh
```

Create `process.sub`:

```bash
cat > process.sub << 'EOF'
executable = process.sh
arguments = $(filename)

# Transfer input file to worker
transfer_input_files = $(filename)

# Transfer output back
should_transfer_files = YES
when_to_transfer_output = ON_EXIT

output = process.$(ClusterId).$(ProcId).out
error = process.$(ClusterId).$(ProcId).err
log = process.log

request_cpus = 1
request_memory = 1 GB

# Queue one job per CSV file
queue filename matching files data_*.csv
EOF
```

Submit and wait:

```bash
condor_submit process.sub
condor_wait process.log
```

Check results:

```bash
cat result_*.csv
```

## Exercises

### Exercise 1: Custom Parameters

Modify the multi-job example to:
- Take two parameters (number and name)
- Write output to a file with the name in it

### Exercise 2: Resource Requirements

Create a job that:
- Requests 2 CPUs
- Requests 4 GB memory
- Uses the "short" flavour (3 hours max)

### Exercise 3: Error Handling

Create a script that:
- Checks if input file exists
- Exits with error code 1 if not found
- Submits 3 jobs, one with missing input
- Observe what happens

## Common Issues

### Job Stays Idle

Check why:
```bash
condor_q -better-analyze jobid
```

Common causes:
- Requested too many resources
- Cluster is busy

### Job is Held

Check hold reason:
```bash
condor_q -hold
```

Release after fixing:
```bash
condor_release jobid
```

### Output Files Missing

Ensure:
- `should_transfer_files = YES`
- `when_to_transfer_output = ON_EXIT`
- Files are listed in `transfer_output_files` if needed

## Summary

You've learned to:

- Create executable scripts for HTCondor
- Write submit files
- Submit and monitor jobs
- Handle multiple jobs
- Work with input/output files

## Next Steps

- [HTCondor Reference](../services/distributed-computing/htcondor.md) - Full documentation
- [DAGMan Tutorial](#) - Workflow management
- [GPU Jobs Tutorial](#) - Using GPUs
