# WebExtensions.RenderResource Method (HtmlHelper, String, Type, Object)
 

Renders a Razor view from an embedded resource.

**Namespace:**&nbsp;<a href="N_GSF_Web">GSF.Web</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/ee461471" target="_blank">MvcHtmlString</a> RenderResource(
	this <a href="http://msdn2.microsoft.com/en-us/library/dd493095" target="_blank">HtmlHelper</a> helper,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> resourceName,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> modelType = null,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> model = null
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function RenderResource ( 
	helper As <a href="http://msdn2.microsoft.com/en-us/library/dd493095" target="_blank">HtmlHelper</a>,
	resourceName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional modelType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> = Nothing,
	Optional model As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> = Nothing
) As <a href="http://msdn2.microsoft.com/en-us/library/ee461471" target="_blank">MvcHtmlString</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/ee461471" target="_blank">MvcHtmlString</a>^ RenderResource(
	<a href="http://msdn2.microsoft.com/en-us/library/dd493095" target="_blank">HtmlHelper</a>^ helper, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ resourceName, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ modelType = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ model = nullptr
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member RenderResource : 
        helper : <a href="http://msdn2.microsoft.com/en-us/library/dd493095" target="_blank">HtmlHelper</a> * 
        resourceName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?modelType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        ?model : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> 
(* Defaults:
        let _modelType = defaultArg modelType null
        let _model = defaultArg model null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/ee461471" target="_blank">MvcHtmlString</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Web.WebExtensions.RenderResource = function(helper, resourceName, modelType, model);
```


#### Parameters
&nbsp;<dl><dt>helper</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd493095" target="_blank">HtmlHelper</a><br />MVC HTML helper instance.</dd><dt>resourceName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Embedded resource name.</dd><dt>modelType (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type of model.</dd><dt>model (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Model instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ee461471" target="_blank">MvcHtmlString</a><br />Rendered resource as an MvcHtmlString.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/dd493095" target="_blank">HtmlHelper</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
If needed by view, define ViewBag.DataContext before rendering resource.

## See Also


#### Reference
<a href="T_GSF_Web_WebExtensions">WebExtensions Class</a><br /><a href="Overload_GSF_Web_WebExtensions_RenderResource">RenderResource Overload</a><br /><a href="N_GSF_Web">GSF.Web Namespace</a><br />