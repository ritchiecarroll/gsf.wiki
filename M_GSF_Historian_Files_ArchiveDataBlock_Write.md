# ArchiveDataBlock.Write Method (IDataPoint, Boolean)
 

Writes the *dataPoint* to the <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Write(
	<a href="T_GSF_Historian_IDataPoint">IDataPoint</a> dataPoint,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> suppressExceptions = false
)
```

**VB**<br />
``` VB
Public Function Write ( 
	dataPoint As <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>,
	Optional suppressExceptions As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Write(
	<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^ dataPoint, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> suppressExceptions = false
)
```

**F#**<br />
``` F#
member Write : 
        dataPoint : <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> * 
        ?suppressExceptions : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _suppressExceptions = defaultArg suppressExceptions false
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function Write(dataPoint, suppressExceptions);
```


#### Parameters
&nbsp;<dl><dt>dataPoint</dt><dd>Type: <a href="T_GSF_Historian_IDataPoint">GSF.Historian.IDataPoint</a><br /><a href="T_GSF_Historian_IDataPoint">IDataPoint</a> to write.</dd><dt>suppressExceptions (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Set to `true` to suppress write exceptions; defaults to `false`.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if data point was written; otherwise, `false`.

## Remarks
If *suppressExceptions* is `false`, the default value, any encountered exception will be thrown on the call stack.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock Class</a><br /><a href="Overload_GSF_Historian_Files_ArchiveDataBlock_Write">Write Overload</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />