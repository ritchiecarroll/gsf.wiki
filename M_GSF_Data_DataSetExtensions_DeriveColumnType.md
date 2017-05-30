# DataSetExtensions.DeriveColumnType Method 
 

Gets column object <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> from given <a href="T_GSF_Data_DataType">DataType</a>.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> DeriveColumnType(
	this <a href="T_GSF_Data_DataType">DataType</a> dataType
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function DeriveColumnType ( 
	dataType As <a href="T_GSF_Data_DataType">DataType</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ DeriveColumnType(
	<a href="T_GSF_Data_DataType">DataType</a> dataType
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member DeriveColumnType : 
        dataType : <a href="T_GSF_Data_DataType">DataType</a> -> <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Data.DataSetExtensions.DeriveColumnType = function(dataType);
```


#### Parameters
&nbsp;<dl><dt>dataType</dt><dd>Type: <a href="T_GSF_Data_DataType">GSF.Data.DataType</a><br /><a href="T_GSF_Data_DataType">DataType</a> to derive object <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> from.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a><br />Object <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> derived from given <a href="T_GSF_Data_DataType">DataType</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_GSF_Data_DataType">DataType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Data_DataSetExtensions">DataSetExtensions Class</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />