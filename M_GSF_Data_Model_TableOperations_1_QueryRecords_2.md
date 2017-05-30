# TableOperations(*T*).QueryRecords Method (String, Boolean, Int32, Int32, RecordRestriction)
 

Queries database and returns modeled table records for the specified sorting and paging parameters.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T> QueryRecords(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sortField,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ascending,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> page,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> pageSize,
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> restriction = null
)
```

**VB**<br />
``` VB
Public Function QueryRecords ( 
	sortField As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	ascending As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	page As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	pageSize As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	Optional restriction As <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> = Nothing
) As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of T)
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>^ QueryRecords(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ sortField, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ascending, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> page, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> pageSize, 
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>^ restriction = nullptr
)
```

**F#**<br />
``` F#
member QueryRecords : 
        sortField : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ascending : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        page : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        pageSize : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?restriction : <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> 
(* Defaults:
        let _restriction = defaultArg restriction null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> 

```

**JavaScript**<br />
``` JavaScript
function QueryRecords(sortField, ascending, page, pageSize, restriction);
```


#### Parameters
&nbsp;<dl><dt>sortField</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Field name to order-by.</dd><dt>ascending</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Sort ascending flag; set to `false` for descending.</dd><dt>page</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Page number of records to return (1-based).</dd><dt>pageSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Current page size.</dd><dt>restriction (Optional)</dt><dd>Type: <a href="T_GSF_Data_Model_RecordRestriction">GSF.Data.Model.RecordRestriction</a><br />Record restriction to apply, if any.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_GSF_Data_Model_TableOperations_1">*T*</a>)<br />An enumerable of modeled table row instances for queried records.

## Remarks

This function is used for record paging. Primary keys are cached server-side, typically per user session, to maintain desired per-page sort order. Call <a href="M_GSF_Data_Model_TableOperations_1_ClearPrimaryKeyCache">ClearPrimaryKeyCache()</a> to manually clear cache when table contents are known to have changed.


## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="Overload_GSF_Data_Model_TableOperations_1_QueryRecords">QueryRecords Overload</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />