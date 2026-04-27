This document is to propose making the `gcm_scripts` tool a Python package.
It will then be a flexible, maintainable and well documented tool that is used not only to create a GEOS experiment directory (`gcm_setup.py`) but also to automatically manipulate any configuration setting (for instance change the number processors) after the experiment directory is already created.

## Directory tree

A possible directory structure will look like:

```
|____gcmpy_tests
| |____CMakeLists.txt
| |______init__.py
| |____gcmpy
| | |____run_tools
| | | |____CMakeLists.txt
| | | |____test_cap_files_ops.py
| | | |______init__.py
| | |____CMakeLists.txt
| | |______init__.py
| | |____utils
| | | |____test_path_ops.py
| | | |____test_clock_ops.py
| | | |____CMakeLists.txt
| | | |______init__.py
| | | |____test_run_cmd_ops.py
| | | |____test_file_ops.py
| | | |____test_regex_ops.py
|____gcm_create_dirs.py
|____gcm_setup.py
|____CMakeLists.txt
|____gcmpy_doc
| |____CMakeLists.txt
| |____README.md
|____README.md
|____gcmpy
| |____run_tools
| | |____scratchdir_ops.py
| | |____agcm_file_ops.py
| | |____CMakeLists.txt
| | |____history_file_ops.py
| | |______init__.py
| | |____cap_files_ops.py
| | |____cpu_node_ops.py
| | |____restart_file_ops.py
| |____utils
| | |____path_ops.py
| | |____run_cmd_ops.py
| | |____CMakeLists.txt
| | |______init__.py
| | |____slurm_ops.py
| | |____regex_ops.py
| | |____yaml_ops.py
| | |____logger_ops.py
| | |____strip_name.py
| | |____file_ops.py
| | |____color_ops.py
| | |____clock_ops.py
| |____setup_tools
| | |____atmosphere.py
| | |____setup_main.py
| | |____setup_envs.py
| | |____CMakeLists.txt
| | |______init__.py
| | |____geos_ops.py
| | |____land.py
| | |____config
| | | |____gocart.yaml
| | | |____CMakeLists.txt
| | | |______init__.py
| | | |____exp_setup.yaml
| | | |____load_questions.py
| | | |____ocean_model.yaml
| | | |____land_model.yaml
| | | |____mpi_config.yaml
| | | |____atmospheric_model.yaml
| | | |____directory_setup.yaml
| | |____process_questions.py
| | |____generate_question.py
| | |____ocean.py
| | |____clone.py
| | |____gocart.py
| |____geos_settings
| | |____horizontal_resolution.py
| | |____computing_sites.py
| | |____CMakeLists.txt
| | |______init__.py
```


Here are a few remarks:

- At the highest level, users will only see what they need, i.e., the setting action scripts such as `gcm_setup.py`. Each of the scripts will contain only a few calls performing high-level operations.
- The heavy lifting is done in the `gcmpy` folder that has the subdirectories:
    - `utils`: will have all the low-level and reusable utility functions needed by different components of the tool.
    - `setup_action`: will have all classes, functions and configuration files needed to run the setup actions (such as `gcm_setup.py`).
- As far as possible, we will create unit tests (in the `gcmpy_tests` folder) to validate any function created in the tool.

## Process

If we agree on the above (dynamic) directory tree, we will make code modification in several stages.

- The first step will be to take the current version of the code and make it a Python packages.
    - Files will be moved around.
    - The main edit will be to take from `gcm_setup.py` the class definition and move it to its own file.
- When the above transformation works as expected, we will add docstrings, function signatures and Python features to make the code readable and maintainable.
- Add `logging` features.
- Create low-level utility functions mimicking `sed` and `awk` commands. This will be the beginning of the process to add Python functionality into `gcm_run.j` and similar scripts.
- Etc.

## `gcm_run.j`

We present here the tasks of the `gcm_run.j` script (written in Bash-shell). 
Our goals is to find out how to convert `gcm_run.j` (or most of it) into Python.

`gcm_run.j` mainly performs the following:
- Set up environment variables
- Read `rc` files to set parameters
- Create folders and move files
- Check processor decomposition
- Monitor the clock

We envision two options:
- __Option 1__: Have a YAML file to store variables as they are created. 
   There will then be a collection of Python scripts (for the tasks listed below)
   that are called sequentially.
- __Option 2__: Write a Python class which has a dictionary as a member variable. 
   The dictionary will store all the needed parameters. The methods of the class
   will then be for performing specific tasks (as listed below).

Regardless of the option, it will be important to write a Python code
which workflow is easy to understand and modify, that is well documented
and that is maintainable.

Below are the current tasks done in `gcm_run.j`. 
The name of each task provides a description of what is to be accomplished.
We suggest if the each task can be converted into Python or should remain
in C-shell. 
We also list the variables needed by each task and what it produces.
We highlight the variables/parameters that will either be part of 
a YAML file or the dictionary member variable.

### Set parameters and environment variables (Bash-shell?)

- `SITE`
- `GEOSDIR`
- `GEOSBIN`
- `GEOSETC`
- `GEOSUTIL`
- Source the g5_module file
- LD_LIBRARY_PATH
- PATH
- RUN_CMD
- `EXPID`
- `EXPDIR`
- `HOMDIR`
- RSTDATEnn
- GCMEMIP

### Set MPI environment variables (C-Shell)


### Create experiment sub-directories (Python)
- Need the variables: `EXPDIR`, `GCMEMIP`, `RSTDATE`
- Set the variable: `SCRDIR_NAME`

## Handling of TSE_TMPDIR (C-Shell and Python?)

- Need the variableS: `EXPDIR`, `SCRDIR_NAME`, `TSE_TMPDIR`
- Set the variable: `SCRDIR`


### Set experiment run parameters (Python)

- Need the variable: `HOMDIR`
- Need the SLURM variables: SLURM_NTASKS, PBS_NODEFILE, SLURM_NTASKS_PER_NODE, SLURM_CPUS_ON_NODE
- Set the variables:
   - `NX`, `NY`
   - `AGCM_IM`, `AGCM_JM`, `AGCM_LM`
   - `OGCM_IM`, `OGCM_JM`
   - `NCPUS`, `MODEL_NPES`, `TOTAL_NODES`, `TOTAL_NPES`, `NUM_MODEL_NODES`
   - `GIGATRAJ`

### GCMEMIP Setup (Python)
- Need the variables: `GCMEMIP`, `EXPDIR`, `RSTDATE`, `HOMDIR`, `GEOSBIN`, `AGCM_IM`, `AGCM_LM`
- Run the Python script: **remap_restarts.py**
- Run the script: **stripname** (to be converted to Python?)


### Move files to scratch directory (Python)
- Need the variables: `EXPDIR`, `GIGATRAJ`, `HOMDIR`, `GEOSBIN`, `GCMEMIP`
- Set the variables: `END_DATE`, `NUM_SGMT`, `FSEGMENT`, `USE_SHMEM`

### HISTORY collection directories (Python)
- Need the variables: EXPDIR
- Set the variable: `collections`

### Link boundary datasets (Bash-Shell)
- Set the variables: `BCSDIR`, `SSTDIR`, `BCRSLV`, `BCTAG`, `EMISSIONS`

### Setup executable (Python)
- Need the variables: `EXPDIR`, `SRCDIR`
- Set the variable: `GEOSEXE`

### Get RESTARTS (Python)
- Need the variables: `GCMEMIP`, `EXPDIR`, `SCRDIR`, `RSTDATE`, `GCMVER`
- Set the variable: `wavewatch`

### Loop to run the model 
- Might need to convert the scripts **RmShmKeys_sshmpi.csh** and **stripname** into Python. 
- Need the variables: `SCRDIR`, `GEOSBIN`, `EXPDIR`, `HOMDIR`, `FSEGMENT`, `wavewatch`, `EXPID`, `GCMVER`, `BCTAG`, `BCRSLV`
- Loop over `counter` to perform:
   - **Saltwater restart (Python)**
   - **Replay settings (Python)**
   - **OpenMP Settings (Bash-Shell, Python?)**
   - **Run GEOSgcm (C-Shell, Python?)**
   - **Checkpoints (Python)**
      - Set the variable: `edate`
   - **Tar archived restarts (Python)**
   - **Move HISTORY files (Python)**
      - Need the variables: `SRCDIR`, `EXPDIR` and `collections`
   - **Post-processing and forecast (Python)**
      - Might need to convert the scripts **gcmpost.script** and **gcm_forecast.setup** into Python.
      - Need the variables: `EXPDIR`, `FSEGMENT`
   - **Update iteration counter (Python)**
      - Need the variables: `END_DATE`, `counter`, `NUM_SGMT`


### Re-submit job (Bash-Shell, Python)
Need the variables: `GCMEMIP`, `EXPDIR`, `RSTDATE`, `HOMDIR`



