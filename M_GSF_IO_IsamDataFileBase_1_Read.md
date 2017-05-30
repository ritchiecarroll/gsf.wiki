# IsamDataFileBase(*T*).Read Method 
 

Reads file records from disk if records were not loaded in memory otherwise returns the records in memory.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T> Read()
```

**VB**<br />
``` VB
Public Overridable Function Read As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of T)
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>^ Read()
```

**F#**<br />
``` F#
abstract Read : unit -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> 
override Read : unit -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> 
```

**JavaScript**<br />
``` JavaScript
function Read();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_GSF_IO_IsamDataFileBase_1">*T*</a>)<br />Records of the file.

## See Also


#### Reference
<a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T) Class</a><br /><a href="Overload_GSF_IO_IsamDataFileBase_1_Read">Read Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />