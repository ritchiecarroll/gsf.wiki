# SecurityHub.SearchUserAccounts Method (String)
 

Searches user accounts by resolved names with no limit on total returned records.

**Namespace:**&nbsp;<a href="N_GSF_Web_Security">GSF.Web.Security</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Web_Model_IDLabel">IDLabel</a>> SearchUserAccounts(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> searchText
)
```

**VB**<br />
``` VB
Public Function SearchUserAccounts ( 
	searchText As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_Web_Model_IDLabel">IDLabel</a>)
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Web_Model_IDLabel">IDLabel</a>^>^ SearchUserAccounts(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ searchText
)
```

**F#**<br />
``` F#
member SearchUserAccounts : 
        searchText : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Web_Model_IDLabel">IDLabel</a>> 

```

**JavaScript**<br />
``` JavaScript
function SearchUserAccounts(searchText);
```


#### Parameters
&nbsp;<dl><dt>searchText</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Search text to lookup.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_GSF_Web_Model_IDLabel">IDLabel</a>)<br />Search results as "IDLabel" instances - serialized as JSON [{ id : "value", label : "name" }, ...]; useful for dynamic lookup lists.

## See Also


#### Reference
<a href="T_GSF_Web_Security_SecurityHub">SecurityHub Class</a><br /><a href="Overload_GSF_Web_Security_SecurityHub_SearchUserAccounts">SearchUserAccounts Overload</a><br /><a href="N_GSF_Web_Security">GSF.Web.Security Namespace</a><br />