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

Ultimately, we want to abstract the complexities of the batch scheduler away from the user. Instead of hardcoding PBS or SLURM directives into a templated `.j` script via `gcm_setup`, users will interact with an overriding Python script that reads a single `run_config.yaml`.

* **No More Scheduler Wrangling:** Users won't need to manually edit SLURM `#SBATCH` or PBS `#PBS` directives.
* **Dynamic Node Calculation:** Changing `NX` and `NY` or toggling the `IOSERVER` will automatically recalculate the required nodes at submit-time, moving this rigid logic out of `gcm_setup`.

### Architectural Transition Process
```mermaid
graph TD
    subgraph "Phase 1: Current State"
        A1[User modifies gcm_setup / gcm_run.j] --> A2[sbatch gcm_run.j]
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

## 3. Proposed Python Modules

To achieve this, the C-shell logic will be parceled out into the following Python modules:

| Module | Responsibilities | Effort Level |
| :--- | :--- | :--- |
| `config_manager.py` | Safely parse and modify `.rc`, `.yaml`, and `.nml` files. Replaces fragile `sed`/`awk` replacements for variables like `END_DATE` and `HEARTBEAT_DT`. | Medium |
| `resource_calculator.py` | Read `NX`, `NY`, and `IOSERVER` requirements. Interrogate the environment (`$SLURM_NTASKS`) to verify resources. *Will eventually handle dynamic node scaling.* | Low |
| `time_manager.py` | Calculate offsets, segment bounds, and handle leap years/month boundaries using Python's `datetime`, replacing `$GEOSBIN/tick`. | Low/Medium |
| `restart_manager.py` | Parse configs for expected restarts, link files, detect mime-types, handle saltwater splitting, rename checkpoints, and tar archives. | High |
| `extdata_manager.py` | Select AMIP vs OPS emissions, dynamically rename unused ExtData configurations, and generate `ExtData.rc`. | Medium |
| `execution_manager.py` | Determine context (Native/Singularity), set MPI/OpenMP variables, and execute `GEOSgcm.x` safely using Python's `subprocess` module. | Low |
| `post_processor.py` | Parse `HISTORY.rc`, move component outputs (MOM/CICE) to standard directories, trigger post-processing, and resubmit the job. | Medium |

## 4. Phased Migration Strategy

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
