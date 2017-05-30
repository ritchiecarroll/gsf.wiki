# XmlExtensions.Format Method 
 

Formats the contents of an XML element and returns the result.

**Namespace:**&nbsp;<a href="N_GSF_Xml">GSF.Xml</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> Format(
	this <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a> element
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function Format ( 
	element As <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ Format(
	<a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>^ element
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Format : 
        element : <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a> -> <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Xml.XmlExtensions.Format = function(element);
```


#### Parameters
&nbsp;<dl><dt>element</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">System.Xml.Linq.XElement</a><br />The elements whose contents are to be formatted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />The formatted contents of the elements.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
The format to be used is determined by the `type` and `spec` attributes of the element. The `type` attribute should be the fully qualified type name of an <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a> type. The `spec` attribute defines the format string to be used when formatting the contents. If `type` or `spec` are not defined or if `type` resovles to a type that is not <a href="http://msdn2.microsoft.com/en-us/library/bk5yxz0f" target="_blank">IFormattable</a>, the contents are not formatted and are returned as-is.

## See Also


#### Reference
<a href="T_GSF_Xml_XmlExtensions">XmlExtensions Class</a><br /><a href="N_GSF_Xml">GSF.Xml Namespace</a><br />