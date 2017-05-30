# IsamDataFileBase(*T*).Save Method 
 

Saves records loaded in memory to disk.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Save()
```

**VB**<br />
``` VB
Public Overridable Sub Save
```

**C++**<br />
``` C++
public:
virtual void Save()
```

**F#**<br />
``` F#
abstract Save : unit -> unit 
override Save : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function Save();
```


## Remarks
Save() is equivalent to <a href="http://msdn2.microsoft.com/en-us/library/2bw4h516" target="_blank">Flush()</a> when records are not loaded in memory.

## See Also


#### Reference
<a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T) Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />