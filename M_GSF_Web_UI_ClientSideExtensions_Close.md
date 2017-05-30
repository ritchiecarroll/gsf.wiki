# ClientSideExtensions.Close Method (Control, String)
 

Closes the current page when the *control* is clicked and returns the specified *returnValue* to the web page that opened it.

**Namespace:**&nbsp;<a href="N_GSF_Web_UI">GSF.Web.UI</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void Close(
	this <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> control,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> returnValue = null
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub Close ( 
	control As <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>,
	Optional returnValue As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void Close(
	<a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>^ control, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ returnValue = nullptr
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Close : 
        control : <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> * 
        ?returnValue : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _returnValue = defaultArg returnValue null
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Web.UI.ClientSideExtensions.Close = function(control, returnValue);
```


#### Parameters
&nbsp;<dl><dt>control</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">System.Web.UI.Control</a><br /><a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> that will close the current web page when clicked.</dd><dt>returnValue (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Value to be returned to the parent web page.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions Class</a><br /><a href="Overload_GSF_Web_UI_ClientSideExtensions_Close">Close Overload</a><br /><a href="N_GSF_Web_UI">GSF.Web.UI Namespace</a><br />