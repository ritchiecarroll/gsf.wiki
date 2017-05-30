# DataRowExtensions.AsDecimal Method (DataRow, String, Decimal)
 

Attempts to type cast the specified column of a  to the defined type.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">decimal</a> AsDecimal(
	this <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> row,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> columnName,
	<a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">decimal</a> valueIfNull
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function AsDecimal ( 
	row As <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>,
	columnName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	valueIfNull As <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a> AsDecimal(
	<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>^ row, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ columnName, 
	<a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a> valueIfNull
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member AsDecimal : 
        row : <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> * 
        columnName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        valueIfNull : <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">decimal</a> -> <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">decimal</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Data.DataRowExtensions.AsDecimal = function(row, columnName, valueIfNull);
```


#### Parameters
&nbsp;<dl><dt>row</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">System.Data.DataRow</a><br />the row</dd><dt>columnName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />the column name</dd><dt>valueIfNull</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">System.Decimal</a><br />the value to replace if null</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/1k2e8atx" target="_blank">Decimal</a><br /> if DBNull, the value otherwise.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Data_DataRowExtensions">DataRowExtensions Class</a><br /><a href="Overload_GSF_Data_DataRowExtensions_AsDecimal">AsDecimal Overload</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />