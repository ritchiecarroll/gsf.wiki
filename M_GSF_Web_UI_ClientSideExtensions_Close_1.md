# ClientSideExtensions.Close Method (Page, String)
 

Closes the current *page* when it has finished loading in the browser and returns the specified *returnValue* to the web page that opened it.

**Namespace:**&nbsp;<a href="N_GSF_Web_UI">GSF.Web.UI</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void Close(
	this <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> page,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> returnValue = null
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub Close ( 
	page As <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>,
	Optional returnValue As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void Close(
	<a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>^ page, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ returnValue = nullptr
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Close : 
        page : <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> * 
        ?returnValue : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _returnValue = defaultArg returnValue null
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Web.UI.ClientSideExtensions.Close = function(page, returnValue);
```


#### Parameters
&nbsp;<dl><dt>page</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">System.Web.UI.Page</a><br /><a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> to be closed.</dd><dt>returnValue (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Value to be returned to the parent web page.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions Class</a><br /><a href="Overload_GSF_Web_UI_ClientSideExtensions_Close">Close Overload</a><br /><a href="N_GSF_Web_UI">GSF.Web.UI Namespace</a><br />