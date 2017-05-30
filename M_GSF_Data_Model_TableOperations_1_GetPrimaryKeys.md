# TableOperations(*T*).GetPrimaryKeys Method (DataRow)
 

Gets the primary key values from the specified *row*.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] GetPrimaryKeys(
	<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> row
)
```

**VB**<br />
``` VB
Public Function GetPrimaryKeys ( 
	row As <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
```

**C++**<br />
``` C++
public:
virtual array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ GetPrimaryKeys(
	<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>^ row
) sealed
```

**F#**<br />
``` F#
abstract GetPrimaryKeys : 
        row : <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> -> <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] 
override GetPrimaryKeys : 
        row : <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> -> <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] 
```

**JavaScript**<br />
``` JavaScript
function GetPrimaryKeys(row);
```


#### Parameters
&nbsp;<dl><dt>row</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">System.Data.DataRow</a><br /><a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> of queried data.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[]<br />Primary key values from the specified *row*.

#### Implements
<a href="M_GSF_Data_Model_ITableOperations_GetPrimaryKeys">ITableOperations.GetPrimaryKeys(DataRow)</a><br />

## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="Overload_GSF_Data_Model_TableOperations_1_GetPrimaryKeys">GetPrimaryKeys Overload</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />