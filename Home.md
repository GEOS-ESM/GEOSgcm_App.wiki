# GEOSgcm_App Wiki

GEOSgcm_App holds the application layer of the GEOS GCM: the `GEOSgcm.x`
driver, the resource-file and HISTORY templates, and the scripts that create
experiments and run, post-process, archive and plot them.

Repository: https://github.com/GEOS-ESM/GEOSgcm_App

## Contents

### gcmpy: Python experiment setup and model run system

The Python replacement for the csh `gcm_setup` / `gcm_run.j` workflow
(currently on the `feature/gcm_scripts` branch).

➡ **[gcmpy Guide](gcmpy-Guide)**: quick start, creating experiments,
running the model, run YAML reference, troubleshooting, developer guide,
and the PR #935 feature notes.
