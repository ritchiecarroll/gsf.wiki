# ClientSideExtensions.SetSubmitOnce Method 
 

Registers the *button* to be disabled after one click to prevent multiple postbacks.

**Namespace:**&nbsp;<a href="N_GSF_Web_UI">GSF.Web.UI</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void SetSubmitOnce(
	this <a href="http://msdn2.microsoft.com/en-us/library/3e83tsk6" target="_blank">Button</a> button
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub SetSubmitOnce ( 
	button As <a href="http://msdn2.microsoft.com/en-us/library/3e83tsk6" target="_blank">Button</a>
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void SetSubmitOnce(
	<a href="http://msdn2.microsoft.com/en-us/library/3e83tsk6" target="_blank">Button</a>^ button
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member SetSubmitOnce : 
        button : <a href="http://msdn2.microsoft.com/en-us/library/3e83tsk6" target="_blank">Button</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Web.UI.ClientSideExtensions.SetSubmitOnce = function(button);
```


#### Parameters
&nbsp;<dl><dt>button</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3e83tsk6" target="_blank">System.Web.UI.WebControls.Button</a><br /><a href="http://msdn2.microsoft.com/en-us/library/3e83tsk6" target="_blank">Button</a> for which submit once script is to be registered.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/3e83tsk6" target="_blank">Button</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions Class</a><br /><a href="N_GSF_Web_UI">GSF.Web.UI Namespace</a><br />