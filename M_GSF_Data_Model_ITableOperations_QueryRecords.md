# ITableOperations.QueryRecords Method (RecordRestriction)
 

Queries database and returns modeled table records for the specified *restriction*.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a> QueryRecords(
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> restriction
)
```

**VB**<br />
``` VB
Function QueryRecords ( 
	restriction As <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>
```

**C++**<br />
``` C++
<a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>^ QueryRecords(
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>^ restriction
)
```

**F#**<br />
``` F#
abstract QueryRecords : 
        restriction : <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> -> <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a> 

```

**JavaScript**<br />
``` JavaScript
function QueryRecords(restriction);
```


#### Parameters
&nbsp;<dl><dt>restriction</dt><dd>Type: <a href="T_GSF_Data_Model_RecordRestriction">GSF.Data.Model.RecordRestriction</a><br />Record restriction to apply.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a><br />An enumerable of modeled table row instances for queried records.

## Remarks

This is a convenience call to <a href="M_GSF_Data_Model_ITableOperations_QueryRecords_1">QueryRecords(String, RecordRestriction, Int32)</a> only specifying the <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> parameter.


## See Also


#### Reference
<a href="T_GSF_Data_Model_ITableOperations">ITableOperations Interface</a><br /><a href="Overload_GSF_Data_Model_ITableOperations_QueryRecords">QueryRecords Overload</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />