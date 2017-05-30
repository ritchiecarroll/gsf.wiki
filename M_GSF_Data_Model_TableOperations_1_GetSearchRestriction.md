# TableOperations(*T*).GetSearchRestriction Method 
 

Generates a <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> based on fields marked with <a href="T_GSF_Data_Model_SearchableAttribute">SearchableAttribute</a> and specified *searchText*.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> GetSearchRestriction(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> searchText
)
```

**VB**<br />
``` VB
Public Function GetSearchRestriction ( 
	searchText As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>
```

**C++**<br />
``` C++
public:
virtual <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>^ GetSearchRestriction(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ searchText
) sealed
```

**F#**<br />
``` F#
abstract GetSearchRestriction : 
        searchText : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> 
override GetSearchRestriction : 
        searchText : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> 
```

**JavaScript**<br />
``` JavaScript
function GetSearchRestriction(searchText);
```


#### Parameters
&nbsp;<dl><dt>searchText</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Text to search.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a><br /><a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> based on fields marked with <a href="T_GSF_Data_Model_SearchableAttribute">SearchableAttribute</a> and specified *searchText*.

#### Implements
<a href="M_GSF_Data_Model_ITableOperations_GetSearchRestriction">ITableOperations.GetSearchRestriction(String)</a><br />

## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />