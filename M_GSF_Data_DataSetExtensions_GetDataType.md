# DataSetExtensions.GetDataType Method 
 

Attempts to derive <a href="T_GSF_Data_DataType">DataType</a> based on object <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Data_DataType">DataType</a> GetDataType(
	this <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> objectType,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> assumeStringForUnknownTypes = true
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function GetDataType ( 
	objectType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>,
	Optional assumeStringForUnknownTypes As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
) As <a href="T_GSF_Data_DataType">DataType</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="T_GSF_Data_DataType">DataType</a> GetDataType(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ objectType, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> assumeStringForUnknownTypes = true
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member GetDataType : 
        objectType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        ?assumeStringForUnknownTypes : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _assumeStringForUnknownTypes = defaultArg assumeStringForUnknownTypes true
*)
-> <a href="T_GSF_Data_DataType">DataType</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Data.DataSetExtensions.GetDataType = function(objectType, assumeStringForUnknownTypes);
```


#### Parameters
&nbsp;<dl><dt>objectType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br /><a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of object to test.</dd><dt>assumeStringForUnknownTypes (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Flag to determine if unknown column types should be serialized as strings.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Data_DataType">DataType</a><br />Derived <a href="T_GSF_Data_DataType">DataType</a> based on object <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> if matched; otherwise <a href="T_GSF_Data_DataType">Object</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Data_DataSetExtensions">DataSetExtensions Class</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />