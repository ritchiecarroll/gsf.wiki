# ITableOperations.QueryRecords Method (String, Boolean, Int32, Int32, String)
 

Queries database and returns modeled table records for the specified sorting, paging and search parameters.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a> QueryRecords(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sortField,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ascending,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> page,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> pageSize,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> searchText
)
```

**VB**<br />
``` VB
Function QueryRecords ( 
	sortField As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	ascending As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	page As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	pageSize As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	searchText As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>
```

**C++**<br />
``` C++
<a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>^ QueryRecords(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ sortField, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ascending, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> page, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> pageSize, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ searchText
)
```

**F#**<br />
``` F#
abstract QueryRecords : 
        sortField : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ascending : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        page : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        pageSize : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        searchText : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a> 

```

**JavaScript**<br />
``` JavaScript
function QueryRecords(sortField, ascending, page, pageSize, searchText);
```


#### Parameters
&nbsp;<dl><dt>sortField</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Field name to order-by.</dd><dt>ascending</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Sort ascending flag; set to `false` for descending.</dd><dt>page</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Page number of records to return (1-based).</dd><dt>pageSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Current page size.</dd><dt>searchText</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Text to search.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a><br />An enumerable of modeled table row instances for queried records.

## See Also


#### Reference
<a href="T_GSF_Data_Model_ITableOperations">ITableOperations Interface</a><br /><a href="Overload_GSF_Data_Model_ITableOperations_QueryRecords">QueryRecords Overload</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />