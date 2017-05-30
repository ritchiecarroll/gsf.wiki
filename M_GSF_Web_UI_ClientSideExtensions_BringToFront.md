# ClientSideExtensions.BringToFront Method 
 

Brings the *page*'s browser window to the foreground.

**Namespace:**&nbsp;<a href="N_GSF_Web_UI">GSF.Web.UI</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void BringToFront(
	this <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> page
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub BringToFront ( 
	page As <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void BringToFront(
	<a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>^ page
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member BringToFront : 
        page : <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Web.UI.ClientSideExtensions.BringToFront = function(page);
```


#### Parameters
&nbsp;<dl><dt>page</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">System.Web.UI.Page</a><br /><a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> to be brought to the foreground.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions Class</a><br /><a href="N_GSF_Web_UI">GSF.Web.UI Namespace</a><br />