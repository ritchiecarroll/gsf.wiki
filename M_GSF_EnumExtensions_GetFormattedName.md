# EnumExtensions.GetFormattedName Method 
 

Retrieves a formatted name of the value that this <a href="http://msdn2.microsoft.com/en-us/library/1zt1ybx4" target="_blank">Enum</a> represents for visual display.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetFormattedName(
	this <a href="http://msdn2.microsoft.com/en-us/library/1zt1ybx4" target="_blank">Enum</a> enumeration
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function GetFormattedName ( 
	enumeration As <a href="http://msdn2.microsoft.com/en-us/library/1zt1ybx4" target="_blank">Enum</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetFormattedName(
	<a href="http://msdn2.microsoft.com/en-us/library/1zt1ybx4" target="_blank">Enum</a>^ enumeration
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member GetFormattedName : 
        enumeration : <a href="http://msdn2.microsoft.com/en-us/library/1zt1ybx4" target="_blank">Enum</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.EnumExtensions.GetFormattedName = function(enumeration);
```


#### Parameters
&nbsp;<dl><dt>enumeration</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1zt1ybx4" target="_blank">System.Enum</a><br /><a href="http://msdn2.microsoft.com/en-us/library/1zt1ybx4" target="_blank">Enum</a> to operate on.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Formatted enumeration name of the specified value for visual display.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/1zt1ybx4" target="_blank">Enum</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_EnumExtensions">EnumExtensions Class</a><br /><a href="N_GSF">GSF Namespace</a><br />