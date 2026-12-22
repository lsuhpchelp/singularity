# Delft3D4 and Delft3D FM Singularity Container Usage Guide

## Introduction

Using Singularity containers ensures that the Delft3D4 and Delft3D FM
environments are self-contained and portable, so your workflows remain
stable and reproducible regardless of cluster operating-system updates
(for example, RHEL 7 to RHEL 8) or scheduler upgrades (for example,
Slurm). This allows you to run Delft3D4 and Delft3D FM in consistent
environments across supported HPC systems.

This document explains how to use the Delft3D4 image
`delft3d4_142586.sif` and the Delft3D FM image
`delft3dfm_r142632.sif`. The Delft3D4 image includes the required
dependencies. Users do not need to build either image themselves to use
the prebuilt containers available on the clusters.

## 1. 🚀 Overview

The Delft3D4 Singularity image is available on LSU HPC and LONI QB3/QB4
at:

``` text
/project/containers/images/delft3d4_142586.sif
```

The Delft3D FM container is also available on the LSU HPC cluster at:

``` text
/project/containers/images/delft3dfm_r142632.sif
```

The Delft3D4 image contains the following dependencies:

  Dependency          Version
  ---------------- ----------
  Intel MPI            2022.2
  ZLIB                 1.2.13
  SZIP                  2.1.1
  GDAL                  3.6.2
  HDF5               1.14.4.3
  NetCDF-C              4.9.2
  NetCDF-Fortran        4.6.1
  Patchelf             0.18.0
  fortranGIS            3.0-1

### 1.1 Delft3D4 Singularity recipe

The Singularity definition file used to build the Delft3D4 container is
available in the LSU HPC GitHub repository:

[delft3d_dwaves.def](https://github.com/lsuhpchelp/singularity/blob/main/recipes/delft3d4/delft3d_dwaves.def)

Users who want to build the image themselves can follow these steps.

1.  Clone the repository:

    ``` bash
    git clone https://github.com/lsuhpchelp/singularity.git
    cd singularity/recipes/delft3d4
    ```

2.  Build the image on a machine where you have the permissions and
    environment required to build Singularity images. For example, on a
    local Linux machine with Singularity installed and configured for
    privileged builds:

    ``` bash
    sudo singularity build delft3d4_142586.sif delft3d_dwaves.def
    ```

    The exact build command may depend on your local
    Singularity/Apptainer installation and whether it supports a remote
    or unprivileged build workflow. Do not run a privileged build on a
    shared HPC login node.

3.  Transfer the resulting image to your directory on LSU HPC or LONI.
    For example:

    ``` bash
    scp delft3d4_142586.sif username@hpc-host:/project/your_project/containers/
    ```

    Replace the example username, host, and destination with your actual
    account and storage location.

The prebuilt image is already available on LSU HPC and LONI, so most
users can skip the build steps.

For additional information, refer to the LSU HPC training material,
**"Magic Tools to Install and Manage Software: Singularity
Containers"**:

https://www.hpc.lsu.edu/training/tutorials/past/

## 2. Compiled Modules and Executables

The Delft3D4 image contains the D-HYDRO and WAVE applications.

  Application   Directory inside the container         Executable
  ------------- -------------------------------------- ------------
  D-HYDRO       `/opt/142586/build_delft3d4/d_hydro`   `d_hydro`
  WAVE          `/opt/142586/build_delft3d4/wave`      `wave_exe`

Full executable paths:

``` text
/opt/142586/build_delft3d4/d_hydro/d_hydro
/opt/142586/build_delft3d4/wave/wave_exe
```

The container image is:

``` text
/project/containers/images/delft3d4_142586.sif
```

## 3. D-Flow FM Executable and MPI Mesh Partitioning

D-Flow FM is provided in a separate Delft3D FM container.

**Container:**

``` text
/project/containers/images/delft3dfm_r142632.sif
```

**Executable inside the container:**

``` text
/opt/delft3dfm_r142632/build_all/install/bin/dflowfm
```

The executable is also available as `dflowfm` through the container
environment.

### 3.1 Important: partition the mesh before an MPI run

Before running a D-Flow FM model in parallel with multiple MPI ranks,
partition the model mesh into the corresponding number of subdomains.
The number of partitions must match the number of MPI ranks requested
for the simulation.

For example:

    MPI ranks   Required mesh partitions
  ----------- --------------------------
           2                          2
           4                          4
           8                          8
           16                         16
           32                         32
           64                         64

Each MPI rank processes its assigned subdomain. The parallel simulation
also exchanges information between neighboring subdomains.

A single-process run does not require the MPI partitioning workflow
described later in this guide.

## 4. Interactive Jobs

Interactive jobs allow you to test applications and troubleshoot model
input files before submitting batch jobs.

### 4.1 Request an interactive allocation

For example, request one node with 16 CPU cores:

``` bash
salloc --nodes=1 --ntasks=16 --cpus-per-task=1 \
    --time=02:00:00 \
    -A loni_loniadmin1 \
    -p workq
```

Once the allocation is granted, load the MPI module:

``` bash
module purge
module load openmpi/4.1.6/intel-2021.5.0
```

You can now launch the application using `srun`.

### 4.2 Run D-HYDRO interactively

Navigate to the directory containing the D-HYDRO XML configuration file
and model input files:

``` bash
cd /work/path/to/dhydro/model
```

Run the model with four MPI tasks:

``` bash
srun -n 4 --mpi=pmix singularity exec --bind /work,/project \
    /project/containers/images/delft3d4_142586.sif \
    /opt/142586/build_delft3d4/d_hydro/d_hydro \
    config_flow2d3d.xml
```

Start with one MPI task when initially testing the model:

``` bash
srun -n 1 --mpi=pmix singularity exec --bind /work,/project \
    /project/containers/images/delft3d4_142586.sif \
    /opt/142586/build_delft3d4/d_hydro/d_hydro \
    config_flow2d3d.xml
```

Use multiple MPI tasks only when the model configuration and executable
support the corresponding parallel execution. Confirm that the MPI
implementation used by the host and container is compatible.

### 4.3 Run WAVE interactively

Navigate to the directory containing the WAVE model input files:

``` bash
cd /work/path/to/wave/model
```

Run WAVE:

``` bash
srun -n 1 --mpi=pmix singularity exec --bind /work,/project \
    /project/containers/images/delft3d4_142586.sif \
    /opt/142586/build_delft3d4/wave/wave_exe \
    S3.mdw
```

The standalone WAVE executable should initially be run with one task. Do
not assume that increasing the MPI task count will parallelize a
standalone WAVE run.

### 4.4 Run D-Flow FM interactively

For a basic single-process test, navigate to the directory containing
`FlowFM.mdu` and run:

``` bash
srun --ntasks=1 --mpi=pmix \
	singularity exec --bind /work,/project \
    /project/containers/images/delft3dfm_r142632.sif \
    dflowfm --autostartstop FlowFM.mdu
```

For a parallel run, first partition the mesh as described in Section 7,
then launch the matching number of MPI tasks using the appropriate
partitioned model.

### 4.5 Exit the interactive allocation

When finished, release the interactive allocation:

``` bash
exit
```

## 5. Running Applications with a Single Command

You can launch applications directly from a terminal, provided you
already have an appropriate Slurm allocation. Run the commands from the
directory containing the corresponding model input files.

### D-HYDRO

``` bash
srun -n 4 --mpi=pmix singularity exec --bind /work,/project \
    /project/containers/images/delft3d4_142586.sif \
    /opt/142586/build_delft3d4/d_hydro/d_hydro \
    config_flow2d3d.xml
```

### WAVE

``` bash
srun -n 1 --mpi=pmix singularity exec --bind /work,/project \
    /project/containers/images/delft3d4_142586.sif \
    /opt/142586/build_delft3d4/wave/wave_exe \
    S3.mdw
```

### D-Flow FM

For a single-process run:

``` bash
srun -n 8 --mpi=pmix singularity exec --bind /work,/project \
    /project/containers/images/delft3dfm_r142632.sif \
    dflowfm --autostartstop FlowFM.mdu
```

Adjust task counts and resource requests according to the model
configuration and available resources. For D-Flow FM MPI runs, the mesh
must first be partitioned for the requested rank count.

## 6. Batch Job Submission

For longer simulations, submit the model through Slurm using a batch
script.

### 6.1 D-HYDRO batch job

Create a file named `submit_dhydro.sh`:

``` bash
#!/bin/bash

#SBATCH --job-name=dhydro
#SBATCH --nodes=1
#SBATCH --ntasks=16
#SBATCH --cpus-per-task=1
#SBATCH --time=48:00:00
#SBATCH -A <your_allocation>
#SBATCH -p workq
#SBATCH --output=logs/dhydro_%j.out
#SBATCH --error=logs/dhydro_%j.err

set -euo pipefail

CONTAINER=/project/containers/images/delft3d4_142586.sif

MODEL_DIR=/path/to/dhydro/model
INPUT=config_flow2d3d.xml

EXEC=/opt/142586/build_delft3d4/d_hydro/d_hydro

module purge
module load openmpi/4.1.6/intel-2021.5.0

cd "$MODEL_DIR"

echo "======================================"
echo "D-HYDRO simulation"
echo "MPI tasks: ${SLURM_NTASKS}"
echo "Node: $(hostname)"
echo "Start time: $(date)"
echo "======================================"

srun --ntasks="$SLURM_NTASKS" \
     --cpus-per-task=1 \
     --cpu-bind=cores \
     --mpi=pmix \
     singularity exec \
         --bind /work,/project \
         "$CONTAINER" \
         "$EXEC" "$INPUT"

echo "Simulation completed: $(date)"
```

Create the log directory **before** submitting the job:

``` bash
mkdir -p logs
```

Submit the job:

``` bash
sbatch submit_dhydro.sh
```

To override the number of MPI tasks:

``` bash
sbatch -n 4 submit_dhydro.sh
```

The example requests one node and 16 tasks by default. Confirm that the
selected model and executable support the requested parallel
configuration.

### 6.2 WAVE batch job

Create a file named `submit_wave.sh`:

``` bash
#!/bin/bash

#SBATCH --job-name=wave
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1
#SBATCH --time=48:00:00
#SBATCH -A <your_allocation>
#SBATCH -p workq
#SBATCH --output=logs/wave_%j.out
#SBATCH --error=logs/wave_%j.err

set -euo pipefail

CONTAINER=/project/containers/images/delft3d4_142586.sif

#Directory where you have input .mdw files
MODEL_DIR=/path/to/wave/model
INPUT=S3.mdw

EXEC=/opt/142586/build_delft3d4/wave/wave_exe

module purge
module load openmpi/4.1.6/intel-2021.5.0

cd "$MODEL_DIR"

echo "======================================"
echo "WAVE simulation"
echo "Node: $(hostname)"
echo "Start time: $(date)"
echo "======================================"

srun --ntasks=1 \
     --cpus-per-task=1 \
     --cpu-bind=cores \
     --mpi=pmix \
     singularity exec \
         --bind /work,/project \
         "$CONTAINER" \
         "$EXEC" "$INPUT"

echo "Simulation completed: $(date)"
```

Create the log directory and submit:

``` bash
mkdir -p logs
sbatch submit_wave.sh
```

The standalone WAVE example requests one task. Increase CPU resources
only if your particular WAVE build and model support the intended
parallel execution.

**Note:** Slurm opens the output and error files before the batch script
starts. Therefore, create the `logs` directory before running `sbatch`.

### 6.3 D-Flow FM batch job

The D-Flow FM MPI batch script is provided in Section 8. It selects the
partitioned model directory based on `SLURM_NTASKS`, launches the
matching number of MPI ranks, and records timing information.

## 7. D-Flow FM: Mesh Partitioning for MPI Simulations

D-Flow FM supports MPI-based parallel simulations. Before running a
model using multiple MPI ranks, partition the model mesh into the
corresponding number of subdomains.

For example, a run using 16 MPI ranks requires a model partitioned into
16 subdomains. The partitioned model files must match the number of MPI
ranks used for the simulation.

### 7.1 Example directory structure

The following example uses this model directory structure:

``` text
FlowFM/
├── input/
│   ├── FlowFM.mdu
│   └── other model input files
├── partitioned/
│   ├── 2_ranks/
│   ├── 4_ranks/
│   ├── 8_ranks/
│   ├── 16_ranks/
│   ├── 32_ranks/
│   └── 64_ranks/
├── runs/
└── results/
```

Keep the original model input files unchanged. Generate each partition
in its own directory so that the partitioned files for different rank
counts do not overwrite one another.

### 7.2 Partitioning script

Create `partition_dflowfm.sh`:

``` bash
#!/bin/bash

set -euo pipefail

CONTAINER=/project/containers/images/delft3dfm_r142632.sif

#Directory where you have input .mdu files
BASE=/path/to/directory/with/mdu

INPUT_DIR="${BASE}/input"
PARTITION_ROOT="${BASE}/partitioned"

# Replace this with the actual path to the partitioning wrapper
# available inside your container.
RUNSCRIPT=run_dflowfm.sh

MDU=FlowFM.mdu

RANK_COUNTS=(2 4 8 16 32 64)

if [[ ! -f "${INPUT_DIR}/${MDU}" ]]; then
    echo "ERROR: ${INPUT_DIR}/${MDU} not found"
    exit 1
fi

for RANKS in "${RANK_COUNTS[@]}"
do
    WORKDIR="${PARTITION_ROOT}/${RANKS}_ranks"

    echo "======================================"
    echo "Partitioning model into ${RANKS} domains"
    echo "Working directory: ${WORKDIR}"
    echo "======================================"

    # Start from a clean directory to avoid stale partition files.
    rm -rf "$WORKDIR"
    mkdir -p "$WORKDIR"

    # Copy all model input files.
    cp -a "${INPUT_DIR}/." "$WORKDIR/"

    # Run partitioning from the model directory.
    singularity exec \
        --bind /work,/project \
        --pwd "$WORKDIR" \
        "$CONTAINER" \
        "$RUNSCRIPT" \
        --partition:ndomains=${RANKS}:icgsolver=6 \
        "$MDU"

    # Verify the expected number of partitioned MDU files.
    COUNT=$(find "$WORKDIR" -maxdepth 1 \
        -name 'FlowFM_*.mdu' | wc -l)

    if [[ "$COUNT" -ne "$RANKS" ]]; then
        echo "ERROR: Expected ${RANKS} partitioned MDU files, found ${COUNT}"
        exit 1
    fi

    echo "Successfully generated ${COUNT} partitions."
done

echo "All partitioning operations completed."
```

Make the script executable:

``` bash
chmod +x partition_dflowfm.sh
```

Run it:

``` bash
./partition_dflowfm.sh
```

**Important:** `run_dflowfm.sh` is a placeholder in this example. First
locate and verify the actual partitioning wrapper or partitioning
utility available in your container. Do not assume that this wrapper is
interchangeable with the `dflowfm` executable. Confirm the partition
command syntax for your installed version before running the script.

The expected output filenames should also be checked against the actual
partitioner's output. Adjust the verification step if your version
generates a different naming convention.

### 7.3 Verify the partitioned files

For example, to inspect the 16-rank partition directory:

``` bash
cd /path/to/directory/with/mduz/partitioned/16_ranks
```

List partitioned MDU files:

``` bash
ls -lh FlowFM_*.mdu
```

Count the files:

``` bash
find . -maxdepth 1 -name 'FlowFM_*.mdu' | wc -l
```

Check the other generated files:

``` bash
ls -lh
```

Verify that the expected number of partitioned model files and
supporting files were generated before submitting the MPI job.

## 8. D-Flow FM MPI Slurm Submission

The following batch script runs one D-Flow FM simulation using the
partitioned model corresponding to the number of MPI tasks requested.

Create a file named `run_dflowfm.sh`:

``` bash
#!/bin/bash

#SBATCH --job-name=dfm_bench
#SBATCH --nodes=1
#SBATCH --ntasks=16
#SBATCH --cpus-per-task=1
#SBATCH --time=48:00:00
#SBATCH -A <your_allocation>
#SBATCH -p workq
#SBATCH --output=logs/slurm_%j.out
#SBATCH --error=logs/slurm_%j.err

set -euo pipefail

CONTAINER=/project/containers/images/delft3dfm_r142632.sif

#Directory where you have input .mdu files
BASE=/path/to/directory/with/mdu

RANKS=${SLURM_NTASKS}

PARTITION_DIR="${BASE}/partitioned/${RANKS}_ranks"
RUN_DIR="${BASE}/runs/${RANKS}_ranks"
RESULT_DIR="${BASE}/results"

module purge
module load openmpi/4.1.6/intel-2021.5.0

MDU=FlowFM.mdu

mkdir -p "$RESULT_DIR"

# Validate the partitioned model.
if [[ ! -f "${PARTITION_DIR}/${MDU}" ]]; then
    echo "ERROR: Missing ${PARTITION_DIR}/${MDU}"
    exit 1
fi

PART_COUNT=$(find "$PARTITION_DIR" -maxdepth 1 \
    -name 'FlowFM_*.mdu' | wc -l)

if [[ "$PART_COUNT" -ne "$RANKS" ]]; then
    echo "ERROR: Expected ${RANKS} partitions, found ${PART_COUNT}"
    exit 1
fi

# Create a fresh run directory for this rank count.
rm -rf "$RUN_DIR"
mkdir -p "$RUN_DIR"

cp -a "${PARTITION_DIR}/." "$RUN_DIR/"

echo "======================================"
echo "D-Flow FM performance benchmark"
echo "MPI ranks: ${RANKS}"
echo "Node: $(hostname)"
echo "Working directory: ${RUN_DIR}"
echo "Start time: $(date)"
echo "======================================"

export OMP_NUM_THREADS=1

START=$(date +%s)

# Launch one D-Flow FM simulation using RANKS MPI processes.
set +e

/usr/bin/time -v -o "${RESULT_DIR}/time_${RANKS}.txt" \
    srun --exact \
		--mpi=pmix \
        -n "$RANKS" \
        --cpus-per-task=1 \
        --cpu-bind=cores \
        --chdir="$RUN_DIR" \
        singularity exec \
            --bind /work,/project \
            "$CONTAINER" \
            dflowfm --autostartstop "$MDU" \
        > "${RESULT_DIR}/model${RANKS}_${SLURM_JOB_ID}.log" 2>&1

STATUS=$?

set -e

END=$(date +%s)
ELAPSED=$((END - START))

{
    echo "Ranks: ${RANKS}"
    echo "Elapsed_seconds: ${ELAPSED}"
    echo "Exit_status: ${STATUS}"
    echo "Start: $(date -d "@${START}")"
    echo "End: $(date -d "@${END}")"
} > "${RESULT_DIR}/summary${RANKS}_${SLURM_JOB_ID}.txt"

echo "======================================"
echo "MPI ranks: ${RANKS}"
echo "Wall time: ${ELAPSED} seconds"
echo "Exit status: ${STATUS}"
echo "======================================"

exit "$STATUS"
```

### 8.1 Prepare the log directory

Slurm needs the log directory to exist before the job is submitted:

``` bash
mkdir -p logs
```

### 8.2 Submit the job

For 16 MPI ranks:

``` bash
sbatch run_dflowfm.sh
```

For 32 MPI ranks:

``` bash
sbatch -n 32 run_dflowfm.sh
```

For 64 MPI ranks:

``` bash
sbatch -n 64 run_dflowfm.sh
```

For jobs requiring multiple nodes, override the node count as well. For
example:

``` bash
sbatch -N 2 -n 64 run_dflowfm.sh
```

The partitioned model directory must correspond to the requested number
of MPI tasks.

**Important:** The script above starts with `--nodes=1`. For rank counts
that exceed the usable CPU cores on one node, request additional nodes
explicitly. Confirm the available cores and the cluster's allocation
policies before submitting.

The validation logic assumes that the partitioned directory contains
`FlowFM.mdu` and exactly `RANKS` files matching `FlowFM_*.mdu`. Confirm
this matches the output produced by your partitioning utility.

## 9. Performance Results

The D-Flow FM batch script records the elapsed wall time, exit status,
and timing information for each MPI rank count.

Results are stored in:

``` text
${BASE}/results/
```

Example output files include:

``` text
time_16.txt
summary16_JOBID.txt
model16_JOBID.log
```

For meaningful performance comparisons:

-   Use the same model input and simulation settings for every test.
-   Use the matching partitioned model for each MPI rank count.
-   Include only successfully completed simulations in the performance
    analysis.
-   Record wall time and resource utilization for each run.
-   Compare performance across rank counts to identify the most
    efficient configuration.

Higher MPI rank counts do not always result in shorter wall time.
Communication overhead, workload distribution, storage performance, and
other factors can affect overall performance.

## 10. Important Notes

-   The Delft3D4 container is already available on LSU HPC and LONI
    QB3/QB4, and the Delft3D FM container is also available on LSU HPC.
    Users can use these prebuilt images without building them themselves.
-   Mesh partitioning is required before running a parallel D-Flow FM
    MPI simulation.
-   The number of mesh partitions must match the number of MPI ranks.
-   Each MPI rank processes its assigned subdomain as part of one
    simulation.
-   Keep the original model input files unchanged.
-   Use separate partition and run directories for different MPI rank
    counts.
-   Ensure the container, model files, and required input files are
    accessible from the compute nodes.
-   Load the appropriate MPI module before launching MPI-enabled
    applications.
-   Verify compatibility between the host MPI implementation and the MPI
    libraries inside the container.
-   Higher MPI rank counts do not always result in shorter wall time.
    Communication overhead and workload distribution can affect
    performance.
-   Check the simulation log and exit status before including a run in
    the performance analysis.
-   Monitor filesystem quotas and available storage, especially for
    models that generate large `.dia` files and other output.
-   Create Slurm log directories before submitting jobs.
-   Do not increase the MPI task count for standalone WAVE runs unless
    the specific executable and model configuration support it.
