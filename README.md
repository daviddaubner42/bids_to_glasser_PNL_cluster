# BIDS to FC pipeline (XCP-D only)

Defines a simplified Snakemake pipeline that runs XCP-D on existing fMRIPrep
derivatives and produces Glasser-parcellated ROI time series for each resting-state
BOLD run.

This pipeline **does not run fMRIPrep**. It expects fMRIPrep to have already been
run with CIFTI output (`--cifti-output --output-spaces fsLR`), so that the following
files exist for every subject and BOLD run:

- `$FMRIPREP_DIR/sub-$SUBID/ses-1/func/sub-$SUBID_ses-1_task-rest_acq-$ACQ_run-$RUN_space-fsLR_den-91k_bold.dtseries.nii`

where `$ACQ` is `AP` or `PA` and `$RUN` is `1` or `2`, and `$FMRIPREP_DIR` is the
`fmriprep_dir` specified in `config/config.yaml`.

Each BOLD run is denoised and parcellated separately (no run combination).

The directories specified in `config/config.yaml` need to be changed to match the
system the pipeline is running on:

- `rootdir`: this repository
- `fmriprep_dir`: existing fMRIPrep derivatives (input)
- `xcpd_dir`: directory where XCP-D derivatives are written (output)

If you want to use different XCP-D processing parameters than the default ones, you
can change the command line arguments to the XCP-D shell command in the `xcp_d` rule.

To run the pipeline, launch a terminal in `rootdir` and run:

```
snakemake --cores all --sdm apptainer \
  --singularity-args="--cleanenv -B $FMRIPREP_DIR:$FMRIPREP_DIR -B $XCPD_DIR:$XCPD_DIR -B $ROOTDIR:$ROOTDIR"
```

The singularity arguments clear environmental variables and bind the input, output,
and pipeline directories into the container, to avoid naming conflicts inside the
containers.

To run the pipeline on a cluster with SLURM scheduling, add `--executor slurm`:

```
snakemake --cores all --sdm apptainer --executor slurm \
  --singularity-args="--cleanenv -B $FMRIPREP_DIR:$FMRIPREP_DIR -B $XCPD_DIR:$XCPD_DIR -B $ROOTDIR:$ROOTDIR"
```
