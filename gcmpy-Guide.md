> Mirrored from [`gcmpy/gcmpy_doc/README.md`](https://github.com/GEOS-ESM/GEOSgcm_App/blob/feature/gcm_scripts/gcmpy/gcmpy_doc/README.md) on branch `feature/gcm_scripts`. Edit the repository copy, which is authoritative.

# gcmpy Documentation

`gcmpy` is the Python replacement for the csh `gcm_setup` / `gcm_run.j`
workflow. It creates GEOS GCM experiment directories and runs the model under
Slurm (NCCS) or PBS (NAS).

These pages are versioned with the code. They are mirrored to the
[GEOSgcm_App wiki](gcmpy-Guide);
if the two disagree, the copy in the repository is authoritative.

## For users

1. [Quick Start](gcmpy-Quick-Start): build, create an experiment, run it.
2. [Creating an Experiment](gcmpy-Creating-an-Experiment): the setup questions,
   YAML-driven setup, cloning, and what the experiment directory contains.
3. [Running the Model](gcmpy-Running-the-Model): submission, node sizing,
   segments, resubmission, and test runs.
4. [Run YAML Reference](gcmpy-Run-YAML-Reference): every user-editable setting in
   `run_<expid>.yaml`.
5. [Troubleshooting](gcmpy-Troubleshooting).

## For developers

- [Developer Guide](gcmpy-Developer-Guide): code layout, setup and run
  pipelines, catalogs, configuration files, and tests.
- [New Features (PR #935)](gcmpy-New-Features-PR-935): what changed in PR #935
  and how to migrate existing experiments.

## Further reading

- [`gcmpy/README.md`](https://github.com/GEOS-ESM/GEOSgcm_App/blob/feature/gcm_scripts/gcmpy/README.md): a short reference for the run-time
  settings.
- The [Developer Guide](gcmpy-Developer-Guide#run-pipeline) maps each
  `run_tools` module to the part of `gcm_run.j` it replaces.
