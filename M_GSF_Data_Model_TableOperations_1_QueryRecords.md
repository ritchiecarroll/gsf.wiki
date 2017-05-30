# TableOperations(*T*).QueryRecords Method (RecordRestriction)
 

Queries database and returns modeled table records for the specified *restriction*.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T> QueryRecords(
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> restriction
)
```

**VB**<br />
``` VB
Public Function QueryRecords ( 
	restriction As <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of T)
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>^ QueryRecords(
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>^ restriction
)
```

**F#**<br />
``` F#
member QueryRecords : 
        restriction : <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> 

```

**JavaScript**<br />
``` JavaScript
function QueryRecords(restriction);
```


#### Parameters
&nbsp;<dl><dt>restriction</dt><dd>Type: <a href="T_GSF_Data_Model_RecordRestriction">GSF.Data.Model.RecordRestriction</a><br />Record restriction to apply.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_GSF_Data_Model_TableOperations_1">*T*</a>)<br />An enumerable of modeled table row instances for queried records.

## Remarks

This is a convenience call to <a href="M_GSF_Data_Model_TableOperations_1_QueryRecords_1">QueryRecords(String, RecordRestriction, Int32)</a> only specifying the <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> parameter.


## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="Overload_GSF_Data_Model_TableOperations_1_QueryRecords">QueryRecords Overload</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />