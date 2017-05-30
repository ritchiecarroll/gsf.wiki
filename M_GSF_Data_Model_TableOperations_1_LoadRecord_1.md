# TableOperations(*T*).LoadRecord Method (Object[])
 

Creates a new modeled table record queried from the specified *primaryKeys*.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public T LoadRecord(
	params <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] primaryKeys
)
```

**VB**<br />
``` VB
Public Function LoadRecord ( 
	ParamArray primaryKeys As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
) As T
```

**C++**<br />
``` C++
public:
T LoadRecord(
	... array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ primaryKeys
)
```

**F#**<br />
``` F#
member LoadRecord : 
        primaryKeys : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> 'T 

```

**JavaScript**<br />
``` JavaScript
function LoadRecord(... primaryKeys);
```


#### Parameters
&nbsp;<dl><dt>primaryKeys</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />Primary keys values of the record to load.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Data_Model_TableOperations_1">*T*</a><br />New modeled table record queried from the specified *primaryKeys*.

## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="Overload_GSF_Data_Model_TableOperations_1_LoadRecord">LoadRecord Overload</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />