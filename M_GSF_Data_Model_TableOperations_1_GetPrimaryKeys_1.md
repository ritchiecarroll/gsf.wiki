# TableOperations(*T*).GetPrimaryKeys Method (*T*)
 

Gets the primary key values from the specified *record*.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] GetPrimaryKeys(
	T record
)
```

**VB**<br />
``` VB
Public Function GetPrimaryKeys ( 
	record As T
) As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
```

**C++**<br />
``` C++
public:
array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ GetPrimaryKeys(
	T record
)
```

**F#**<br />
``` F#
member GetPrimaryKeys : 
        record : 'T -> <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] 

```

**JavaScript**<br />
``` JavaScript
function GetPrimaryKeys(record);
```


#### Parameters
&nbsp;<dl><dt>record</dt><dd>Type: <a href="T_GSF_Data_Model_TableOperations_1">*T*</a><br />Record of data to retrieve primary keys from.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[]<br />Primary key values from the specified *record*.

## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="Overload_GSF_Data_Model_TableOperations_1_GetPrimaryKeys">GetPrimaryKeys Overload</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />