# TableOperations(*T*).LoadRecord Method (DataRow)
 

Creates a new modeled table record queried from the specified *row*.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public T LoadRecord(
	<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> row
)
```

**VB**<br />
``` VB
Public Function LoadRecord ( 
	row As <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>
) As T
```

**C++**<br />
``` C++
public:
T LoadRecord(
	<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>^ row
)
```

**F#**<br />
``` F#
member LoadRecord : 
        row : <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> -> 'T 

```

**JavaScript**<br />
``` JavaScript
function LoadRecord(row);
```


#### Parameters
&nbsp;<dl><dt>row</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">System.Data.DataRow</a><br /><a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> of queried data to be loaded.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Data_Model_TableOperations_1">*T*</a><br />New modeled table record queried from the specified *row*.

## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="Overload_GSF_Data_Model_TableOperations_1_LoadRecord">LoadRecord Overload</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />