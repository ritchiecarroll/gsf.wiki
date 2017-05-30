# MethodBaseExtensions.GetFriendlyMethodNameWithClass Method 
 

Gets the friendly method name with class of the provided type, trimming generic parameters.

**Namespace:**&nbsp;<a href="N_GSF_Reflection">GSF.Reflection</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetFriendlyMethodNameWithClass(
	this <a href="http://msdn2.microsoft.com/en-us/library/29c267yf" target="_blank">MethodBase</a> method
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function GetFriendlyMethodNameWithClass ( 
	method As <a href="http://msdn2.microsoft.com/en-us/library/29c267yf" target="_blank">MethodBase</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetFriendlyMethodNameWithClass(
	<a href="http://msdn2.microsoft.com/en-us/library/29c267yf" target="_blank">MethodBase</a>^ method
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member GetFriendlyMethodNameWithClass : 
        method : <a href="http://msdn2.microsoft.com/en-us/library/29c267yf" target="_blank">MethodBase</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Reflection.MethodBaseExtensions.GetFriendlyMethodNameWithClass = function(method);
```


#### Parameters
&nbsp;<dl><dt>method</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/29c267yf" target="_blank">System.Reflection.MethodBase</a><br />Type to get friendly method name with class for.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Friendly method name with class of the provided type, or <a href="http://msdn2.microsoft.com/en-us/library/74wsya52" target="_blank">Empty</a> if *method* is `null`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/29c267yf" target="_blank">MethodBase</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Reflection_MethodBaseExtensions">MethodBaseExtensions Class</a><br /><a href="N_GSF_Reflection">GSF.Reflection Namespace</a><br />