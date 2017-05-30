# ClientSideExtensions.ShowDialog Method (Control, String, Control, Int32, Int32, Int32, Int32, Boolean, Boolean, Boolean, Boolean)
 

Shows a modal popup window for the specified web page *url* when the *control* is clicked.

**Namespace:**&nbsp;<a href="N_GSF_Web_UI">GSF.Web.UI</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void ShowDialog(
	this <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> control,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> url,
	<a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> dialogResultHolder = null,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> height = 400,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> width = 600,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> left = 0,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> top = 0,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> center = true,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> help = false,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> resizable = false,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> status = false
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub ShowDialog ( 
	control As <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>,
	url As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional dialogResultHolder As <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> = Nothing,
	Optional height As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 400,
	Optional width As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 600,
	Optional left As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 0,
	Optional top As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 0,
	Optional center As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true,
	Optional help As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false,
	Optional resizable As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false,
	Optional status As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void ShowDialog(
	<a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>^ control, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ url, 
	<a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>^ dialogResultHolder = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> height = 400, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> width = 600, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> left = 0, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> top = 0, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> center = true, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> help = false, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> resizable = false, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> status = false
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member ShowDialog : 
        control : <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> * 
        url : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?dialogResultHolder : <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> * 
        ?height : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?width : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?left : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?top : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?center : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?help : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?resizable : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?status : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _dialogResultHolder = defaultArg dialogResultHolder null
        let _height = defaultArg height 400
        let _width = defaultArg width 600
        let _left = defaultArg left 0
        let _top = defaultArg top 0
        let _center = defaultArg center true
        let _help = defaultArg help false
        let _resizable = defaultArg resizable false
        let _status = defaultArg status false
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Web.UI.ClientSideExtensions.ShowDialog = function(control, url, dialogResultHolder, height, width, left, top, center, help, resizable, status);
```


#### Parameters
&nbsp;<dl><dt>control</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">System.Web.UI.Control</a><br /><a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> that will show the popup window when clicked.</dd><dt>url</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Web page url for which the popup windows is to be shown.</dd><dt>dialogResultHolder (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">System.Web.UI.Control</a><br /><a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> whose text is to updated with the text returned by the web page displayed in the popup window.</dd><dt>height (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Height of the popup window.</dd><dt>width (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Width of the popup window.</dd><dt>left (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Location of the popup window on X-axis.</dd><dt>top (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Location of the popup window on Y-axis.</dd><dt>center (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />True if the popup window is to be centered, otherwise False.</dd><dt>help (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />True if help button is to be displayed, otherwise False.</dd><dt>resizable (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />True if the popup window can be resized, otherwise False.</dd><dt>status (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />True if the status bar is to be displayed, otherwise False.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions Class</a><br /><a href="Overload_GSF_Web_UI_ClientSideExtensions_ShowDialog">ShowDialog Overload</a><br /><a href="N_GSF_Web_UI">GSF.Web.UI Namespace</a><br />