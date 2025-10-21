This page details the process in `gcm_regress.j`.

```mermaid
flowchart TD
    Start([Start: nymd0 nhms0<br/>from cap_restart]) --> SetDurations[Set Test Durations:<br/>step1=12hrs 120000<br/>step2=6hrs 060000<br/>step3=step1-step2=6hrs<br/>step4=step2=6hrs<br/>step5=step2=6hrs]
    
    SetDurations --> CaptureLayout[Capture Original Layout:<br/>NX0, NY0 from AGCM.rc]
    
    CaptureLayout --> CheckStartStop{RUN_STARTSTOP<br/>== TRUE?}
    
    %% Test 1: 12-hour run
    CheckStartStop -->|Yes| Test1Prep[TEST 1 PREP:<br/>Update CAP.rc JOB_SGMT → 120000<br/>Keep NX0 x NY0 layout]
    Test1Prep --> Test1Run[RUN TEST 1:<br/>12 hours at NX0 x NY0<br/>Start: nymd0 nhms0]
    Test1Run --> Test1Save[Save checkpoints:<br/>*.nymde1_nhmse1.1]
    
    %% Test 2: 6-hour run from beginning
    Test1Save --> Test2Prep
    CheckStartStop -->|No| Test2Prep[TEST 2 PREP:<br/>Update CAP.rc JOB_SGMT → 060000<br/>Reset to nymd0 nhms0<br/>Restore AGCM.rc, HISTORY.rc<br/>Recreate INPUT/]
    
    Test2Prep --> Test2Run[RUN TEST 2:<br/>6 hours at NX0 x NY0<br/>Start: nymd0 nhms0<br/>BASELINE RUN]
    Test2Run --> Test2Save{Save checkpoints:<br/>*.nymde2_nhmse2.2}
    Test2Save -->|If STARTSTOP| CopyChk2[Copy checkpoints .2]
    Test2Save -->|If LAYOUT only| MoveChk2[Move checkpoints .2]
    
    %% Test 3: Continue from 12-hour (startstop test)
    CopyChk2 --> CheckSS2{RUN_STARTSTOP<br/>== TRUE?}
    MoveChk2 --> CheckLayout{RUN_LAYOUT<br/>== TRUE?}
    
    CheckSS2 -->|Yes| Test3Prep[TEST 3 PREP:<br/>Update CAP.rc JOB_SGMT → 060000<br/>Restore checkpoints .1<br/>Start from nymde1 nhmse1]
    Test3Prep --> Test3Run[RUN TEST 3:<br/>6 hours at NX0 x NY0<br/>Start: nymde1 nhmse1<br/>Continue from Test 1]
    Test3Run --> Test3Save[Save checkpoints:<br/>*.nymde3_nhmse3.3]
    
    Test3Save --> Compare1[COMPARE STARTSTOP:<br/>Checkpoints .3 vs .2<br/>Should be IDENTICAL<br/>Tests: 12hr+6hr = 6hr]
    
    %% Test 4: Different layout
    Compare1 --> CheckLayout
    CheckLayout -->|Yes| Test4Prep[TEST 4 PREP:<br/>Update CAP.rc JOB_SGMT → 060000<br/>Change AGCM.rc: NX → test_NX, NY → test_NY<br/>Update MOM input.nml layout<br/>Reset to nymd0 nhms0<br/>Restore HISTORY.rc<br/>Recreate INPUT/]
    
    Test4Prep --> Test4Run[RUN TEST 4:<br/>6 hours at test_NX x test_NY<br/>Start: nymd0 nhms0<br/>DIFFERENT LAYOUT]
    Test4Run --> Test4Save[Save checkpoints:<br/>*.nymde4_nhmse4.4]
    
    Test4Save --> Compare2[COMPARE LAYOUT:<br/>Checkpoints .4 vs .2<br/>Should be IDENTICAL<br/>Tests: layout independence]
    
    %% Test 5: OpenMP test
    Compare2 --> CheckOpenMP{RUN_OPENMP<br/>== TRUE?}
    CheckLayout -->|No| CheckOpenMP
    CheckSS2 -->|No| CheckLayout
    
    CheckOpenMP -->|Yes| Test5Prep[TEST 5 PREP:<br/>Update CAP.rc JOB_SGMT → 060000<br/>Restore NX0 x NY0 layout<br/>Set OSERVER_OTHREAD_NUM = 2<br/>Enable OpenMP:2<br/>Reset to nymd0 nhms0<br/>Restore AGCM.rc, HISTORY.rc<br/>Recreate INPUT/]
    
    Test5Prep --> Test5Run[RUN TEST 5:<br/>6 hours at NX0 x NY0<br/>Start: nymd0 nhms0<br/>WITH OPENMP:2]
    Test5Run --> Test5Save[Save checkpoints:<br/>*.nymde4_nhmse4.5]
    
    Test5Save --> Compare3[COMPARE OPENMP:<br/>Checkpoints .5 vs .2<br/>Should be IDENTICAL<br/>Tests: OpenMP thread-safety]
    
    Compare3 --> End([End])
    CheckOpenMP -->|No| End
    
    style Start fill:#90EE90
    style End fill:#FFB6C1
    style Test1Run fill:#87CEEB
    style Test2Run fill:#90EE90,stroke:#006400,stroke-width:3px
    style Test3Run fill:#87CEEB
    style Test4Run fill:#DDA0DD
    style Test5Run fill:#FFB347
    style Compare1 fill:#FFD700
    style Compare2 fill:#FFD700
    style Compare3 fill:#FFD700
    style CheckStartStop fill:#FFE4B5
    style CheckSS2 fill:#FFE4B5
    style CheckLayout fill:#FFE4B5
    style CheckOpenMP fill:#FFE4B5
```