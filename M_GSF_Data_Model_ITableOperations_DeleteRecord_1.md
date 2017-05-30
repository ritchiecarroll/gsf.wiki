# ITableOperations.DeleteRecord Method (DataRow)
 

Deletes the record referenced by the specified *row*.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> DeleteRecord(
	<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> row
)
```

**VB**<br />
``` VB
Function DeleteRecord ( 
	row As <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> DeleteRecord(
	<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>^ row
)
```

**F#**<br />
``` F#
abstract DeleteRecord : 
        row : <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
function DeleteRecord(row);
```


#### Parameters
&nbsp;<dl><dt>row</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">System.Data.DataRow</a><br /><a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> of queried data to be deleted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Number of rows affected.

## See Also


#### Reference
<a href="T_GSF_Data_Model_ITableOperations">ITableOperations Interface</a><br /><a href="Overload_GSF_Data_Model_ITableOperations_DeleteRecord">DeleteRecord Overload</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />