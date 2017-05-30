# ITableOperations.DeleteRecord Method (Object[])
 

Deletes the record referenced by the specified *primaryKeys*.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> DeleteRecord(
	params <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] primaryKeys
)
```

**VB**<br />
``` VB
Function DeleteRecord ( 
	ParamArray primaryKeys As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> DeleteRecord(
	... array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ primaryKeys
)
```

**F#**<br />
``` F#
abstract DeleteRecord : 
        primaryKeys : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
function DeleteRecord(... primaryKeys);
```


#### Parameters
&nbsp;<dl><dt>primaryKeys</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />Primary keys values of the record to load.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Number of rows affected.

## See Also


#### Reference
<a href="T_GSF_Data_Model_ITableOperations">ITableOperations Interface</a><br /><a href="Overload_GSF_Data_Model_ITableOperations_DeleteRecord">DeleteRecord Overload</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />