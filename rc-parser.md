# `config/rc_parser.py`

Purely for reading, parsing, and safely modifying GEOS `.rc` files. Replaces fragile `sed`/`awk` replacements.

## Original C-Shell Logic
Below is the specific logic from `gcm_run.j` that this Python module will replace:

```csh
# Lines 301 to 306 from gcm_run.j
set oldstring =  `grep '^\s*END_DATE:' CAP.rc`
set newstring =  "END_DATE: ${year}${month}01 210000"
/bin/mv CAP.rc CAP.tmp
cat CAP.tmp | sed -e "s?$oldstring?$newstring?g" > CAP.rc
/bin/rm CAP.tmp

```

```csh
# Lines 663 to 666 from gcm_run.j
   /bin/mv AGCM.rc AGCM.tmp
   cat AGCM.tmp | sed -e "/^NUM_READERS/ s/\([0-9]\+\)/1/g" > AGCM.rc
   /bin/rm AGCM.tmp
endif
```

```csh
# Lines 739 to 743 from gcm_run.j
        set oldstring = `grep '^\s*END_DATE:' CAP.rc`
        set newstring = "END_DATE: $nymdf $nhmsf"
        /bin/mv CAP.rc CAP.tmp
        cat CAP.tmp | sed -e "s?$oldstring?$newstring?g" > CAP.rc
    endif
```

```csh
# Lines 803 to 814 from gcm_run.j
    /bin/mv ww3_multi.nml ww3_multi.nml.tmp
    cat ww3_multi.nml.tmp | sed -e "s?$oldstring?$newstring?g" > ww3_multi.nml
    /bin/rm ww3_multi.nml.tmp

    # set end date
    set oldstring =  `grep '^\s*DOMAIN%STOP' ww3_multi.nml`
    set newstring =  "DOMAIN%STOP = '${nymde} ${nhmse}'"

    /bin/mv ww3_multi.nml ww3_multi.nml.tmp
    cat ww3_multi.nml.tmp | sed -e "s?$oldstring?$newstring?g" > ww3_multi.nml
    /bin/rm ww3_multi.nml.tmp
endif
```

