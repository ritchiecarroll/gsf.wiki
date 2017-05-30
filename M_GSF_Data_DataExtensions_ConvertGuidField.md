# DataExtensions.ConvertGuidField Method 
 

Parses a Guid from a database field that is a Guid type or a string representing a Guid.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> ConvertGuidField(
	this <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> row,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> field,
	<a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>> defaultValue = null
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function ConvertGuidField ( 
	row As <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>,
	field As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional defaultValue As <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>) = Nothing
) As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> ConvertGuidField(
	<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>^ row, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ field, 
	<a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>> defaultValue = nullptr
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member ConvertGuidField : 
        row : <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> * 
        field : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?defaultValue : <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>> 
(* Defaults:
        let _defaultValue = defaultArg defaultValue null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Data.DataExtensions.ConvertGuidField = function(row, field, defaultValue);
```


#### Parameters
&nbsp;<dl><dt>row</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">System.Data.DataRow</a><br />The input <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>, which acts as the this instance for the extension method.</dd><dt>field</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the column to return the value of.</dd><dt>defaultValue (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>)<br />The value to be substituted if <a href="http://msdn2.microsoft.com/en-us/library/3e77ezy5" target="_blank">Value</a> is retrieved; defaults to <a href="http://msdn2.microsoft.com/en-us/library/tek32c92" target="_blank">Empty</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> value of the <a href="http://msdn2.microsoft.com/en-us/library/8a7cyy8d" target="_blank">DataColumn</a> specified by *field*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Data_DataExtensions">DataExtensions Class</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />