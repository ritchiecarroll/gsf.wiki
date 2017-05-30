# IsamDataFileBase(*T*).CreateNewRecord Method 
 

When overridden in a derived class, returns a new empty record.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected abstract T CreateNewRecord(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> recordIndex
)
```

**VB**<br />
``` VB
Protected MustOverride Function CreateNewRecord ( 
	recordIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As T
```

**C++**<br />
``` C++
protected:
virtual T CreateNewRecord(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> recordIndex
) abstract
```

**F#**<br />
``` F#
abstract CreateNewRecord : 
        recordIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> 'T 

```

**JavaScript**<br />
``` JavaScript
function CreateNewRecord(recordIndex);
```


#### Parameters
&nbsp;<dl><dt>recordIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />1-based index of the new record.</dd></dl>

#### Return Value
Type: <a href="T_GSF_IO_IsamDataFileBase_1">*T*</a><br />New empty record.

## See Also


#### Reference
<a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T) Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />