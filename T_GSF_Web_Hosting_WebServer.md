# WebServer Class
 

Represents the web server engine for <a href="T_GSF_Web_Hosting_WebPageController">WebPageController</a> instances.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Web.Hosting.WebServer<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class WebServer
```

**VB**<br />
``` VB
Public Class WebServer
```

**C++**<br />
``` C++
public ref class WebServer
```

**F#**<br />
``` F#
type WebServer =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hosting.WebServer = function();

Type.createClass(
	'GSF.Web.Hosting.WebServer');
```

The WebServer type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebServer__ctor">WebServer</a></td><td>
Creates a new WebServer.</td></tr></table>&nbsp;
<a href="#webserver-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hosting_WebServer_ClientCacheEnabled">ClientCacheEnabled</a></td><td>
Gets or sets flag that determines if cache control is enabled for browser clients; default to `true`.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Web_Hosting_WebServer_Default">Default</a></td><td>
Gets default configured web server instance.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hosting_WebServer_MinifyJavascript">MinifyJavascript</a></td><td>
Gets or sets value that determines if minification should be applied to rendered Javascript files.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hosting_WebServer_MinifyStyleSheets">MinifyStyleSheets</a></td><td>
Gets or sets value that determines if minification should be applied to rendered CSS files.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hosting_WebServer_PagedViewModelTypes">PagedViewModelTypes</a></td><td>
Defines associated page view model types and data hub types for Razor pages, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hosting_WebServer_RazorEngineCS">RazorEngineCS</a></td><td>
Gets the C# Razor engine instance used by this WebServer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hosting_WebServer_RazorEngineVB">RazorEngineVB</a></td><td>
Gets the Visual Basic Razor engine instance used by this WebServer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hosting_WebServer_UseMinifyInDebug">UseMinifyInDebug</a></td><td>
Gets or sets value that determines if minification should be applied when running a Debug build.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hosting_WebServer_WebRootPath">WebRootPath</a></td><td>
Gets root path defined for this WebServer.</td></tr></table>&nbsp;
<a href="#webserver-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebServer_Dispose">Dispose()</a></td><td>
Releases all the resources used by the WebServer object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hosting_WebServer_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the WebServer object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_Hosting_WebServer_GetConfiguredServer">GetConfiguredServer</a></td><td>
Gets a shared WebServer instance created based on configured options defined in the specified *settingsCategory*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebServer_RenderResponse">RenderResponse</a></td><td>
Renders an HTTP response for a given request.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#webserver-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Web_Hosting_WebServer_ExecutionException">ExecutionException</a></td><td>
Exposes execution exceptions that occur in <a href="T_GSF_Web_Hosting_WebPageController">WebPageController</a> instances.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Web_Hosting_WebServer_StatusMessage">StatusMessage</a></td><td>
Exposes status messages that get reported from <a href="T_GSF_Web_Hosting_WebPageController">WebPageController</a> instances.</td></tr></table>&nbsp;
<a href="#webserver-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#webserver-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br />