# StringExtensions.ToUnsecureString Method 
 

Converts the given <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a> into a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ToUnsecureString(
	this <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a> value
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function ToUnsecureString ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ToUnsecureString(
	<a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>^ value
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member ToUnsecureString : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.StringExtensions.ToUnsecureString = function(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">System.Security.SecureString</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a> to be converted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The given <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a> as a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
This method is UNSAFE, as it stores your secure string data in clear text in memory. Since strings are immutable, that memory cannot be cleaned up until all references to the string are removed and the garbage collector deallocates it. Only use this method to interface with APIs that do not support the use of <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a> for sensitive text data.

## See Also


#### Reference
<a href="T_GSF_StringExtensions">StringExtensions Class</a><br /><a href="N_GSF">GSF Namespace</a><br />