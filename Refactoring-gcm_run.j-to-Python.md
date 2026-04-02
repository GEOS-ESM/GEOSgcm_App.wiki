# Refactoring `gcm_run.j` to Python

This document outlines the strategy for converting the `gcm_run.j` script from C-shell to Python. The ultimate goal is to break the monolithic script into testable Python modules and introduce a dynamic, YAML-driven submission system to simplify resource management for users.

## 1. The Current State

Currently, `gcm_run.j` is a monolithic C-shell script that handles the entire lifecycle of a GEOSgcm run segment.

### `gcm_run.j` Execution Flow
```mermaid
graph TD
    A[Batch Submission] --> B[Environment & Directory Setup]
    B --> C[Resource Calculation]
    C --> D[Configuration Staging .rc/.yaml]
    D --> E[Restart & Checkpoint Management]
    E --> F[Time & Date Calculus]
    F --> G[Boundary & ExtData Setup]
    G --> H[Model Execution GEOSgcm.x]
    H --> I[Post-Processing & Archiving]
    I --> J{Simulation Complete?}
    J -- No --> K[Update Dates & Resubmit]
    J -- Yes --> L[Done]
```

## 2. The Future Vision: YAML-Driven Submissions

Ultimately, we want to abstract the complexities of the batch scheduler away from the user. Instead of hardcoding PBS or SLURM directives into a templated `.j` script via `gcm_setup`, users will interact with an overriding Python script that reads a single `run_config.yaml` (see [Experiment YAML Structure](Experiment-YAML-Structure) for details on the proposed schema).

* **No More Scheduler Wrangling:** Users won't need to manually edit SLURM `#SBATCH` or PBS `#PBS` directives.
* **Dynamic Node Calculation:** Changing `NX` and `NY` or toggling the `IOSERVER` will automatically recalculate the required nodes at submit-time, moving this rigid logic out of `gcm_setup`.

### Architectural Transition Process
```mermaid
graph TD
    subgraph "Phase 1: Current State"
        A1[User modifies AGCM.rc / gcm_run.j] --> A2[sbatch gcm_run.j]
        A2 --> A3[Monolithic C-Shell Execution]
    end

    subgraph "Phase 2: Hybrid Transition"
        B1[sbatch gcm_run.j] --> B2[C-Shell Master Script]
        B2 --> B3[Python: resource_calculator.py]
        B2 --> B4[Python: restart_manager.py]
        B2 --> B5[Python: time_manager.py]
    end

    subgraph "Phase 3 & 4: Final State (YAML-Driven)"
        C1[User edits run_config.yaml] --> C2[python submit_run.py]
        C2 -->|Calculates Nodes & Cores| C3[Dynamic Batch Script Generation]
        C3 --> C4[sbatch auto_generated.sh]
        C4 --> C5[python gcm_run.py Master]
        C5 --> C6[Python Sub-Modules handle execution]
    end

    A3 -.-> B1
    B5 -.-> C1
    
    style A3 fill:#f9c2c2,stroke:#333,stroke-width:2px
    style B2 fill:#fcf4c0,stroke:#333,stroke-width:2px
    style C5 fill:#d4f1f4,stroke:#333,stroke-width:2px
    style C2 fill:#d4edda,stroke:#333,stroke-width:2px
```

## 3. Proposed Python Package Structure

To avoid replacing a C-shell monolith with a Python monolith, the logic will be parceled out into a granular, package-based directory structure (e.g., `geos_run/`). This ensures each module adheres to the single-responsibility principle.

### 1. `config/` (Configuration & Parsing)
| Module | Responsibilities | Effort Level |
| :--- | :--- | :--- |
| [`rc_parser.py`](rc-parser) | Purely for reading, parsing, and safely modifying GEOS `.rc` files. | Medium/High |
| [`experiment_reader.py`](experiment-reader) | Validates and reads the new `experiment.yaml`. | Low |

### 2. `time_utils/` (Time Management)
| Module | Responsibilities | Effort Level |
| :--- | :--- | :--- |
| [`clock.py`](clock) | The core date/time math (replacing `tick`). | Low |
| [`segmenter.py`](segmenter) | Logic specifically for calculating run segment lengths, month boundaries, and leap years. | Low/Medium |

### 3. `resources/` (Node & Allocation Logic)
| Module | Responsibilities | Effort Level |
| :--- | :--- | :--- |
| [`cpu_math.py`](cpu-math) | Calculates `MODEL_NPES` and node requests based on `NX` and `NY`. | Low |
| [`ioserver.py`](ioserver) | Handles the specific node/core math for the IOSERVER allocation. | Low |

### 4. `data_staging/` (Pre-run Data Prep)
| Module | Responsibilities | Effort Level |
| :--- | :--- | :--- |
| [`extdata.py`](extdata) | Generates the `ExtData.rc` file and prunes unused collections (like StratChem or GMI). | Medium |
| [`emissions.py`](emissions) | Logic for selecting AMIP vs OPS emissions based on the simulation date. | Low/Medium |
| [`boundary_linker.py`](boundary-linker) | Python replacement for the `linkbcs` shell script. | Medium |

### 5. `restarts/` (The Restart Management)
| Module | Responsibilities | Effort Level |
| :--- | :--- | :--- |
| [`fetcher.py`](fetcher) | Identifies and copies/links the required initial restarts. Handles face vs tile logic. | High |
| [`saltwater_splitter.py`](saltwater-splitter) | The highly specific logic for splitting Saltwater into Openwater/Seaice. | Medium |
| [`archiver.py`](archiver) | Post-run logic that takes `_checkpoint` files, renames them, strips EXPIDs, and builds the tarballs. | Medium |

### 6. `execution/` (Running the Model)
| Module | Responsibilities | Effort Level |
| :--- | :--- | :--- |
| [`mpi_runner.py`](mpi-runner) | Builds and executes the `srun` / `mpiexec` command. | Low/Medium |
| [`env_builder.py`](env-builder) | Sets up `OMP_NUM_THREADS`, `KMP_AFFINITY`, and stack sizes. | Low |

### 7. `post_processing/`
| Module | Responsibilities | Effort Level |
| :--- | :--- | :--- |
| [`history_mover.py`](history-mover) | Parses `HISTORY.rc` and moves the collections to the `holding/` directory. | Medium |
| [`ocean_cice_mover.py`](ocean-cice-mover) | Specifically targets MOM6 and CICE outputs to move them to their respective directories. | Low |
| [`resubmitter.py`](resubmitter) | Determines if the run is finished, updates the start times, and submits the next job to the scheduler. | Medium |

## 4. Testing Strategy

One of the primary motivations for migrating from C-shell to Python is the ability to rigorously test logic in isolation. As these modules are developed, they **must be accompanied by `pytest` unit tests** wherever possible.

* **Functional Logic:** Packages like `time_utils` and `resources` should have near 100% test coverage, validating edge cases (e.g., leap years, invalid `NX`/`NY` combinations) before integration.
* **File I/O:** Packages like `config` and `restarts` should utilize `pytest`'s built-in `tmp_path` fixture to simulate reading, modifying, and writing GEOS `.rc` files and dummy restart files, ensuring the underlying file system logic is safe.

Ensuring each granular module has adequate test coverage will guarantee that future modifications do not introduce regressions into the execution workflow.

## 5. Phased Migration Strategy

Replacing a critical run script all at once is risky. We will adopt a 4-phase rollout:

### Phase 1: Hybrid Approach (Inline Python)
Keep `gcm_run.j` as the master script, but replace internal chunk-logic with calls to Python scripts. 
* *Example:* Replace the block calculating segments and leap years with a call to `python time_manager.py CAP.rc cap_restart`.

### Phase 2: Extracting Complex Sub-Routines
Target the most failure-prone blocks of the C-shell script.
* Move the complex restart handling, Saltwater splitting, and `ExtData` generation out to Python tools with proper `try/except` error handling.

### Phase 3: Python Driver
Create `gcm_run.py`, which imports the modules built in Phases 1 & 2. 
* The `.j` batch file now simply sets up the Python environment and executes `python gcm_run.py`.

### Phase 4: YAML-Driven Submission
Implement the `submit_run.py` wrapper and `run_config.yaml` interface. 
* This script calculates all MPI/Node requirements dynamically at submit-time, generates a temporary scheduler-compliant (SLURM/PBS) submission script, and submits it directly.

## 6. The Two-Step Submission Architecture

While SLURM and PBS *can* directly execute Python scripts using a shebang (`#!/usr/bin/env python3`), this is generally discouraged in complex HPC environments. The future paradigm will utilize a **"Two-Step"** submission architecture: a Python script generates a minimal Bash wrapper, which is then submitted to the scheduler.

### Why not submit Python directly?
1. **The Environment Activation Problem:** GEOS requires specific modules to be loaded (`source $GEOSBIN/g5_modules`) *before* the Python interpreter starts so that Python has access to the right libraries (like `netCDF4`, `mpi4py`, or `yaml`). Submitting a Python script directly makes it very difficult to reliably establish this environment pre-execution.
2. **Debugging and Transparency:** When a Python script dynamically generates a Bash script (`submit.sh`) and submits it, it leaves behind an artifact. If a job fails or gets stuck in the queue, a user or admin can `cat submit.sh` to see exactly what SLURM directives were requested and what environment was loaded.

### The Recommended Workflow

1. **`submit_run.py` (Runs on the Head Node):**
   * Reads `experiment.yaml`.
   * Calculates required nodes, cores, and topologies based on the YAML and the machine architecture.
   * Generates a minimal text file (`run_script.sh`) containing the `#SBATCH` / `#PBS` tags, the `source g5_modules` line, and the execution command (`python3 gcm_run.py experiment.yaml`).
   * Calls `subprocess.run(["sbatch", "run_script.sh"])` (or `qsub`).

2. **`run_script.sh` (The Submitted Artifact):**
   * A minimal, generated Bash script that acts purely as the scheduler interface and environment loader.

3. **`gcm_run.py` (Runs on the Compute Node):**
   * This is the actual job that executes on the compute nodes.
   * It reads the same `experiment.yaml`.
   * It performs all the heavy lifting: copying restarts, parsing dates, generating ExtData, and eventually calling `subprocess.run(["srun", "GEOSgcm.x"])`.

## 7. Recommended Execution Order

To minimize disruption to active users and establish a solid foundation, the refactoring should proceed in the following order:

### Step 1: The Utilities (Low Risk, High Reward)
Start with the purely functional packages that take inputs and return outputs without modifying the file system or environment. 
* **Target:** `time_utils/` and `resources/`. 
* **Integration:** These can be called directly from `gcm_run.j` via short `python -c` snippets or standalone calls (e.g., `set MODEL_NPES = $(python -m resources.cpu_math)`), immediately eliminating the ugly `bc` and `$GEOSBIN/tick` math.

### Step 2: Post-Processing (Safe to Break)
Next, tackle operations that occur *after* the model has successfully run. If these scripts fail during testing, the model data is still safe and intact.
* **Target:** `post_processing/`.
* **Integration:** Replace the messy chunk of code that renames checkpoints, archives tarballs, and moves MOM6/CICE outputs.

### Step 3: The Configuration Foundation
Before tackling the complex pre-run staging, you need a robust way to interact with `.rc` files.
* **Target:** `config/` (Specifically [`rc_parser.py`](rc-parser)).
* **Integration:** Use this to start safely reading and modifying `CAP.rc` and `AGCM.rc` instead of relying on `sed` and `awk` string replacements.

### Step 4: Data Staging & Restarts (High Complexity)
With the configuration parser built, you can now tackle the most complex, state-dependent parts of the script.
* **Target:** `restarts/` and `data_staging/`.
* **Integration:** Replace the giant `foreach` loops that copy restarts and the logic that splits `saltwater_internal_rst`.

### Step 5: Execution & The Overarching Driver
At this point, the C-shell script is basically just a skeleton calling Python modules. It is time to replace the skeleton.
* **Target:** `execution/` and creating the master `gcm_run.py` driver.
* **Integration:** `gcm_run.j` is retired as the primary execution driver. `gcm_run.py` now runs on the compute nodes, importing and calling all the packages built in Steps 1-4.

### Step 6: The YAML Revolution
Once the Python execution driver is working seamlessly, introduce the dynamic submission layer.
* **Target:** [`experiment_reader.py`](experiment-reader) and `submit_run.py`.
* **Integration:** Introduce the `experiment.yaml` and fully deprecate `gcm_setup`'s role in generating `.j` batch scripts.

---
## Appendix: Singularity Support

Support for running within Singularity containers (which replaces native MPI execution) is currently an experimental feature. In the new architecture, this will exist alongside the standard execution logic:

### Execution Package Addition
| Module | Responsibilities | Effort Level |
| :--- | :--- | :--- |
| [`singularity.py`](singularity) | Wraps the execution in a Singularity sandbox command if requested by the user, managing the complex array of bind paths required by the cluster. | Low |
