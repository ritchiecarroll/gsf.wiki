# TableOperations(*T*).QueryRecords Method (String, RecordRestriction, Int32)
 

Queries database and returns modeled table records for the specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T> QueryRecords(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> orderByExpression = null,
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> restriction = null,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> limit = -1
)
```

**VB**<br />
``` VB
Public Function QueryRecords ( 
	Optional orderByExpression As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional restriction As <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> = Nothing,
	Optional limit As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = -1
) As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of T)
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>^ QueryRecords(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ orderByExpression = nullptr, 
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>^ restriction = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> limit = -1
)
```

**F#**<br />
``` F#
member QueryRecords : 
        ?orderByExpression : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?restriction : <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> * 
        ?limit : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
(* Defaults:
        let _orderByExpression = defaultArg orderByExpression null
        let _restriction = defaultArg restriction null
        let _limit = defaultArg limit -1
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> 

```

**JavaScript**<br />
``` JavaScript
function QueryRecords(orderByExpression, restriction, limit);
```


#### Parameters
&nbsp;<dl><dt>orderByExpression (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Field name expression used for sort order, include ASC or DESC as needed - does not include ORDER BY; defaults to primary keys.</dd><dt>restriction (Optional)</dt><dd>Type: <a href="T_GSF_Data_Model_RecordRestriction">GSF.Data.Model.RecordRestriction</a><br />Record restriction to apply, if any.</dd><dt>limit (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Limit of number of record to return.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_GSF_Data_Model_TableOperations_1">*T*</a>)<br />An enumerable of modeled table row instances for queried records.

## Remarks
If no record *restriction* or *limit* is provided, all rows will be returned.

## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="Overload_GSF_Data_Model_TableOperations_1_QueryRecords">QueryRecords Overload</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />