# `execution/mpi_runner.py`

Builds and executes the `srun` / `mpiexec` command to run `GEOSgcm.x`.

## Original C-Shell Logic
Below is the specific logic from `gcm_run.j` that this Python module will replace:

```csh
# Lines 1162 to 1194 from gcm_run.j
# Run GEOSgcm.x
# -------------
if( $USE_SHMEM == 1 ) $GEOSBIN/RmShmKeys_sshmpi.csh >& /dev/null

if( $USE_IOSERVER == 1 ) then
   set IOSERVER_OPTIONS = "--npes_model $MODEL_NPES --nodes_output_server $NUM_OSERVER_NODES"
   set IOSERVER_EXTRA   = "--oserver_type multigroup --npes_backend_pernode $NUM_BACKEND_PES"
else
   set IOSERVER_OPTIONS = ""
   set IOSERVER_EXTRA   = ""
endif

@SINGULARITY_BUILD @OCEAN_PRELOAD $RUN_CMD $TOTAL_PES $SINGULARITY_RUN $GEOSEXE $IOSERVER_OPTIONS $IOSERVER_EXTRA --logging_config 'logging.yaml'
@NATIVE_BUILD @OCEAN_PRELOAD @SEVERAL_TRIES $RUN_CMD $TOTAL_PES $GEOSEXE $IOSERVER_OPTIONS $IOSERVER_EXTRA --logging_config 'logging.yaml'

# Capture the return code from GEOSgcm.x
# --------------------------------------
set run_status = $status

if ($run_status != 0) then
   echo "GEOSgcm.x failed with return code $run_status"
   exit $run_status
endif

if( $USE_SHMEM == 1 ) $GEOSBIN/RmShmKeys_sshmpi.csh >& /dev/null

if( -e EGRESS ) then
   set rc = 0
else
   echo "EGRESS file not found, GEOSgcm.x likely failed"
   exit 10
endif
echo GEOSgcm Run Status: $rc
```

