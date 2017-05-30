# InterprocessCache.Load Method 
 

Initiates inter-process synchronized cache file load.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Load()
```

**VB**<br />
``` VB
Public Overridable Sub Load
```

**C++**<br />
``` C++
public:
virtual void Load()
```

**F#**<br />
``` F#
abstract Load : unit -> unit 
override Load : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function Load();
```


## Remarks
Subclasses should always call <a href="M_GSF_IO_InterprocessCache_WaitForLoad">WaitForLoad()</a> before calling this method.

## See Also


#### Reference
<a href="T_GSF_IO_InterprocessCache">InterprocessCache Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />