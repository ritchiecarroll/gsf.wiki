# WebExtensions.ToAbsoluteUrl Method 
 

Converts relative URL to an absolute URL.

**Namespace:**&nbsp;<a href="N_GSF_Web">GSF.Web</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ToAbsoluteUrl(
	this <a href="http://msdn2.microsoft.com/en-us/library/dd493095" target="_blank">HtmlHelper</a> helper,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> url
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function ToAbsoluteUrl ( 
	helper As <a href="http://msdn2.microsoft.com/en-us/library/dd493095" target="_blank">HtmlHelper</a>,
	url As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ToAbsoluteUrl(
	<a href="http://msdn2.microsoft.com/en-us/library/dd493095" target="_blank">HtmlHelper</a>^ helper, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ url
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member ToAbsoluteUrl : 
        helper : <a href="http://msdn2.microsoft.com/en-us/library/dd493095" target="_blank">HtmlHelper</a> * 
        url : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Web.WebExtensions.ToAbsoluteUrl = function(helper, url);
```


#### Parameters
&nbsp;<dl><dt>helper</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd493095" target="_blank">HtmlHelper</a><br />MVC HTML helper instance.</dd><dt>url</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Relative URL.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Absolute URL.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/dd493095" target="_blank">HtmlHelper</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Web_WebExtensions">WebExtensions Class</a><br /><a href="N_GSF_Web">GSF.Web Namespace</a><br />