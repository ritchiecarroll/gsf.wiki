# ClientSideExtensions.MsgBox Method (Control, String, String, MsgBoxStyle, Boolean)
 

Shows a windows application style message box when the *control* is clicked.

**Namespace:**&nbsp;<a href="N_GSF_Web_UI">GSF.Web.UI</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void MsgBox(
	this <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> control,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> prompt,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> title,
	<a href="T_GSF_Web_UI_MsgBoxStyle">MsgBoxStyle</a> buttons,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> doPostBack = false
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub MsgBox ( 
	control As <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>,
	prompt As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	title As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	buttons As <a href="T_GSF_Web_UI_MsgBoxStyle">MsgBoxStyle</a>,
	Optional doPostBack As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void MsgBox(
	<a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>^ control, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ prompt, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ title, 
	<a href="T_GSF_Web_UI_MsgBoxStyle">MsgBoxStyle</a> buttons, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> doPostBack = false
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member MsgBox : 
        control : <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> * 
        prompt : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        title : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        buttons : <a href="T_GSF_Web_UI_MsgBoxStyle">MsgBoxStyle</a> * 
        ?doPostBack : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _doPostBack = defaultArg doPostBack false
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Web.UI.ClientSideExtensions.MsgBox = function(control, prompt, title, buttons, doPostBack);
```


#### Parameters
&nbsp;<dl><dt>control</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">System.Web.UI.Control</a><br /><a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> that will show the message box when clicked.</dd><dt>prompt</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Text that is to be displayed in the message box.</dd><dt>title</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Title of the message box.</dd><dt>buttons</dt><dd>Type: <a href="T_GSF_Web_UI_MsgBoxStyle">GSF.Web.UI.MsgBoxStyle</a><br />Buttons to be displayed in the message box.</dd><dt>doPostBack (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />True if a post-back is to be performed when either OK, Retry, or Yes buttons are clicked in the message box, otherwise False.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions Class</a><br /><a href="Overload_GSF_Web_UI_ClientSideExtensions_MsgBox">MsgBox Overload</a><br /><a href="N_GSF_Web_UI">GSF.Web.UI Namespace</a><br />