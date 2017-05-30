# ClientSideExtensions.Refresh Method (Page, Boolean)
 

Registers this *page* to perform a page refresh.

**Namespace:**&nbsp;<a href="N_GSF_Web_UI">GSF.Web.UI</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void Refresh(
	this <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> page,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> refreshOnLoad = false
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub Refresh ( 
	page As <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>,
	Optional refreshOnLoad As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void Refresh(
	<a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>^ page, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> refreshOnLoad = false
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Refresh : 
        page : <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> * 
        ?refreshOnLoad : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _refreshOnLoad = defaultArg refreshOnLoad false
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Web.UI.ClientSideExtensions.Refresh = function(page, refreshOnLoad);
```


#### Parameters
&nbsp;<dl><dt>page</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">System.Web.UI.Page</a><br /><a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> to refresh.</dd><dt>refreshOnLoad (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Refreshes the *page* after the page content has loaded.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions Class</a><br /><a href="Overload_GSF_Web_UI_ClientSideExtensions_Refresh">Refresh Overload</a><br /><a href="N_GSF_Web_UI">GSF.Web.UI Namespace</a><br />