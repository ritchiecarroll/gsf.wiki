# CsvDownloadHandler Class
 

Handles downloading of modeled table data as a comma-separated value file.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Web.Model.Handlers.CsvDownloadHandler<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Model_Handlers">GSF.Web.Model.Handlers</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class CsvDownloadHandler : <a href="http://msdn2.microsoft.com/en-us/library/7ezc17x8" target="_blank">IHttpHandler</a>, 
	<a href="T_GSF_Web_Hosting_IHostedHttpHandler">IHostedHttpHandler</a>
```

**VB**<br />
``` VB
Public Class CsvDownloadHandler
	Implements <a href="http://msdn2.microsoft.com/en-us/library/7ezc17x8" target="_blank">IHttpHandler</a>, <a href="T_GSF_Web_Hosting_IHostedHttpHandler">IHostedHttpHandler</a>
```

**C++**<br />
``` C++
public ref class CsvDownloadHandler : <a href="http://msdn2.microsoft.com/en-us/library/7ezc17x8" target="_blank">IHttpHandler</a>, 
	<a href="T_GSF_Web_Hosting_IHostedHttpHandler">IHostedHttpHandler</a>
```

**F#**<br />
``` F#
type CsvDownloadHandler =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/7ezc17x8" target="_blank">IHttpHandler</a>
        interface <a href="T_GSF_Web_Hosting_IHostedHttpHandler">IHostedHttpHandler</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Model.Handlers.CsvDownloadHandler = function();

Type.createClass(
	'GSF.Web.Model.Handlers.CsvDownloadHandler',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/7ezc17x8" target="_blank">IHttpHandler</a>,
	<a href="T_GSF_Web_Hosting_IHostedHttpHandler">GSF.Web.Hosting.IHostedHttpHandler</a>);
```

The CsvDownloadHandler type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_Handlers_CsvDownloadHandler__ctor">CsvDownloadHandler</a></td><td>
Initializes a new instance of the CsvDownloadHandler class</td></tr></table>&nbsp;
<a href="#csvdownloadhandler-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_Handlers_CsvDownloadHandler_IsReusable">IsReusable</a></td><td>
Gets a value indicating whether another request can use the <a href="http://msdn2.microsoft.com/en-us/library/7ezc17x8" target="_blank">IHttpHandler</a> instance.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_Handlers_CsvDownloadHandler_UseClientCache">UseClientCache</a></td><td>
Determines if client cache should be enabled for rendered handler content.</td></tr></table>&nbsp;
<a href="#csvdownloadhandler-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_Handlers_CsvDownloadHandler_GetContentHash">GetContentHash</a></td><td>
Gets hash of response content based on any *request* parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_Handlers_CsvDownloadHandler_ProcessRequest">ProcessRequest</a></td><td>
Enables processing of HTTP Web requests by a custom HttpHandler that implements the <a href="http://msdn2.microsoft.com/en-us/library/7ezc17x8" target="_blank">IHttpHandler</a> interface.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_Handlers_CsvDownloadHandler_ProcessRequestAsync">ProcessRequestAsync</a></td><td>
Enables processing of HTTP web requests by a custom handler that implements the <a href="T_GSF_Web_Hosting_IHostedHttpHandler">IHostedHttpHandler</a> interface.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#csvdownloadhandler-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Web_Model_Handlers_CsvDownloadHandler_LogExceptionHandler">LogExceptionHandler</a></td><td>
Defines any exception handler for any thrown exceptions.</td></tr></table>&nbsp;
<a href="#csvdownloadhandler-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#csvdownloadhandler-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Web_Model_Handlers">GSF.Web.Model.Handlers Namespace</a><br />