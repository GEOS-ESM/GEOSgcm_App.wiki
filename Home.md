# GEOSgcm_App Wiki

GEOSgcm_App holds the application layer of the GEOS GCM: the `GEOSgcm.x`
driver, the resource-file and HISTORY templates, and the scripts that create
experiments and run, post-process, archive and plot them.

Repository: https://github.com/GEOS-ESM/GEOSgcm_App

> The technical documentation is kept **in the repository**, in
> [`docs/`](https://github.com/GEOS-ESM/GEOSgcm_App/tree/feature/gcm_scripts/docs),
> so that it changes together with the code. This wiki only links to it.

## Contents

### gcmpy: Python experiment setup and model run system

The Python replacement for the csh `gcm_setup` / `gcm_run.j` workflow
(currently on the `feature/gcm_scripts` branch).

➡ **[gcmpy documentation](https://github.com/GEOS-ESM/GEOSgcm_App/blob/feature/gcm_scripts/docs/gcmpy/README.md)**:
quick start, creating experiments, running the model, run YAML reference,
troubleshooting, developer guide, and the PR #935 feature notes.
