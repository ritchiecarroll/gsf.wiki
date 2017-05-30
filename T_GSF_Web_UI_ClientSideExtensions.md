# ClientSideExtensions Class
 

Defines javascript client-side extensions for web controls.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Web.UI.ClientSideExtensions<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_UI">GSF.Web.UI</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class ClientSideExtensions
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class ClientSideExtensions
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class ClientSideExtensions abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type ClientSideExtensions =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.UI.ClientSideExtensions = function();

Type.createClass(
	'GSF.Web.UI.ClientSideExtensions');
```

The ClientSideExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_BringToFront">BringToFront</a></td><td>
Brings the *page*'s browser window to the foreground.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_Close">Close(Control, String)</a></td><td>
Closes the current page when the *control* is clicked and returns the specified *returnValue* to the web page that opened it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_Close_1">Close(Page, String)</a></td><td>
Closes the current *page* when it has finished loading in the browser and returns the specified *returnValue* to the web page that opened it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_JavaScriptDecode">JavaScriptDecode</a></td><td>
Decodes JavaScript characters from given string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_JavaScriptEncode">JavaScriptEncode</a></td><td>
Performs JavaScript encoding on given string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_MsgBox">MsgBox(Control, String, String, MsgBoxStyle, Boolean)</a></td><td>
Shows a windows application style message box when the *control* is clicked.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_MsgBox_1">MsgBox(Page, String, String, MsgBoxStyle, Boolean)</a></td><td>
Shows a windows application style message box when the *page* has loaded.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_PushToBack">PushToBack</a></td><td>
Pushes the *page*'s browser window to the background.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_Refresh">Refresh(Control)</a></td><td>
Registers the *control* to perform a page refresh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_Refresh_1">Refresh(Page, Boolean)</a></td><td>
Registers this *page* to perform a page refresh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_SetDefaultButton">SetDefaultButton</a></td><td>
Registers a default button to be activated when the ENTER key is pressed inside this *textbox*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_SetSubmitOnce">SetSubmitOnce</a></td><td>
Registers the *button* to be disabled after one click to prevent multiple postbacks.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_Show">Show(Control, String, Int32, Int32, Int32, Int32, Boolean, Boolean, Boolean, Boolean)</a></td><td>
Shows a modeless popup window for the specified web page *url* when the *control* is clicked.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_Show_1">Show(Page, String, Int32, Int32, Int32, Int32, Boolean, Boolean, Boolean, Boolean)</a></td><td>
Shows a modeless popup window for the specified web page *url* when the *page* has loaded.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_ShowDialog">ShowDialog(Control, String, Control, Int32, Int32, Int32, Int32, Boolean, Boolean, Boolean, Boolean)</a></td><td>
Shows a modal popup window for the specified web page *url* when the *control* is clicked.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_ShowDialog_1">ShowDialog(Page, String, Control, Int32, Int32, Int32, Int32, Boolean, Boolean, Boolean, Boolean)</a></td><td>
Shows a modal popup window for the specified web page *url* when the *page* has loaded.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_ShowPopup">ShowPopup(Control, String, Int32, Int32, Int32, Int32, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean)</a></td><td>
Shows a popup for the specified web page *url* when the *control* is clicked.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_ShowPopup_1">ShowPopup(Page, String, Int32, Int32, Int32, Int32, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean)</a></td><td>
Shows a popup for the specified web page *url* when the *page* has loaded.</td></tr></table>&nbsp;
<a href="#clientsideextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Web_UI">GSF.Web.UI Namespace</a><br />