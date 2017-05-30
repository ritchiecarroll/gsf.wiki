# SecurityPortal Class
 

Embedded web page used by secure ASP.NET web sites for security related tasks.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">System.Web.UI.Control</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">System.Web.UI.TemplateControl</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">System.Web.UI.Page</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Web.Embedded.SecurityPortal<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Embedded">GSF.Web.Embedded</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class SecurityPortal : <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>
```

**VB**<br />
``` VB
Public Class SecurityPortal
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>
```

**C++**<br />
``` C++
public ref class SecurityPortal : public <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>
```

**F#**<br />
``` F#
type SecurityPortal =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Embedded.SecurityPortal = function();

Type.createClass(
	'GSF.Web.Embedded.SecurityPortal',
	<a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>);
```

The SecurityPortal type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Embedded_SecurityPortal__ctor">SecurityPortal</a></td><td>
Initializes a new instance of the SecurityPortal class</td></tr></table>&nbsp;
<a href="#securityportal-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/20fz117d" target="_blank">Adapter</a></td><td>
Gets the browser-specific adapter for the control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/aabkk236" target="_blank">Application</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/1z8xy27x" target="_blank">HttpApplicationState</a> object for the current Web request.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3h8d6wx" target="_blank">AppRelativeTemplateSourceDirectory</a></td><td>
Gets or sets the application-relative virtual directory of the <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> or <a href="http://msdn2.microsoft.com/en-us/library/cdhdhykx" target="_blank">UserControl</a> object that contains this control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zh9b205d" target="_blank">AppRelativeVirtualPath</a></td><td>
Gets or sets the application-relative, virtual directory path to the file from which the control is parsed and compiled.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/h53xed4c" target="_blank">AspCompatMode</a></td><td>
Sets a value indicating whether the page can be executed on a single-threaded apartment (STA) thread.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3c0618e3" target="_blank">AsyncMode</a></td><td>
Sets a value indicating whether the page is processed synchronously or asynchronously.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153482" target="_blank">AsyncTimeout</a></td><td>
Gets or sets a value indicating the time-out interval used when processing asynchronous tasks.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1e2ah1sh" target="_blank">AutoHandlers</a></td><td> **Obsolete. **
The <a href="http://msdn2.microsoft.com/en-us/library/1e2ah1sh" target="_blank">AutoHandlers</a> property has been deprecated in ASP.NET NET&nbsp;2.0. It is used by generated classes and is not intended for use within your code.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/cc452526" target="_blank">AutoPostBackControl</a></td><td>
Gets or sets the control in the page that is used to perform postbacks.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ccay51da" target="_blank">BindingContainer</a></td><td>
Gets the control that contains this control's data binding.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/cbed807e" target="_blank">Buffer</a></td><td>
Sets a value indicating whether the page output is buffered.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7ked4f7y" target="_blank">Cache</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/8bx0tk8a" target="_blank">Cache</a> object associated with the application in which the page resides.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/65yw7hk0" target="_blank">ChildControlsCreated</a></td><td>
Gets a value that indicates whether the server control's child controls have been created.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4c61cw6c" target="_blank">ClientID</a></td><td>
Gets the control ID for HTML markup that is generated by ASP.NET.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd271123" target="_blank">ClientIDMode</a></td><td>
Gets or sets the algorithm that is used to generate the value of the <a href="http://msdn2.microsoft.com/en-us/library/4c61cw6c" target="_blank">ClientID</a> property.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153142" target="_blank">ClientIDSeparator</a></td><td>
Gets a character value representing the separator character used in the <a href="http://msdn2.microsoft.com/en-us/library/4c61cw6c" target="_blank">ClientID</a> property.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/69kbfw7b" target="_blank">ClientQueryString</a></td><td>
Gets the query string portion of the requested URL.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/fedca103" target="_blank">ClientScript</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/0skaxdwf" target="_blank">ClientScriptManager</a> object used to manage, register, and add script to the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/szahd1a1" target="_blank">ClientTarget</a></td><td>
Gets or sets a value that allows you to override automatic detection of browser capabilities and to specify how a page is rendered for particular browser clients.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/55skcwty" target="_blank">CodePage</a></td><td>
Sets the code page identifier for the current <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7s4kbfya" target="_blank">ContentType</a></td><td>
Sets the HTTP MIME type for the <a href="http://msdn2.microsoft.com/en-us/library/dhy78ycf" target="_blank">HttpResponse</a> object associated with the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/80ht163f" target="_blank">Context</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/x08ey989" target="_blank">HttpContext</a> object associated with the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/01d34dzb" target="_blank">Controls</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/kbe31ba9" target="_blank">ControlCollection</a> object that represents the child controls for a specified server control in the UI hierarchy.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xd6b45xt" target="_blank">Culture</a></td><td>
Sets the culture ID for the <a href="http://msdn2.microsoft.com/en-us/library/bkb1k2x8" target="_blank">Thread</a> object associated with the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd271102" target="_blank">DataItemContainer</a></td><td>
Gets a reference to the naming container if the naming container implements <a href="http://msdn2.microsoft.com/en-us/library/0dffe8ww" target="_blank">IDataItemContainer</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd271122" target="_blank">DataKeysContainer</a></td><td>
Gets a reference to the naming container if the naming container implements <a href="http://msdn2.microsoft.com/en-us/library/dd289687" target="_blank">IDataKeysControl</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/e67xet17" target="_blank">DesignMode</a></td><td>
Gets a value indicating whether a control is being used on a design surface.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms223535" target="_blank">EnableEventValidation</a></td><td>
Gets or sets a value indicating whether the page validates postback and callback events.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153611" target="_blank">EnableTheming</a></td><td>
Gets or sets a Boolean value indicating whether themes apply to the control that is derived from the <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a> class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/0habctc1" target="_blank">EnableViewState</a></td><td>
Gets or sets a value indicating whether the page maintains its view state, and the view state of any server controls it contains, when the current page request ends.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/02fehahk" target="_blank">EnableViewStateMac</a></td><td>
Gets or sets a value indicating whether ASP.NET should check message authentication codes (MAC) in the page's view state when the page is posted back from the client.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/70s3yyh1" target="_blank">ErrorPage</a></td><td>
Gets or sets the error page to which the requesting browser is redirected in the event of an unhandled page exception.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3e5432h2" target="_blank">Events</a></td><td>
Gets a list of event handler delegates for the control. This property is read-only.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4caaw3f3" target="_blank">FileDependencies</a></td><td> **Obsolete. **
Sets an array of files that the current <a href="http://msdn2.microsoft.com/en-us/library/dhy78ycf" target="_blank">HttpResponse</a> object is dependent upon.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4xxfsy3f" target="_blank">Form</a></td><td>
Gets the HTML form for the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/d13ek6y8" target="_blank">HasChildViewState</a></td><td>
Gets a value indicating whether the current server control's child controls have any saved view-state settings.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/h2bbdsaw" target="_blank">Header</a></td><td>
Gets the document header for the page if the head element is defined with a runat=server in the page declaration.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4yz45zfe" target="_blank">ID</a></td><td>
Gets or sets an identifier for a particular instance of the <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w6d98k56" target="_blank">IdSeparator</a></td><td>
Gets the character used to separate control identifiers when building a unique ID for a control on a page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zsc405ya" target="_blank">IsAsync</a></td><td>
Gets a value indicating whether the page is processed asynchronously.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4kacsys6" target="_blank">IsCallback</a></td><td>
Gets a value that indicates whether the page request is the result of a callback.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/14b7wtfe" target="_blank">IsChildControlStateCleared</a></td><td>
Gets a value indicating whether controls contained within this control have control state.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1c23y6wz" target="_blank">IsCrossPagePostBack</a></td><td>
Gets a value indicating whether the page is involved in a cross-page postback.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/5zabsw0t" target="_blank">IsPostBack</a></td><td>
Gets a value that indicates whether the page is being rendered for the first time or is being loaded in response to a postback.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/cc491913" target="_blank">IsPostBackEventControlRegistered</a></td><td>
Gets a value that indicates whether the control in the page that performs postbacks has been registered.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dhk1yta6" target="_blank">IsReusable</a></td><td>
Gets a value indicating whether the <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> object can be reused.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ehd346b8" target="_blank">IsTrackingViewState</a></td><td>
Gets a value that indicates whether the server control is saving changes to its view state.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/9s0wde39" target="_blank">IsValid</a></td><td>
Gets a value indicating whether page validation succeeded.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/b06c4hd0" target="_blank">IsViewStateEnabled</a></td><td>
Gets a value indicating whether view state is enabled for this control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/kw8c1812" target="_blank">Items</a></td><td>
Gets a list of objects stored in the page context.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/sz9d6c8z" target="_blank">LCID</a></td><td>
Sets the locale identifier for the <a href="http://msdn2.microsoft.com/en-us/library/bkb1k2x8" target="_blank">Thread</a> object associated with the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153143" target="_blank">LoadViewStateByID</a></td><td>
Gets a value indicating whether the control participates in loading its view state by <a href="http://msdn2.microsoft.com/en-us/library/e1cwya7h" target="_blank">ID</a> instead of index.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/b0eaf8ew" target="_blank">MaintainScrollPositionOnPostBack</a></td><td>
Gets or sets a value indicating whether to return the user to the same position in the client browser after postback. This property replaces the obsolete <a href="http://msdn2.microsoft.com/en-us/library/c4b8y7xk" target="_blank">SmartNavigation</a> property.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/tcxdbe62" target="_blank">Master</a></td><td>
Gets the master page that determines the overall look of the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w3sts40t" target="_blank">MasterPageFile</a></td><td>
Gets or sets the virtual path of the master page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/053a1e02" target="_blank">MaxPageStateFieldLength</a></td><td>
Gets or sets the maximum length for the page's state field.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd642323" target="_blank">MetaDescription</a></td><td>
Gets or sets the content of the "description" meta element.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd642325" target="_blank">MetaKeywords</a></td><td>
Gets or sets the content of the "keywords" meta element.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh534709" target="_blank">ModelBindingExecutionContext</a></td><td>
Gets the model binding execution context.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh140207" target="_blank">ModelState</a></td><td>
Gets the model state dictionary object that contains the state of the model and of model-binding validation.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/b782ctce" target="_blank">NamingContainer</a></td><td>
Gets a reference to the server control's naming container, which creates a unique namespace for differentiating between server controls with the same <a href="http://msdn2.microsoft.com/en-us/library/e1cwya7h" target="_blank">ID</a> property value.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/0abwwyk7" target="_blank">Page</a></td><td>
Gets a reference to the <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> instance that contains the server control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/45d321wz" target="_blank">PageAdapter</a></td><td>
Gets the adapter that renders the page for the specific requesting browser.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153483" target="_blank">PageStatePersister</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/28tftx53" target="_blank">PageStatePersister</a> object associated with the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/27f1syz2" target="_blank">Parent</a></td><td>
Gets a reference to the server control's parent control in the page control hierarchy.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ay6ex64h" target="_blank">PreviousPage</a></td><td>
Gets the page that transferred control to the current page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd992688" target="_blank">RenderingCompatibility</a></td><td>
Gets a value that specifies the ASP.NET version that rendered HTML will be compatible with.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xc67sd5e" target="_blank">Request</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/h55b6cak" target="_blank">HttpRequest</a> object for the requested page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3tbxeb64" target="_blank">Response</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/dhy78ycf" target="_blank">HttpResponse</a> object associated with the <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> object. This object allows you to send HTTP response data to a client and contains information about that response.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dd680k7" target="_blank">ResponseEncoding</a></td><td>
Sets the encoding language for the current <a href="http://msdn2.microsoft.com/en-us/library/dhy78ycf" target="_blank">HttpResponse</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd322101" target="_blank">RouteData</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/cc679940" target="_blank">RouteData</a> value of the current <a href="http://msdn2.microsoft.com/en-us/library/cc680130" target="_blank">RequestContext</a> instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/95hhfe6y" target="_blank">Server</a></td><td>
Gets the Server object, which is an instance of the <a href="http://msdn2.microsoft.com/en-us/library/8409wd29" target="_blank">HttpServerUtility</a> class.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7w69deas" target="_blank">Session</a></td><td>
Gets the current Session object provided by ASP.NET.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c7z0bbha" target="_blank">Site</a></td><td>
Gets information about the container that hosts the current control when rendered on a design surface.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6262k69w" target="_blank">SkinID</a></td><td>
Gets or sets the skin to apply to the control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh485814" target="_blank">SkipFormActionValidation</a></td><td>
Gets or sets a value that indicates whether the query string value is validated.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c4b8y7xk" target="_blank">SmartNavigation</a></td><td> **Obsolete. **
Gets or sets a value indicating whether smart navigation is enabled. This property is deprecated.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/h66k758e" target="_blank">StyleSheetTheme</a></td><td>
Gets or sets the name of the theme that is applied to the page early in the page life cycle.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/t6eax175" target="_blank">SupportAutoEvents</a></td><td>
Gets a value indicating whether the <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a> control supports automatic events.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bek0k7ey" target="_blank">TemplateControl</a></td><td>
Gets or sets a reference to the template that contains this control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/18y98fcb" target="_blank">TemplateSourceDirectory</a></td><td>
Gets the virtual directory of the <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> or <a href="http://msdn2.microsoft.com/en-us/library/cdhdhykx" target="_blank">UserControl</a> that contains the current server control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/kd4hkt0b" target="_blank">Theme</a></td><td>
Gets or sets the name of the page theme.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wza5sy55" target="_blank">Title</a></td><td>
Gets or sets the title for the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xd3h02y7" target="_blank">Trace</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/427zc4k9" target="_blank">TraceContext</a> object for the current Web request.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4ss02c82" target="_blank">TraceEnabled</a></td><td>
Sets a value indicating whether tracing is enabled for the <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/h9yw564f" target="_blank">TraceModeValue</a></td><td>
Sets the mode in which trace statements are displayed on the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/668t5c1e" target="_blank">TransactionMode</a></td><td>
Sets the level of transaction support for the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ey25safb" target="_blank">UICulture</a></td><td>
Sets the user interface (UI) ID for the <a href="http://msdn2.microsoft.com/en-us/library/bkb1k2x8" target="_blank">Thread</a> object associated with the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/cayzy2as" target="_blank">UniqueFilePathSuffix</a></td><td>
Gets a unique suffix to append to the file path for caching browsers.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/931h7hde" target="_blank">UniqueID</a></td><td>
Gets the unique, hierarchically qualified identifier for the server control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh140380" target="_blank">UnobtrusiveValidationMode</a></td><td>
Gets or sets a value that indicates whether unobtrusive JavaScript is used for client-side validation.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/edf7k9b3" target="_blank">User</a></td><td>
Gets information about the user making the page request.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh198817" target="_blank">ValidateRequestMode</a></td><td>
Gets or sets a value that indicates whether the page checks client input from the browser for potentially dangerous values.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/642765xs" target="_blank">Validators</a></td><td>
Gets a collection of all validation controls contained on the requested page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hf83c91z" target="_blank">ViewState</a></td><td>
Gets a dictionary of state information that allows you to save and restore the view state of a server control across multiple requests for the same page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153484" target="_blank">ViewStateEncryptionMode</a></td><td>
Gets or sets the encryption mode of the view state.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ak8yy4ch" target="_blank">ViewStateIgnoresCase</a></td><td>
Gets a value that indicates whether the <a href="http://msdn2.microsoft.com/en-us/library/x317kh3a" target="_blank">StateBag</a> object is case-insensitive.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd322375" target="_blank">ViewStateMode</a></td><td>
Gets or sets the view-state mode of this control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/fcaxh56d" target="_blank">ViewStateUserKey</a></td><td>
Assigns an identifier to an individual user in the view-state variable associated with the current page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/0w17sbcd" target="_blank">Visible</a></td><td>
Gets or sets a value indicating whether the <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> object is rendered.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr></table>&nbsp;
<a href="#securityportal-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w44d8fab" target="_blank">AddContentTemplate</a></td><td>
Called during page initialization to create a collection of content (from content controls) that is handed to a master page, if the current page or master page refers to a master page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ey947t5s" target="_blank">AddedControl</a></td><td>
Called after a child control is added to the <a href="http://msdn2.microsoft.com/en-us/library/01d34dzb" target="_blank">Controls</a> collection of the <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ba6dhx95" target="_blank">AddOnPreRenderCompleteAsync(BeginEventHandler, EndEventHandler)</a></td><td>
Registers beginning and ending event handler delegates that do not require state information for an asynchronous page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/x7x879yk" target="_blank">AddOnPreRenderCompleteAsync(BeginEventHandler, EndEventHandler, Object)</a></td><td>
Registers beginning and ending event handler delegates for an asynchronous page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6sd06508" target="_blank">AddParsedSubObject</a></td><td>
Notifies the server control that an element, either XML or HTML, was parsed, and adds the element to the server control's <a href="http://msdn2.microsoft.com/en-us/library/kbe31ba9" target="_blank">ControlCollection</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1ws2269w" target="_blank">AddWrappedFileDependencies</a></td><td>
Adds a list of dependent files that make up the current page. This method is used internally by the ASP.NET page framework and is not intended to be used directly from your code.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w0h0wky0" target="_blank">ApplyStyleSheetSkin</a></td><td>
Applies the style properties defined in the page style sheet to the control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/a161hftc" target="_blank">AspCompatBeginProcessRequest</a></td><td>
Initiates a request for Active Server Page (ASP) resources. This method is provided for compatibility with legacy ASP applications.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/eektx789" target="_blank">AspCompatEndProcessRequest</a></td><td>
Terminates a request for Active Server Page (ASP) resources. This method is provided for compatibility with legacy ASP applications.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/93h9b041" target="_blank">AsyncPageBeginProcessRequest</a></td><td>
Begins processing an asynchronous page request.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6h55kbb2" target="_blank">AsyncPageEndProcessRequest</a></td><td>
Ends processing an asynchronous page request.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh472559" target="_blank">BeginRenderTracing</a></td><td>
Begins design-time tracing of rendering data.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/fh4c2eyz" target="_blank">BuildProfileTree</a></td><td>
Gathers information about the server control and delivers it to the <a href="http://msdn2.microsoft.com/en-us/library/xd3h02y7" target="_blank">Trace</a> property to be displayed when tracing is enabled for the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Embedded_SecurityPortal_ChangeButton_Click">ChangeButton_Click</a></td><td>
Changes user password.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd289699" target="_blank">ClearCachedClientID</a></td><td>
Sets the cached <a href="http://msdn2.microsoft.com/en-us/library/4c61cw6c" target="_blank">ClientID</a> value to null.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/94b0sxax" target="_blank">ClearChildControlState</a></td><td>
Deletes the control-state information for the server control's child controls.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/9hf8b5x4" target="_blank">ClearChildState</a></td><td>
Deletes the view-state and control-state information for all the server control's child controls.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/eas01c0c" target="_blank">ClearChildViewState</a></td><td>
Deletes the view-state information for all the server control's child controls.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ee732256" target="_blank">ClearEffectiveClientIDMode</a></td><td>
Sets the <a href="http://msdn2.microsoft.com/en-us/library/dd271123" target="_blank">ClientIDMode</a> property of the current control instance and of any child controls to <a href="http://msdn2.microsoft.com/en-us/library/dd271094" target="_blank">Inherit</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2bb3y2ha" target="_blank">Construct</a></td><td>
Performs design-time logic.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7y650wsh" target="_blank">CreateChildControls</a></td><td>
Called by the ASP.NET page framework to notify server controls that use composition-based implementation to create any child controls they contain in preparation for posting back or rendering.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/fbsw8w55" target="_blank">CreateControlCollection</a></td><td>
Creates a new <a href="http://msdn2.microsoft.com/en-us/library/kbe31ba9" target="_blank">ControlCollection</a> object to hold the child controls (both literal and server) of the server control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/yfxtax23" target="_blank">CreateHtmlTextWriter</a></td><td>
Creates an <a href="http://msdn2.microsoft.com/en-us/library/bt7b938d" target="_blank">HtmlTextWriter</a> object to render the page's content.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/081d15tk" target="_blank">CreateResourceBasedLiteralControl</a></td><td>
Accesses literal strings stored in a resource. The <a href="http://msdn2.microsoft.com/en-us/library/081d15tk" target="_blank">CreateResourceBasedLiteralControl(Int32, Int32, Boolean)</a> method is not intended for use from within your code.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w5e5992d" target="_blank">DataBind()</a></td><td>
Binds a data source to the invoked server control and all its child controls.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/kf1c24y6" target="_blank">DataBind(Boolean)</a></td><td>
Binds a data source to the invoked server control and all its child controls with an option to raise the <a href="http://msdn2.microsoft.com/en-us/library/6h0fs4kf" target="_blank">DataBinding</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3x3s2tz4" target="_blank">DataBindChildren</a></td><td>
Binds a data source to the server control's child controls.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6dfzx96c" target="_blank">DesignerInitialize</a></td><td>
Performs any initialization of the instance of the <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> class that is required by RAD designers. This method is used only at design time.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ks0050dc" target="_blank">DeterminePostBackMode</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/689y5thy" target="_blank">NameValueCollection</a> of data posted back to the page using either a POST or a GET command.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh140047" target="_blank">DeterminePostBackModeUnvalidated</a></td><td>
Returns a name-value collection of data that was posted to the page using either a POST or a GET command, without performing ASP.NET request validation on the request.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/970ty6es" target="_blank">Dispose</a></td><td>
Enables a server control to perform final clean up before it is released from memory.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh472598" target="_blank">EndRenderTracing</a></td><td>
Ends design-time tracing of rendering data.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/19ckw0e5" target="_blank">EnsureChildControls</a></td><td>
Determines whether the server control contains child controls. If it does not, it creates child controls.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/tsxh3b71" target="_blank">EnsureID</a></td><td>
Creates an identifier for controls that do not have an identifier assigned.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/acxb7xys" target="_blank">Eval(String)</a></td><td>
Evaluates a data-binding expression.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3d2sz789" target="_blank">Eval(String, String)</a></td><td>
Evaluates a data-binding expression using the specified format string to display the result.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153469" target="_blank">ExecuteRegisteredAsyncTasks</a></td><td>
Starts the execution of an asynchronous task.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/31hxzsdw" target="_blank">FindControl(String)</a></td><td>
Searches the page naming container for a server control with the specified identifier.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/407hh602" target="_blank">FindControl(String, Int32)</a></td><td>
Searches the current naming container for a server control with the specified *id* and an integer, specified in the *pathOffset* parameter, which aids in the search. You should not override this version of the <a href="http://msdn2.microsoft.com/en-us/library/s6sbak6c" target="_blank">FindControl()</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/fh9c6a4c" target="_blank">Focus</a></td><td>
Sets input focus to a control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/56h09azw" target="_blank">FrameworkInitialize</a></td><td>
Initializes the control tree during page generation based on the declarative nature of the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/e3wt25dd" target="_blank">GetDataItem</a></td><td>
Gets the data item at the top of the data-binding context stack.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/czswds5c" target="_blank">GetDesignModeState</a></td><td>
Gets design-time data for a control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153593" target="_blank">GetGlobalResourceObject(String, String)</a></td><td>
Gets an application-level resource object based on the specified <a href="http://msdn2.microsoft.com/en-us/library/ms150344" target="_blank">ClassKey</a> and <a href="http://msdn2.microsoft.com/en-us/library/x66besbf" target="_blank">ResourceKey</a> properties.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153594" target="_blank">GetGlobalResourceObject(String, String, Type, String)</a></td><td>
Gets an application-level resource object based on the specified <a href="http://msdn2.microsoft.com/en-us/library/ms150344" target="_blank">ClassKey</a> and <a href="http://msdn2.microsoft.com/en-us/library/x66besbf" target="_blank">ResourceKey</a> properties, object type, and property name of the resource.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153597" target="_blank">GetLocalResourceObject(String)</a></td><td>
Gets a page-level resource object based on the specified <a href="http://msdn2.microsoft.com/en-us/library/x66besbf" target="_blank">ResourceKey</a> property.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153598" target="_blank">GetLocalResourceObject(String, Type, String)</a></td><td>
Gets a page-level resource object based on the specified <a href="http://msdn2.microsoft.com/en-us/library/x66besbf" target="_blank">ResourceKey</a> property, object type, and property name.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/f3bb0wwh" target="_blank">GetPostBackClientEvent</a></td><td> **Obsolete. **
Gets a reference that can be used in a client event to post back to the server for the specified control and with the specified event arguments.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xs1xy8a2" target="_blank">GetPostBackClientHyperlink</a></td><td> **Obsolete. **
Gets a reference, with javascript: appended to the beginning of it, that can be used in a client event to post back to the server for the specified control and with the specified event arguments.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/0d5ytaxf" target="_blank">GetPostBackEventReference(Control)</a></td><td> **Obsolete. **
Returns a string that can be used in a client event to cause postback to the server. The reference string is defined by the specified <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/z89520ac" target="_blank">GetPostBackEventReference(Control, String)</a></td><td> **Obsolete. **
Returns a string that can be used in a client event to cause postback to the server. The reference string is defined by the specified control that handles the postback and a string argument of additional event information.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd784643" target="_blank">GetRouteUrl(Object)</a></td><td>
Gets the URL that corresponds to a set of route parameters.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd992869" target="_blank">GetRouteUrl(RouteValueDictionary)</a></td><td>
Gets the URL that corresponds to a set of route parameters.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd992877" target="_blank">GetRouteUrl(String, Object)</a></td><td>
Gets the URL that corresponds to a set of route parameters and a route name.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd992933" target="_blank">GetRouteUrl(String, RouteValueDictionary)</a></td><td>
Gets the URL that corresponds to a set of route parameters and a route name.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/h56185s4" target="_blank">GetTypeHashCode</a></td><td>
Retrieves a hash code that is generated by <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> objects that are generated at run time. This hash code is unique to the <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> object's control hierarchy.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd549320" target="_blank">GetUniqueIDRelativeTo</a></td><td>
Returns the prefixed portion of the <a href="http://msdn2.microsoft.com/en-us/library/931h7hde" target="_blank">UniqueID</a> property of the specified control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/d24kwt5f" target="_blank">GetValidators</a></td><td>
Returns a collection of control validators for a specified validation group.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7a4w3h6a" target="_blank">GetWrappedFileDependencies</a></td><td>
Returns a list of physical file names that correspond to a list of virtual file locations.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6b1zea5k" target="_blank">HasControls</a></td><td>
Determines if the server control contains any child controls.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7ez1zta6" target="_blank">HasEvents</a></td><td>
Returns a value indicating whether events are registered for the control or any child controls.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153472" target="_blank">InitializeCulture</a></td><td>
Sets the <a href="http://msdn2.microsoft.com/en-us/library/xd6b45xt" target="_blank">Culture</a> and <a href="http://msdn2.microsoft.com/en-us/library/ey25safb" target="_blank">UICulture</a> for the current thread of the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153473" target="_blank">InitOutputCache(OutputCacheParameters)</a></td><td>
Initializes the output cache for the current page request based on an <a href="http://msdn2.microsoft.com/en-us/library/ms153449" target="_blank">OutputCacheParameters</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/9xc4bcb1" target="_blank">InitOutputCache(Int32, String, String, OutputCacheLocation, String)</a></td><td>
Initializes the output cache for the current page request.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bb471677" target="_blank">InitOutputCache(Int32, String, String, String, OutputCacheLocation, String)</a></td><td>
Initializes the output cache for the current page request.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7265ayxh" target="_blank">IsClientScriptBlockRegistered</a></td><td> **Obsolete. **
Determines whether the client script block with the specified key is registered with the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c5zkx4x3" target="_blank">IsLiteralContent</a></td><td>
Determines if the server control holds only literal content.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/fwa316cy" target="_blank">IsStartupScriptRegistered</a></td><td> **Obsolete. **
Determines whether the client startup script is registered with the <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/t9ecy7tf" target="_blank">LoadControl(String)</a></td><td>
Loads a <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> object from a file based on a specified virtual path.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ewtd66a0" target="_blank">LoadControl(Type, Object[])</a></td><td>
Loads a <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> object based on a specified type and constructor parameters.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/cbbk4b33" target="_blank">LoadControlState</a></td><td>
Restores control-state information from a previous page request that was saved by the <a href="http://msdn2.microsoft.com/en-us/library/h65txcfk" target="_blank">SaveControlState()</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/9033z3y9" target="_blank">LoadPageStateFromPersistenceMedium</a></td><td>
Loads any saved view-state information to the <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/h06b91b7" target="_blank">LoadTemplate</a></td><td>
Obtains an instance of the <a href="http://msdn2.microsoft.com/en-us/library/5t6w7c3t" target="_blank">ITemplate</a> interface from an external file.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/54tcwfe4" target="_blank">LoadViewState</a></td><td>
Restores view-state information from a previous page request that was saved by the <a href="http://msdn2.microsoft.com/en-us/library/wxza8b0t" target="_blank">SaveViewState()</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Embedded_SecurityPortal_LoginButton_Click">LoginButton_Click</a></td><td>
Logins the user.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ydawk92d" target="_blank">MapPath</a></td><td>
Retrieves the physical path that a virtual path, either absolute or relative, or an application-relative path maps to.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/0z8yhy2z" target="_blank">MapPathSecure</a></td><td>
Retrieves the physical path that a virtual path, either absolute or relative, maps to.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dw7wec4w" target="_blank">OnAbortTransaction</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/7393fya2" target="_blank">AbortTransaction</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6xa1t4t9" target="_blank">OnBubbleEvent</a></td><td>
Determines whether the event for the server control is passed up the page's UI server control hierarchy.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xb7y918b" target="_blank">OnCommitTransaction</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/xcbchtah" target="_blank">CommitTransaction</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/f9e7sbxh" target="_blank">OnDataBinding</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/6h0fs4kf" target="_blank">DataBinding</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/taa8d9wz" target="_blank">OnError</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/afkh7h53" target="_blank">Error</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/cd6at422" target="_blank">OnInit</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/ddx12zse" target="_blank">Init</a> event to initialize the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/sxyttaa2" target="_blank">OnInitComplete</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/3wf2z4k4" target="_blank">InitComplete</a> event after page initialization.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ds9cf97s" target="_blank">OnLoad</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/abk3yt37" target="_blank">Load</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/37xfd0d9" target="_blank">OnLoadComplete</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/bs9d1zcy" target="_blank">LoadComplete</a> event at the end of the page load stage.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ybw9f47h" target="_blank">OnPreInit</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/7x9azc75" target="_blank">PreInit</a> event at the beginning of page initialization.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/8ks15y57" target="_blank">OnPreLoad</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/3s4f1wwa" target="_blank">PreLoad</a> event after postback data is loaded into the page server controls but before the <a href="http://msdn2.microsoft.com/en-us/library/ds9cf97s" target="_blank">OnLoad(EventArgs)</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/00ea18ad" target="_blank">OnPreRender</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/768a7bzf" target="_blank">PreRender</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xbbs4y21" target="_blank">OnPreRenderComplete</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/d299wwfd" target="_blank">PreRenderComplete</a> event after the <a href="http://msdn2.microsoft.com/en-us/library/xbbs4y21" target="_blank">OnPreRenderComplete(EventArgs)</a> event and before the page is rendered.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/azy90sff" target="_blank">OnSaveStateComplete</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/9tc8ys0a" target="_blank">SaveStateComplete</a> event after the page state has been saved to the persistence medium.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/h27s82as" target="_blank">OnUnload</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/fxf48ycz" target="_blank">Unload</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/h2eza2ch" target="_blank">OpenFile</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> used to read a file.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Embedded_SecurityPortal_Page_Load">Page_Load</a></td><td>
Initializes the web page.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/kz3ffe28" target="_blank">ParseControl(String)</a></td><td>
Parses an input string into a <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> object on the Web Forms page or user control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bb559279" target="_blank">ParseControl(String, Boolean)</a></td><td>
Parses an input string into a <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> object on the ASP.NET Web page or user control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dxy907xw" target="_blank">ProcessRequest</a></td><td>
Sets the intrinsic server objects of the <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> object, such as the <a href="http://msdn2.microsoft.com/en-us/library/80ht163f" target="_blank">Context</a>, <a href="http://msdn2.microsoft.com/en-us/library/xc67sd5e" target="_blank">Request</a>, <a href="http://msdn2.microsoft.com/en-us/library/3tbxeb64" target="_blank">Response</a>, and <a href="http://msdn2.microsoft.com/en-us/library/aabkk236" target="_blank">Application</a> properties.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wt8sh39w" target="_blank">RaiseBubbleEvent</a></td><td>
Assigns any sources of the event and its information to the control's parent.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/thh46856" target="_blank">RaisePostBackEvent</a></td><td>
Notifies the server control that caused the postback that it should handle an incoming postback event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153602" target="_blank">ReadStringResource</a></td><td>
Reads a string resource. The <a href="http://msdn2.microsoft.com/en-us/library/ms153602" target="_blank">ReadStringResource()</a> method is not intended for use from within your code.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/704etffa" target="_blank">RegisterArrayDeclaration</a></td><td> **Obsolete. **
Declares a value that is declared as an ECMAScript array declaration when the page is rendered.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153475" target="_blank">RegisterAsyncTask</a></td><td>
Registers a new asynchronous task with the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/fcttd245" target="_blank">RegisterClientScriptBlock</a></td><td> **Obsolete. **
Emits client-side script blocks to the response.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/13zb58bw" target="_blank">RegisterHiddenField</a></td><td> **Obsolete. **
Allows server controls to automatically register a hidden field on the form. The field will be sent to the <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> object when the <a href="http://msdn2.microsoft.com/en-us/library/s90z6fb3" target="_blank">HtmlForm</a> server control is rendered.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/k4ceyfws" target="_blank">RegisterOnSubmitStatement</a></td><td> **Obsolete. **
Allows a page to access the client OnSubmit event. The script should be a function call to client code registered elsewhere.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y4wc1w86" target="_blank">RegisterRequiresControlState</a></td><td>
Registers a control as one whose control state must be persisted.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6t3hs9f2" target="_blank">RegisterRequiresPostBack</a></td><td>
Registers a control as one that requires postback handling when the page is posted back to the server.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/806shtx1" target="_blank">RegisterRequiresRaiseEvent</a></td><td>
Registers an ASP.NET server control as one requiring an event to be raised when the control is processed on the <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153476" target="_blank">RegisterRequiresViewStateEncryption</a></td><td>
Registers a control with the page as one requiring view-state encryption.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/k7a0s4f9" target="_blank">RegisterStartupScript</a></td><td> **Obsolete. **
Emits a client-side script block in the page response.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/t5hes538" target="_blank">RegisterViewStateHandler</a></td><td>
Causes page view state to be persisted, if called.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7f027kh9" target="_blank">RemovedControl</a></td><td>
Called after a child control is removed from the <a href="http://msdn2.microsoft.com/en-us/library/01d34dzb" target="_blank">Controls</a> collection of the <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/20b8wk8d" target="_blank">Render</a></td><td>
Initializes the <a href="http://msdn2.microsoft.com/en-us/library/bt7b938d" target="_blank">HtmlTextWriter</a> object and calls on the child controls of the <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> to render.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/5ya0d8es" target="_blank">RenderChildren</a></td><td>
Outputs the content of a server control's children to a provided <a href="http://msdn2.microsoft.com/en-us/library/bt7b938d" target="_blank">HtmlTextWriter</a> object, which writes the content to be rendered on the client.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/htwek607" target="_blank">RenderControl(HtmlTextWriter)</a></td><td>
Outputs server control content to a provided <a href="http://msdn2.microsoft.com/en-us/library/bt7b938d" target="_blank">HtmlTextWriter</a> object and stores tracing information about the control if tracing is enabled.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wk91d11a" target="_blank">RenderControl(HtmlTextWriter, ControlAdapter)</a></td><td>
Outputs server control content to a provided <a href="http://msdn2.microsoft.com/en-us/library/bt7b938d" target="_blank">HtmlTextWriter</a> object using a provided <a href="http://msdn2.microsoft.com/en-us/library/zecfh6zf" target="_blank">ControlAdapter</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153477" target="_blank">RequiresControlState</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> object is registered to participate in control state management.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Embedded_SecurityPortal_ResetCheckButton_Click">ResetCheckButton_Click</a></td><td>
Checks if user password can be reset.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Embedded_SecurityPortal_ResetFinalButton_Click">ResetFinalButton_Click</a></td><td>
Resets user password.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c79w12c1" target="_blank">ResolveAdapter</a></td><td>
Gets the control adapter responsible for rendering the specified control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ft88k42a" target="_blank">ResolveClientUrl</a></td><td>
Gets a URL that can be used by the browser.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/5zd4ftkd" target="_blank">ResolveUrl</a></td><td>
Converts a URL into one that is usable on the requesting client.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/h65txcfk" target="_blank">SaveControlState</a></td><td>
Saves any server control state changes that have occurred since the time the page was posted back to the server.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y5sbew91" target="_blank">SavePageStateToPersistenceMedium</a></td><td>
Saves any view-state and control-state information for the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wxza8b0t" target="_blank">SaveViewState</a></td><td>
Saves any server control view-state changes that have occurred since the time the page was posted back to the server.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7dha1xc5" target="_blank">SetDesignModeState</a></td><td>
Sets design-time data for a control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/e04ah0f4" target="_blank">SetFocus(Control)</a></td><td>
Sets the browser focus to the specified control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/cssff821" target="_blank">SetFocus(String)</a></td><td>
Sets the browser focus to the control with the specified identifier.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/z75s7yac" target="_blank">SetRenderMethodDelegate</a></td><td>
Assigns an event handler delegate to render the server control and its content into its parent control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/48ty7exh" target="_blank">SetStringResourcePointer</a></td><td>
Sets a pointer to a string resource. The <a href="http://msdn2.microsoft.com/en-us/library/48ty7exh" target="_blank">SetStringResourcePointer(Object, Int32)</a> method is used by generated classes and is not intended for use from within your code.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh485836" target="_blank">SetTraceData(Object, Object)</a></td><td>
Sets trace data for design-time tracing of rendering data, using the trace data key and the trace data value.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh472533" target="_blank">SetTraceData(Object, Object, Object)</a></td><td>
Sets trace data for design-time tracing of rendering data, using the traced object, the trace data key, and the trace data value.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/5fthx38f" target="_blank">TestDeviceFilter</a></td><td>
Returns a Boolean value indicating whether a device filter applies to the HTTP request.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/0ccyz455" target="_blank">TrackViewState</a></td><td>
Causes tracking of view-state changes to the server control so they can be stored in the server control's <a href="http://msdn2.microsoft.com/en-us/library/x317kh3a" target="_blank">StateBag</a> object. This object is accessible through the <a href="http://msdn2.microsoft.com/en-us/library/hf83c91z" target="_blank">ViewState</a> property.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh139900" target="_blank">TryUpdateModel(TModel)(TModel)</a></td><td>
Updates the specified model instance using values from the data-bound control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh140347" target="_blank">TryUpdateModel(TModel)(TModel, IValueProvider)</a></td><td>
Updates the model instance using values from the specified value provider.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153479" target="_blank">UnregisterRequiresControlState</a></td><td>
Stops persistence of control state for the specified control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Embedded_SecurityPortal_UpdateButton_Click">UpdateButton_Click</a></td><td>
Updates user data.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh195709" target="_blank">UpdateModel(TModel)(TModel)</a></td><td>
Updates the specified model instance using values from the data-bound control.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh195548" target="_blank">UpdateModel(TModel)(TModel, IValueProvider)</a></td><td>
Updates the specified model instance using values from a specified value provider.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/0ke7bxeh" target="_blank">Validate()</a></td><td>
Instructs any validation controls included on the page to validate their assigned information.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dwzxc386" target="_blank">Validate(String)</a></td><td>
Instructs the validation controls in the specified validation group to validate their assigned information.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/a9ewz1aa" target="_blank">VerifyRenderingInServerForm</a></td><td>
Confirms that an <a href="http://msdn2.microsoft.com/en-us/library/s90z6fb3" target="_blank">HtmlForm</a> control is rendered for the specified ASP.NET server control at run time.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wy2s1e86" target="_blank">WriteUTF8ResourceString</a></td><td>
Writes a resource string to an <a href="http://msdn2.microsoft.com/en-us/library/bt7b938d" target="_blank">HtmlTextWriter</a> control. The <a href="http://msdn2.microsoft.com/en-us/library/wy2s1e86" target="_blank">WriteUTF8ResourceString(HtmlTextWriter, Int32, Int32, Boolean)</a> method is used by generated classes and is not intended for use from within your code.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/73yw7ttd" target="_blank">XPath(String)</a></td><td>
Evaluates an XPath data-binding expression.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153604" target="_blank">XPath(String, IXmlNamespaceResolver)</a></td><td>
Evaluates an XPath data-binding expression using the specified prefix and namespace mappings for namespace resolution.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ttb5t300" target="_blank">XPath(String, String)</a></td><td>
Evaluates an XPath data-binding expression using the specified format string to display the result.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153605" target="_blank">XPath(String, String, IXmlNamespaceResolver)</a></td><td>
Evaluates an XPath data-binding expression using the specified prefix and namespace mappings for namespace resolution and the specified format string to display the result.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2f902wc3" target="_blank">XPathSelect(String)</a></td><td>
Evaluates an XPath data-binding expression and returns a node collection that implements the <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a> interface.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms153608" target="_blank">XPathSelect(String, IXmlNamespaceResolver)</a></td><td>
Evaluates an XPath data-binding expression using the specified prefix and namespace mappings for namespace resolution and returns a node collection that implements the <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a> interface.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr></table>&nbsp;
<a href="#securityportal-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7393fya2" target="_blank">AbortTransaction</a></td><td>
Occurs when a user ends a transaction.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xcbchtah" target="_blank">CommitTransaction</a></td><td>
Occurs when a transaction completes.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6h0fs4kf" target="_blank">DataBinding</a></td><td>
Occurs when the server control binds to a data source.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/248yxdas" target="_blank">Disposed</a></td><td>
Occurs when a server control is released from memory, which is the last stage of the server control lifecycle when an ASP.NET page is requested.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/afkh7h53" target="_blank">Error</a></td><td>
Occurs when an unhandled exception is thrown.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/2174ac61" target="_blank">TemplateControl</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ddx12zse" target="_blank">Init</a></td><td>
Occurs when the server control is initialized, which is the first step in its lifecycle.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3wf2z4k4" target="_blank">InitComplete</a></td><td>
Occurs when page initialization is complete.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/abk3yt37" target="_blank">Load</a></td><td>
Occurs when the server control is loaded into the <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bs9d1zcy" target="_blank">LoadComplete</a></td><td>
Occurs at the end of the load stage of the page's life cycle.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7x9azc75" target="_blank">PreInit</a></td><td>
Occurs before page initialization.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3s4f1wwa" target="_blank">PreLoad</a></td><td>
Occurs before the page <a href="http://msdn2.microsoft.com/en-us/library/abk3yt37" target="_blank">Load</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/768a7bzf" target="_blank">PreRender</a></td><td>
Occurs after the <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a> object is loaded but prior to rendering.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/d299wwfd" target="_blank">PreRenderComplete</a></td><td>
Occurs before the page content is rendered.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/9tc8ys0a" target="_blank">SaveStateComplete</a></td><td>
Occurs after the page has completed saving all view state and control state information for the page and controls on the page.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/dfbt9et1" target="_blank">Page</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/fxf48ycz" target="_blank">Unload</a></td><td>
Occurs when the server control is unloaded from memory.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/983zwx2h" target="_blank">Control</a>.)</td></tr></table>&nbsp;
<a href="#securityportal-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_AccessDeniedPanel">AccessDeniedPanel</a></td><td>
AccessDeniedPanel control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_AccountUserCompany">AccountUserCompany</a></td><td>
AccountUserCompany control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_AccountUserEmailAddress">AccountUserEmailAddress</a></td><td>
AccountUserEmailAddress control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_AccountUserEmailAddressValidator">AccountUserEmailAddressValidator</a></td><td>
AccountUserEmailAddressValidator control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_AccountUserFirstName">AccountUserFirstName</a></td><td>
AccountUserFirstName control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_AccountUserFirstNameValidator">AccountUserFirstNameValidator</a></td><td>
AccountUserFirstNameValidator control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_AccountUserLastName">AccountUserLastName</a></td><td>
AccountUserLastName control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_AccountUserLastNameValidator">AccountUserLastNameValidator</a></td><td>
AccountUserLastNameValidator control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_AccountUsername">AccountUsername</a></td><td>
AccountUsername control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_AccountUserPhoneNumber">AccountUserPhoneNumber</a></td><td>
AccountUserPhoneNumber control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_AccountUserPhoneNumberAddressValidator">AccountUserPhoneNumberAddressValidator</a></td><td>
AccountUserPhoneNumberAddressValidator control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_AccountUserSecurityAnswer">AccountUserSecurityAnswer</a></td><td>
AccountUserSecurityAnswer control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_AccountUserSecurityAnswerValidator">AccountUserSecurityAnswerValidator</a></td><td>
AccountUserSecurityAnswerValidator control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_AccountUserSecurityQuestion">AccountUserSecurityQuestion</a></td><td>
AccountUserSecurityQuestion control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ChangeButton">ChangeButton</a></td><td>
ChangeButton control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ChangePassword">ChangePassword</a></td><td>
ChangePassword control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ChangePasswordConfirmNewPassword">ChangePasswordConfirmNewPassword</a></td><td>
ChangePasswordConfirmNewPassword control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ChangePasswordConfirmNewPasswordValidator1">ChangePasswordConfirmNewPasswordValidator1</a></td><td>
ChangePasswordConfirmNewPasswordValidator1 control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ChangePasswordConfirmNewPasswordValidator2">ChangePasswordConfirmNewPasswordValidator2</a></td><td>
ChangePasswordConfirmNewPasswordValidator2 control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ChangePasswordNewPassword">ChangePasswordNewPassword</a></td><td>
ChangePasswordNewPassword control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ChangePasswordNewPasswordValidator1">ChangePasswordNewPasswordValidator1</a></td><td>
ChangePasswordNewPasswordValidator1 control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ChangePasswordNewPasswordValidator2">ChangePasswordNewPasswordValidator2</a></td><td>
ChangePasswordNewPasswordValidator2 control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ChangePasswordOldPassword">ChangePasswordOldPassword</a></td><td>
ChangePasswordOldPassword control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ChangePasswordOldPasswordValidator">ChangePasswordOldPasswordValidator</a></td><td>
ChangePasswordOldPasswordValidator control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ChangePasswordPanel">ChangePasswordPanel</a></td><td>
ChangePasswordPanel control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ChangePasswordUsername">ChangePasswordUsername</a></td><td>
ChangePasswordUsername control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ChangePasswordUsernameValidator">ChangePasswordUsernameValidator</a></td><td>
ChangePasswordUsernameValidator control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ContentPlaceHolder">ContentPlaceHolder</a></td><td>
ContentPlaceHolder control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_FooterLabel">FooterLabel</a></td><td>
FooterLabel control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ForgotPassword">ForgotPassword</a></td><td>
ForgotPassword control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_HelpImage">HelpImage</a></td><td>
HelpImage control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_HelpLink">HelpLink</a></td><td>
HelpLink control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_LoginButton">LoginButton</a></td><td>
LoginButton control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_LoginPanel">LoginPanel</a></td><td>
LoginPanel control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_LoginPassword">LoginPassword</a></td><td>
LoginPassword control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_LoginPasswordValidator">LoginPasswordValidator</a></td><td>
LoginPasswordValidator control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_LoginUsername">LoginUsername</a></td><td>
LoginUsername control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_LoginUsernameValidator">LoginUsernameValidator</a></td><td>
LoginUsernameValidator control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_LogoImage">LogoImage</a></td><td>
LogoImage control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_LogoLink">LogoLink</a></td><td>
LogoLink control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_MainForm">MainForm</a></td><td>
MainForm control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_MessageLabel">MessageLabel</a></td><td>
MessageLabel control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_MyAccountPanel">MyAccountPanel</a></td><td>
MyAccountPanel control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_RememberUsername">RememberUsername</a></td><td>
RememberUsername control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ResetCheckButton">ResetCheckButton</a></td><td>
ResetCheckButton control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ResetFinalButton">ResetFinalButton</a></td><td>
ResetFinalButton control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ResetPasswordCheckPanel">ResetPasswordCheckPanel</a></td><td>
ResetPasswordCheckPanel control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ResetPasswordFinalPanel">ResetPasswordFinalPanel</a></td><td>
ResetPasswordFinalPanel control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ResetPasswordSecurityAnswer">ResetPasswordSecurityAnswer</a></td><td>
ResetPasswordSecurityAnswer control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ResetPasswordSecurityQuestion">ResetPasswordSecurityQuestion</a></td><td>
ResetPasswordSecurityQuestion control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ResetPasswordUsername">ResetPasswordUsername</a></td><td>
ResetPasswordUsername control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_ResetPasswordUsernameValidator">ResetPasswordUsernameValidator</a></td><td>
ResetPasswordUsernameValidator control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_StyleSheet">StyleSheet</a></td><td>
StyleSheet control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_UpdateButton">UpdateButton</a></td><td>
UpdateButton control.</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Web_Embedded_SecurityPortal_WarningImage">WarningImage</a></td><td>
WarningImage control.</td></tr></table>&nbsp;
<a href="#securityportal-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_BringToFront">BringToFront</a></td><td>
Brings the *page*'s browser window to the foreground.
 (Defined by <a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_Close_1">Close(String)</a></td><td>Overloaded.  
Closes the current *page* when it has finished loading in the browser and returns the specified *returnValue* to the web page that opened it.
 (Defined by <a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_Close">Close(String)</a></td><td>Overloaded.  
Closes the current page when the *control* is clicked and returns the specified *returnValue* to the web page that opened it.
 (Defined by <a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_MsgBox_1">MsgBox(String, String, MsgBoxStyle, Boolean)</a></td><td>Overloaded.  
Shows a windows application style message box when the *page* has loaded.
 (Defined by <a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_MsgBox">MsgBox(String, String, MsgBoxStyle, Boolean)</a></td><td>Overloaded.  
Shows a windows application style message box when the *control* is clicked.
 (Defined by <a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_PushToBack">PushToBack</a></td><td>
Pushes the *page*'s browser window to the background.
 (Defined by <a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_Refresh">Refresh()</a></td><td>Overloaded.  
Registers the *control* to perform a page refresh.
 (Defined by <a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_Refresh_1">Refresh(Boolean)</a></td><td>Overloaded.  
Registers this *page* to perform a page refresh.
 (Defined by <a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_Show_1">Show(String, Int32, Int32, Int32, Int32, Boolean, Boolean, Boolean, Boolean)</a></td><td>Overloaded.  
Shows a modeless popup window for the specified web page *url* when the *page* has loaded.
 (Defined by <a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_Show">Show(String, Int32, Int32, Int32, Int32, Boolean, Boolean, Boolean, Boolean)</a></td><td>Overloaded.  
Shows a modeless popup window for the specified web page *url* when the *control* is clicked.
 (Defined by <a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_ShowDialog_1">ShowDialog(String, Control, Int32, Int32, Int32, Int32, Boolean, Boolean, Boolean, Boolean)</a></td><td>Overloaded.  
Shows a modal popup window for the specified web page *url* when the *page* has loaded.
 (Defined by <a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_ShowDialog">ShowDialog(String, Control, Int32, Int32, Int32, Int32, Boolean, Boolean, Boolean, Boolean)</a></td><td>Overloaded.  
Shows a modal popup window for the specified web page *url* when the *control* is clicked.
 (Defined by <a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_ShowPopup_1">ShowPopup(String, Int32, Int32, Int32, Int32, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean)</a></td><td>Overloaded.  
Shows a popup for the specified web page *url* when the *page* has loaded.
 (Defined by <a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Web_UI_ClientSideExtensions_ShowPopup">ShowPopup(String, Int32, Int32, Int32, Int32, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean)</a></td><td>Overloaded.  
Shows a popup for the specified web page *url* when the *control* is clicked.
 (Defined by <a href="T_GSF_Web_UI_ClientSideExtensions">ClientSideExtensions</a>.)</td></tr></table>&nbsp;
<a href="#securityportal-class">Back to Top</a>

## Examples
Config file entries for customizing the page: 
```
<?xml version="1.0"?>
<configuration>
  <configSections>
    <section name="categorizedSettings" type="GSF.Configuration.CategorizedSettingsSection, GSF.Core" />
  </configSections>
  <categorizedSettings>
    <securityPortal>
      <add name="CompanyLogo" value="~/images/MyCompanyLogo.png" description="Image file of the company's logo." encrypted="false" />
      <add name="CompanyLink" value="http://www.mycompany.com" description="Link to the company's web site." encrypted="false" />
      <add name="HelpPage" value="~/files/Help.pdf" description="Link to the help page." encrypted="false" />
      <add name="FooterText" value="(C) My Company. All rights reserved." description="Text to be displayed in the footer." encrypted="false" />
    </securityPortal>
  </categorizedSettings>
</configuration>
```


## See Also


#### Reference
<a href="N_GSF_Web_Embedded">GSF.Web.Embedded Namespace</a><br />