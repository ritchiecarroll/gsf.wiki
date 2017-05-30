# OutageLog.Initialize Method 
 

Initialize the outage log.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Initialize()
```

**VB**<br />
``` VB
Public Sub Initialize
```

**C++**<br />
``` C++
public:
void Initialize()
```

**F#**<br />
``` F#
member Initialize : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
function Initialize();
```


## Remarks

Initialization performs initial outage log read.

It is important to separate initialization from construction such that consumer can attach to events before class is initialized in case initialization causes events to be raised.


## See Also


#### Reference
<a href="T_GSF_IO_OutageLog">OutageLog Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />