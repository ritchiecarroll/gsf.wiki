# ITableOperations.GetPrimaryKeyFieldNames Method 
 

Get the primary key field names for the table; if *escaped* is `true`, also includes any escaping as defined in model.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] GetPrimaryKeyFieldNames(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> escaped
)
```

**VB**<br />
``` VB
Function GetPrimaryKeyFieldNames ( 
	escaped As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>()
```

**C++**<br />
``` C++
array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ GetPrimaryKeyFieldNames(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> escaped
)
```

**F#**<br />
``` F#
abstract GetPrimaryKeyFieldNames : 
        escaped : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] 

```

**JavaScript**<br />
``` JavaScript
function GetPrimaryKeyFieldNames(escaped);
```


#### Parameters
&nbsp;<dl><dt>escaped</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Flag that determines if field names should include any escaping as defined in the model.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>[]<br />Array of primary key field names.

## Remarks
A field name will only be escaped if the model requested escaping with the <a href="T_GSF_Data_Model_UseEscapedNameAttribute">UseEscapedNameAttribute</a>.

## See Also


#### Reference
<a href="T_GSF_Data_Model_ITableOperations">ITableOperations Interface</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />