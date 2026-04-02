This document is to propose making the `gcmpy` tool a Python package.
It will then be a flexible, maintainable and well documented tool that is used not only to create a GEOS experiment directory (`gcm_setup.py`) but also to automatically manipulate any configuration setting (for instance change the number processors) after the experiment directory is already created.

## Directory tree

A possible directory structure will look like:

```
|____gcm_setup.py
|____CMakeLists.txt
|____doc
| |____CMakeLists.txt
| |____README.md
|____test
| |____CMakeLists.txt
| |______init__.py
| |____src
| | |____CMakeLists.txt
| | |______init__.py
| | |____utils
| | | |____test_path_ops.py
| | | |____CMakeLists.txt
| | | |______init__.py
| | | |____test_run_cmd_ops.py
| | | |____test_time_ops.py
| | | |____test_regex_ops.py
|____README.md
|____src
| |____CMakeLists.txt
| |______init__.py
| |____utils
| | |____time_ops.py
| | |____path_ops.py
| | |____run_cmd_ops.py
| | |____CMakeLists.txt
| | |______init__.py
| | |____regex_ops.py
| | |____yaml_ops.py
| | |____logger_ops.py
| | |____color_ops.py
| |____config
| | |____gocart.yaml
| | |____CMakeLists.txt
| | |______init__.py
| | |____exp_setup.yaml
| | |____load_questions.py
| | |____ocean_model.yaml
| | |____land_model.yaml
| | |____mpi_config.yaml
| | |____atmospheric_model.yaml
| | |____directory_setup.yaml
| |____setup
| | |____atmosphere.py
| | |____setup_main.py
| | |____setup_envs.py
| | |____CMakeLists.txt
| | |______init__.py
| | |____geos_ops.py
| | |____land.py
| | |____process_questions.py
| | |____generate_question.py
| | |____ocean.py
| | |____clone.py
| | |____gocart.py
```


Here are a few remarks:

- At the highest level, users will only see what they need, i.e., the setting action scripts such as `gcm_setup.py`. Each of the scripts will contain only a few calls performing high-level operations.
- The heavy lifting is done in the `src` folder that has the subdirectories:
    - `utils`: will have all the low-level and reusable utility functions needed by different components of the tool.
    - `setup_action`: will have all classes, functions and configuration files needed to run the setup actions (such as `gcm_setup.py`).
- As far as possible, we will create unit tests (in the `test` folder) to validate any function created in the tool.

## Process

If we agree on the above (dynamic) directory tree, we will make code modification in several stages.

- The first step will be to take the current version of the code and make it a Python packages.
    - Files will be moved around.
    - The main edit will be to take from `gcm_setup.py` the class definition and move it to its own file.
- When the above transformation works as expected, we will add docstrings, function signatures and Python features to make the code readable and maintainable.
- Add `logging` features.
- Create low-level utility functions mimicking `sed` and `awk` commands. This will be the beginning of the process to add Python functionality into `gcm_run.j` and similar scripts.
- Etc.