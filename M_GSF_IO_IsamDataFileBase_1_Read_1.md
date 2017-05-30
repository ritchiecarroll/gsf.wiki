# IsamDataFileBase(*T*).Read Method (Int32)
 

Reads specified file record from disk if records were not loaded in memory otherwise returns the record in memory.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual T Read(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> recordIndex
)
```

**VB**<br />
``` VB
Public Overridable Function Read ( 
	recordIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As T
```

**C++**<br />
``` C++
public:
virtual T Read(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> recordIndex
)
```

**F#**<br />
``` F#
abstract Read : 
        recordIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> 'T 
override Read : 
        recordIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> 'T 
```

**JavaScript**<br />
``` JavaScript
function Read(recordIndex);
```


#### Parameters
&nbsp;<dl><dt>recordIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />1-based index of the record to be read.</dd></dl>

#### Return Value
Type: <a href="T_GSF_IO_IsamDataFileBase_1">*T*</a><br />Record with the specified ID if it exists; otherwise null.

## See Also


#### Reference
<a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T) Class</a><br /><a href="Overload_GSF_IO_IsamDataFileBase_1_Read">Read Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />