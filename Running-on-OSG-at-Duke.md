Notes for running on OSG at Duke, using a container.

## Data transfers

* Many machines will not have access to http/https, so you need to ship all your data, including all code.  You can't rely on pip installations over the net, for example, and you can't wget/ftp etc. your data.
* The documentation recommends using the condor file transfer system for files of size <~ 100Mb but this will generally cause a too high load on the system at Duke.  This is because Duke is configured to allow 100 simultaneous transfers, and the transfers all go through the login node.  Load of 100 on a 4 core system causes instability.  Make sure to pack everything into one or two tarballs rather than many files to keep the load down.
* A better way would be to use the distributed file system cvmfs, with the StashCache mechanism but this doesn't work at Duke.
* This leaves our hands tied.  Currently I just cross my fingers and hope the condor system doesn't start too many jobs at once.  I've noticed that the load problems are worst when there are jobs from other users starting at the same time.

## Containers

* Containers will not work on usatlas machines, despite them advertising they they support singularity.  There is some error with the local scratch directory.  These machines must be explicitly removed from consideration.
* The singularity wrapper sometimes is setting or passing along environment variables such as PYTHONPATH, which you need to explicitly unset.  E.g the code was accidentally trying to load python 2.7 libraries from the system because of this.
* The singularity container is set up read only, so any code installs must be done in the directory where the job stars.  I'm pip installing code I sent in a tarball and that works.  Note the default temporary directory is unwriteable so you need to set one explicitly, I did `export TMPDIR=.` and this works.

## Example condor submit file with a container

```
universe     = vanilla

+ProjectName = "duke.lsst"

# usatlas sites don't seem to work
Requirements = \
        HAS_SINGULARITY == TRUE && \
        OSG_HOST_KERNEL_VERSION >= 31000 && \
        (OSGVO_OS_VERSION == "7" || OSGVO_OS_VERSION == "6") && \
        regexp("usatlas", target.machine) == FALSE

+SingularityImage = "/cvmfs/singularity.opensciencegrid.org/beckermr/stackvana:latest"

should_transfer_files = YES
transfer_input_files = run-0042130970.sh,run-drsBMWRIZ-v1.yaml,mdet-v001.yaml,/local-scratch/esheldon/code-tarfiles/codes-drsBMWRIZ-v1-codes.tar.gz,/local-scratch/esheldon/catsim-data.tar.gz

# transfer only if the job completes
when_to_transfer_output = ON_EXIT

Executable = run-0042130970.sh

+job_name = "run-drsBMWRIZ-v1-osg09-1846125651"
Output = run-drsBMWRIZ-v1-osg09-1846125651.out
Error = run-drsBMWRIZ-v1-osg09-1846125651.err
Arguments = 1846125651 run-drsBMWRIZ-v1-osg09-1846125651.fits run-drsBMWRIZ-v1-osg09-1846125651.log
Queue

# more jobs...
```

## example script

```bash
#!/usr/bin/env bash

set -e

seed=$1
output=$2
logfile=$3

uname -a

export OMP_NUM_THREADS=1

# some sites are setting PYTHONPATH
unset PYTHONPATH
. /usr/local/share/stackvana-activate.sh

# data needed by all jobs
tar xvfz catsim-data.tar.gz
export CATSIM_DIR=catsim-data

# pip install code from our tarball.
# pip needs a place to write, /tmp seems to be full or not writeable
export TMPDIR=.
export PATH=$HOME/.local/bin:$PATH

codes_tarfile=codes-drsBMWRIZ-v1-codes.tar.gz
tar xvfz ${codes_tarfile}
codes_dir=$(echo ${codes_tarfile} | sed 's/\.tar\.gz//')

for package in descwl-shear-sims descwl_coadd metadetect mdet-lsst-sim; do
    package_dir="${codes_dir}/${package}"
    pushd $package_dir
    pip install --no-deps .
    popd
done

rm -rf ${codes_dir}

mdet-lsst-sim \
    --seed ${seed} \
    --config run-drsBMWRIZ-v1.yaml \
    --mdet-config mdet-v001.yaml \
    --ntrial 100 \
     \
     \
    --interp-bright \
    --output ${output} &> ${logfile}

rm -rfv catsim-data
```