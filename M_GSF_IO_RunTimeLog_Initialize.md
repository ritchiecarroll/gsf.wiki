# RunTimeLog.Initialize Method 
 

Initialize the run-time log.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Initialize()
```

**VB**<br />
``` VB
Public Overridable Sub Initialize
```

**C++**<br />
``` C++
public:
virtual void Initialize()
```

**F#**<br />
``` F#
abstract Initialize : unit -> unit 
override Initialize : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function Initialize();
```


#### Implements
<a href="M_GSF_ISupportLifecycle_Initialize">ISupportLifecycle.Initialize()</a><br />

## Remarks

Initialization performs initial run-time log read, establishes new start time and enables automatic write log timer.

Last logged stop time will be validated against last logged running time. If the last logged running time is later than the last logged stop time, the stop time will be set to the running time with the assumption that the log file was not properly shut down (e.g., due to abnormal host termination).

It is important to separate initialization from construction such that consumer can attach to events before class is initialized in case initialization causes events to be raised.


## See Also


#### Reference
<a href="T_GSF_IO_RunTimeLog">RunTimeLog Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />