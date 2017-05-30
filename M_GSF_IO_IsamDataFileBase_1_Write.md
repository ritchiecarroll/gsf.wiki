# IsamDataFileBase(*T*).Write Method (IEnumerable(*T*))
 

Writes specified records to disk if records were not loaded in memory otherwise updates the records in memory.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Write(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T> records
)
```

**VB**<br />
``` VB
Public Overridable Sub Write ( 
	records As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of T)
)
```

**C++**<br />
``` C++
public:
virtual void Write(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>^ records
)
```

**F#**<br />
``` F#
abstract Write : 
        records : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> -> unit 
override Write : 
        records : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Write(records);
```


#### Parameters
&nbsp;<dl><dt>records</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_IO_IsamDataFileBase_1">*T*</a>)<br />Records to be written.</dd></dl>

## Remarks
This operation will causes existing records to be deleted and replaced with the ones specified.

## See Also


#### Reference
<a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T) Class</a><br /><a href="Overload_GSF_IO_IsamDataFileBase_1_Write">Write Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />