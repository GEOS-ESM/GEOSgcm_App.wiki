# `execution/env_builder.py`

Sets up `OMP_NUM_THREADS`, `KMP_AFFINITY`, and stack sizes.

## Original C-Shell Logic
Below is the specific logic from `gcm_run.j` that this Python module will replace:

```csh
# Lines 1149 to 1160 from gcm_run.j
# Set OMP_NUM_THREADS
# -------------------
setenv OMP_NUM_THREADS 1
if ($OMP_NUM_THREADS > 1) then
  setenv OMP_STACKSIZE 16M
  setenv KMP_AFFINITY compact
  echo OMP_STACKSIZE    $OMP_STACKSIZE
  echo KMP_AFFINITY     $KMP_AFFINITY
  ./strip GWD_GridComp.rc
  sed -i -e "s|FALSE|TRUE|g" GWD_GridComp.rc
endif
echo OMP_NUM_THREADS $OMP_NUM_THREADS
```

```csh
# Lines 1196 to 1199 from gcm_run.j
# Reset OpenMP Threads to 1
setenv OMP_NUM_THREADS 1
./strip GWD_GridComp.rc
sed -i -e "s|TRUE|FALSE|g" GWD_GridComp.rc
```

