# SecurityHub.SearchUserAccounts Method (String, Int32)
 

Searches user accounts by resolved names limited to the specified number of records.

**Namespace:**&nbsp;<a href="N_GSF_Web_Security">GSF.Web.Security</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Web_Model_IDLabel">IDLabel</a>> SearchUserAccounts(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> searchText,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> limit
)
```

**VB**<br />
``` VB
Public Function SearchUserAccounts ( 
	searchText As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	limit As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_Web_Model_IDLabel">IDLabel</a>)
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Web_Model_IDLabel">IDLabel</a>^>^ SearchUserAccounts(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ searchText, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> limit
)
```

**F#**<br />
``` F#
member SearchUserAccounts : 
        searchText : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        limit : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Web_Model_IDLabel">IDLabel</a>> 

```

**JavaScript**<br />
``` JavaScript
function SearchUserAccounts(searchText, limit);
```


#### Parameters
&nbsp;<dl><dt>searchText</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Search text to lookup.</dd><dt>limit</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Limit of number of record to return.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_GSF_Web_Model_IDLabel">IDLabel</a>)<br />Search results as "IDLabel" instances - serialized as JSON [{ id : "value", label : "name" }, ...]; useful for dynamic lookup lists.

## See Also


#### Reference
<a href="T_GSF_Web_Security_SecurityHub">SecurityHub Class</a><br /><a href="Overload_GSF_Web_Security_SecurityHub_SearchUserAccounts">SearchUserAccounts Overload</a><br /><a href="N_GSF_Web_Security">GSF.Web.Security Namespace</a><br />