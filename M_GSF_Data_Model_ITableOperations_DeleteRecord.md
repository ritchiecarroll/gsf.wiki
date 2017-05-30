# ITableOperations.DeleteRecord Method (RecordRestriction)
 

Deletes the records referenced by the specified *restriction*.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> DeleteRecord(
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> restriction
)
```

**VB**<br />
``` VB
Function DeleteRecord ( 
	restriction As <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> DeleteRecord(
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>^ restriction
)
```

**F#**<br />
``` F#
abstract DeleteRecord : 
        restriction : <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
function DeleteRecord(restriction);
```


#### Parameters
&nbsp;<dl><dt>restriction</dt><dd>Type: <a href="T_GSF_Data_Model_RecordRestriction">GSF.Data.Model.RecordRestriction</a><br />Record restriction to apply</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Number of rows affected.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*restriction* cannot be `null`.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Data_Model_ITableOperations">ITableOperations Interface</a><br /><a href="Overload_GSF_Data_Model_ITableOperations_DeleteRecord">DeleteRecord Overload</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />