# WebExtensions.IncludeResouce Method 
 

Includes an embedded resource directly into an MVC view page.

**Namespace:**&nbsp;<a href="N_GSF_Web">GSF.Web</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/ee461471" target="_blank">MvcHtmlString</a> IncludeResouce(
	this <a href="http://msdn2.microsoft.com/en-us/library/dd493095" target="_blank">HtmlHelper</a> helper,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> resourceName
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function IncludeResouce ( 
	helper As <a href="http://msdn2.microsoft.com/en-us/library/dd493095" target="_blank">HtmlHelper</a>,
	resourceName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/ee461471" target="_blank">MvcHtmlString</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/ee461471" target="_blank">MvcHtmlString</a>^ IncludeResouce(
	<a href="http://msdn2.microsoft.com/en-us/library/dd493095" target="_blank">HtmlHelper</a>^ helper, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ resourceName
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member IncludeResouce : 
        helper : <a href="http://msdn2.microsoft.com/en-us/library/dd493095" target="_blank">HtmlHelper</a> * 
        resourceName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/ee461471" target="_blank">MvcHtmlString</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Web.WebExtensions.IncludeResouce = function(helper, resourceName);
```


#### Parameters
&nbsp;<dl><dt>helper</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd493095" target="_blank">HtmlHelper</a><br />MVC HTML helper instance.</dd><dt>resourceName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Resource to include.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ee461471" target="_blank">MvcHtmlString</a><br />Resource as an MvcHtmlString.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/dd493095" target="_blank">HtmlHelper</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Web_WebExtensions">WebExtensions Class</a><br /><a href="N_GSF_Web">GSF.Web Namespace</a><br />