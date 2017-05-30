# TableOperations(*T*).GetFieldType Method 
 

Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> for the specified field.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> GetFieldType(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fieldName
)
```

**VB**<br />
``` VB
Public Function GetFieldType ( 
	fieldName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ GetFieldType(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fieldName
) sealed
```

**F#**<br />
``` F#
abstract GetFieldType : 
        fieldName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> 
override GetFieldType : 
        fieldName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> 
```

**JavaScript**<br />
``` JavaScript
function GetFieldType(fieldName);
```


#### Parameters
&nbsp;<dl><dt>fieldName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Field name to retrieve.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a><br />Field <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> or `null` if field is not found.

#### Implements
<a href="M_GSF_Data_Model_ITableOperations_GetFieldType">ITableOperations.GetFieldType(String)</a><br />

## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />