# TableOperations(*T*).GetPrimaryKeyFieldNames Method 
 

Get the primary key field names for the table; if *escaped* is `true`, also includes any escaping as defined in model.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] GetPrimaryKeyFieldNames(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> escaped = true
)
```

**VB**<br />
``` VB
Public Function GetPrimaryKeyFieldNames ( 
	Optional escaped As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>()
```

**C++**<br />
``` C++
public:
virtual array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ GetPrimaryKeyFieldNames(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> escaped = true
) sealed
```

**F#**<br />
``` F#
abstract GetPrimaryKeyFieldNames : 
        ?escaped : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _escaped = defaultArg escaped true
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] 
override GetPrimaryKeyFieldNames : 
        ?escaped : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _escaped = defaultArg escaped true
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] 
```

**JavaScript**<br />
``` JavaScript
function GetPrimaryKeyFieldNames(escaped);
```


#### Parameters
&nbsp;<dl><dt>escaped (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Flag that determines if field names should include any escaping as defined in the model; defaults to `true`.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>[]<br />Array of primary key field names.

#### Implements
<a href="M_GSF_Data_Model_ITableOperations_GetPrimaryKeyFieldNames">ITableOperations.GetPrimaryKeyFieldNames(Boolean)</a><br />

## Remarks
A field name will only be escaped if the model requested escaping with the <a href="T_GSF_Data_Model_UseEscapedNameAttribute">UseEscapedNameAttribute</a>.

## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />