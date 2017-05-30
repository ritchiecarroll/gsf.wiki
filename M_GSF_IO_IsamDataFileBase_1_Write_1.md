# IsamDataFileBase(*T*).Write Method (Int32, *T*)
 

Writes specified record to disk if records were not loaded in memory otherwise updates the record in memory.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Write(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> recordIndex,
	T record
)
```

**VB**<br />
``` VB
Public Overridable Sub Write ( 
	recordIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	record As T
)
```

**C++**<br />
``` C++
public:
virtual void Write(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> recordIndex, 
	T record
)
```

**F#**<br />
``` F#
abstract Write : 
        recordIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        record : 'T -> unit 
override Write : 
        recordIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        record : 'T -> unit 
```

**JavaScript**<br />
``` JavaScript
function Write(recordIndex, record);
```


#### Parameters
&nbsp;<dl><dt>recordIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />1-based index of the record to be written.</dd><dt>record</dt><dd>Type: <a href="T_GSF_IO_IsamDataFileBase_1">*T*</a><br />Record to be written.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T) Class</a><br /><a href="Overload_GSF_IO_IsamDataFileBase_1_Write">Write Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />