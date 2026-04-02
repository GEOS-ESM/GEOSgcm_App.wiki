# `post_processing/ocean_cice_mover.py`

Specifically targets MOM6 and CICE outputs to move them to their respective directories.

## Original C-Shell Logic
Below is the specific logic from `gcm_run.j` that this Python module will replace:

```csh
# Lines 1378 to 1407 from gcm_run.j
@COUPLED # MOM-Specific Output Files
@COUPLED # -------------------------
@MOM5 set dsets="ocean_month"
@MOM6 set dsets="ocean_state prog_z sfc_ave forcing"
@MOM5  foreach dset ( $dsets )
@MOM5  set num = `/bin/ls -1 $dset.nc | wc -l`
@MOM5  if($num != 0) then
@MOM5     if(! -e $EXPDIR/MOM_Output) mkdir -p $EXPDIR/MOM_Output
@MOM5     /bin/mv $SCRDIR/$dset.nc $EXPDIR/MOM_Output/$dset.${edate}.nc
@MOM5  endif
@MOM5  end
@MOM6  foreach dset ( $dsets )
@MOM6  set num = `/bin/ls -1 $dset.nc | wc -l`
@MOM6  if($num != 0) then
@MOM6     if(! -e $EXPDIR/MOM_Output) mkdir -p $EXPDIR/MOM_Output
@MOM6     /bin/mv $SCRDIR/$dset.nc $EXPDIR/MOM_Output/$dset.${edate}.nc
@MOM6  endif
@MOM6  end

@CICE6 # CICE6-Specific Output Files
@CICE6 # -------------------------
@CICE6 set dsets="iceh"
@CICE6 foreach dset ( $dsets )
@CICE6  set num = `/bin/ls -1 $dset.*.nc | wc -l`
@CICE6  if($num != 0) then
@CICE6     if(! -e $EXPDIR/CICE_Output) mkdir -p $EXPDIR/CICE_Output
@CICE6     /bin/mv $SCRDIR/$dset.*.nc $EXPDIR/CICE_Output/
@CICE6  endif
@CICE6 end
@CICE6
```

