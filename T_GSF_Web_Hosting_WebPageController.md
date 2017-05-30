# WebPageController Class
 

Defines a mini-web server with Razor support using the self-hosted API controller.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Web.Hosting.WebPageController<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class WebPageController : <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>
```

**VB**<br />
``` VB
Public Class WebPageController
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>
```

**C++**<br />
``` C++
public ref class WebPageController : public <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>
```

**F#**<br />
``` F#
type WebPageController =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hosting.WebPageController = function();

Type.createClass(
	'GSF.Web.Hosting.WebPageController',
	<a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>);
```

The WebPageController type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController__ctor">WebPageController()</a></td><td>
Creates a new WebPageController using the default configured <a href="P_GSF_Web_Hosting_WebPageController_WebServer">WebServer</a> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController__ctor_1">WebPageController(WebServer)</a></td><td>
Creates a new WebPageController using specified *webServer*.</td></tr></table>&nbsp;
<a href="#webpagecontroller-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn573350" target="_blank">ActionContext</a></td><td>
Gets the action context.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh835433" target="_blank">Configuration</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/hh833997" target="_blank">HttpConfiguration</a> of the current <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh835298" target="_blank">ControllerContext</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/hh833997" target="_blank">HttpConfiguration</a> of the current <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hosting_WebPageController_Database">Database</a></td><td>
Gets or sets database connection to provide to <a href="T_GSF_Web_Model_RazorView">RazorView</a> instances in this WebPageController, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hosting_WebPageController_DefaultWebPage">DefaultWebPage</a></td><td>
Gets or sets default web page to use for this WebPageController.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hosting_WebPageController_Model">Model</a></td><td>
Gets or sets the <a href="T_GSF_Web_Model_RazorView">RazorView</a> model instance for this WebPageController, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh834525" target="_blank">ModelState</a></td><td>
Gets the model state after the model binding process.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hosting_WebPageController_ModelType">ModelType</a></td><td>
Gets or sets the <a href="T_GSF_Web_Model_RazorView">RazorView</a> model <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> for this WebPageController, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh835872" target="_blank">Request</a></td><td>
Gets or sets the HttpRequestMessage of the current <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn384683" target="_blank">RequestContext</a></td><td>
Gets the request context.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh834669" target="_blank">Url</a></td><td>
Gets an instance of a <a href="http://msdn2.microsoft.com/en-us/library/hh834046" target="_blank">UrlHelper</a>, which is used to generate URLs to other APIs.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh944767" target="_blank">User</a></td><td>
Returns the current principal associated with this request.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hosting_WebPageController_WebServer">WebServer</a></td><td>
Gets the <a href="T_GSF_Web_Hosting_WebServer">WebServer</a> instance used by this WebPageController.</td></tr></table>&nbsp;
<a href="#webpagecontroller-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn314589" target="_blank">BadRequest()</a></td><td>
Creates a <a href="http://msdn2.microsoft.com/en-us/library/dn308860" target="_blank">BadRequestResult</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn337086" target="_blank">BadRequest(String)</a></td><td>
Creates an ErrorMessageResult (400 Bad Request) with the specified error message.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn314592" target="_blank">BadRequest(ModelStateDictionary)</a></td><td>
Creates an <a href="http://msdn2.microsoft.com/en-us/library/dn308861" target="_blank">InvalidModelStateResult</a> with the specified model state.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn338030" target="_blank">Conflict</a></td><td>
Creates a <a href="http://msdn2.microsoft.com/en-us/library/dn338045" target="_blank">ConflictResult</a> (409 Conflict).
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn221925" target="_blank">Content``1(HttpStatusCode, UMP)</a></td><td>
Creates a <see cref="T:System.Web.Http.NegotiatedContentResult`1" /> with the specified values.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn154052" target="_blank">Content``1(HttpStatusCode, UMP, MediaTypeFormatter)</a></td><td>
Creates a <see cref="T:System.Web.Http.FormattedContentResult`1" /> with the specified values.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn154051" target="_blank">Content``1(HttpStatusCode, UMP, MediaTypeFormatter, String)</a></td><td>
Creates a <see cref="T:System.Web.Http.FormattedContentResult`1" /> with the specified values.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn153967" target="_blank">Content``1(HttpStatusCode, UMP, MediaTypeFormatter, MediaTypeHeaderValue)</a></td><td>
Creates a <see cref="T:System.Web.Http.FormattedContentResult`1" /> with the specified values.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn337088" target="_blank">Created``1(String, UMP)</a></td><td>
Creates a <a href="http://msdn2.microsoft.com/en-us/library/dn337123" target="_blank">CreatedNegotiatedContentResult</a> (201 Created) with the specified values.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn337087" target="_blank">Created``1(Uri, UMP)</a></td><td>
Creates a <a href="http://msdn2.microsoft.com/en-us/library/dn337123" target="_blank">CreatedNegotiatedContentResult</a> (201 Created) with the specified values.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn384623" target="_blank">CreatedAtRoute``1(String, Object, UMP)</a></td><td>
Creates a <a href="http://msdn2.microsoft.com/en-us/library/dn384712" target="_blank">CreatedAtRouteNegotiatedContentResult</a> (201 Created) with the specified values.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn384622" target="_blank">CreatedAtRoute``1(String, IDictionary(String, Object), UMP)</a></td><td>
Creates a <a href="http://msdn2.microsoft.com/en-us/library/dn384712" target="_blank">CreatedAtRouteNegotiatedContentResult</a> (201 Created) with the specified values.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh835043" target="_blank">Dispose()</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh835414" target="_blank">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources that are used by the object and, optionally, releases the managed resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh944553" target="_blank">ExecuteAsync</a></td><td>
Executes asynchronously a single HTTP operation.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_Hosting_WebPageController_GetDependencyResolver">GetDependencyResolver</a></td><td>
Gets a dependency resolver.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_GetPage_11">GetPage(CancellationToken)</a></td><td>
Default page request handler.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_GetPage_10">GetPage(String, CancellationToken)</a></td><td>
Common page request handler.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_GetPage_9">GetPage(String, String, CancellationToken)</a></td><td>
Sub-folder request handler - depth 1.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_GetPage_8">GetPage(String, String, String, CancellationToken)</a></td><td>
Sub-folder request handler - depth 2.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_GetPage_7">GetPage(String, String, String, String, CancellationToken)</a></td><td>
Sub-folder request handler - depth 3.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_GetPage_6">GetPage(String, String, String, String, String, CancellationToken)</a></td><td>
Sub-folder request handler - depth 4.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_GetPage_5">GetPage(String, String, String, String, String, String, CancellationToken)</a></td><td>
Sub-folder request handler - depth 5.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_GetPage_4">GetPage(String, String, String, String, String, String, String, CancellationToken)</a></td><td>
Sub-folder request handler - depth 6.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_GetPage_3">GetPage(String, String, String, String, String, String, String, String, CancellationToken)</a></td><td>
Sub-folder request handler - depth 7.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_GetPage_2">GetPage(String, String, String, String, String, String, String, String, String, CancellationToken)</a></td><td>
Sub-folder request handler - depth 8.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_GetPage_1">GetPage(String, String, String, String, String, String, String, String, String, String, CancellationToken)</a></td><td>
Sub-folder request handler - depth 9.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_GetPage">GetPage(String, String, String, String, String, String, String, String, String, String, String, CancellationToken)</a></td><td>
Sub-folder request handler - depth 10.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh834971" target="_blank">Initialize</a></td><td>
Initializes the <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a> instance with the specified controllerContext.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn292629" target="_blank">InternalServerError()</a></td><td>
Creates an <a href="http://msdn2.microsoft.com/en-us/library/dn292655" target="_blank">InternalServerErrorResult</a> (500 Internal Server Error).
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn292630" target="_blank">InternalServerError(Exception)</a></td><td>
Creates an <a href="http://msdn2.microsoft.com/en-us/library/dn292656" target="_blank">ExceptionResult</a> (500 Internal Server Error) with the specified exception.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn337090" target="_blank">Json``1(UMP)</a></td><td>
Creates a <a href="http://msdn2.microsoft.com/en-us/library/dn337124" target="_blank">JsonResult</a> (200 OK) with the specified value.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn337089" target="_blank">Json``1(UMP, JsonSerializerSettings)</a></td><td>
Creates a <a href="http://msdn2.microsoft.com/en-us/library/dn337124" target="_blank">JsonResult</a> (200 OK) with the specified values.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn337092" target="_blank">Json``1(UMP, JsonSerializerSettings, Encoding)</a></td><td>
Creates a <a href="http://msdn2.microsoft.com/en-us/library/dn337124" target="_blank">JsonResult</a> (200 OK) with the specified values.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn271776" target="_blank">NotFound</a></td><td>
Creates a <a href="http://msdn2.microsoft.com/en-us/library/dn271781" target="_blank">NotFoundResult</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn292631" target="_blank">Ok()</a></td><td>
Creates an <a href="http://msdn2.microsoft.com/en-us/library/dn292657" target="_blank">OkResult</a> (200 OK).
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn314591" target="_blank">Ok``1(UMP)</a></td><td>
Creates an <a href="http://msdn2.microsoft.com/en-us/library/dn308866" target="_blank">OkNegotiatedContentResult</a> with the specified values.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_PostPage_10">PostPage(String, CancellationToken)</a></td><td>
Common post request handler.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_PostPage_9">PostPage(String, String, CancellationToken)</a></td><td>
// Sub-folder post handler - depth 1.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_PostPage_8">PostPage(String, String, String, CancellationToken)</a></td><td>
Sub-folder post handler - depth 2.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_PostPage_7">PostPage(String, String, String, String, CancellationToken)</a></td><td>
Sub-folder post handler - depth 3.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_PostPage_6">PostPage(String, String, String, String, String, CancellationToken)</a></td><td>
Sub-folder post handler - depth 4.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_PostPage_5">PostPage(String, String, String, String, String, String, CancellationToken)</a></td><td>
Sub-folder post handler - depth 5.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_PostPage_4">PostPage(String, String, String, String, String, String, String, CancellationToken)</a></td><td>
Sub-folder post handler - depth 6.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_PostPage_3">PostPage(String, String, String, String, String, String, String, String, CancellationToken)</a></td><td>
Sub-folder post handler - depth 7.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_PostPage_2">PostPage(String, String, String, String, String, String, String, String, String, CancellationToken)</a></td><td>
Sub-folder post handler - depth 8.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_PostPage_1">PostPage(String, String, String, String, String, String, String, String, String, String, CancellationToken)</a></td><td>
Sub-folder post handler - depth 9.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_WebPageController_PostPage">PostPage(String, String, String, String, String, String, String, String, String, String, String, CancellationToken)</a></td><td>
Sub-folder post handler - depth 10.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn479128" target="_blank">Redirect(String)</a></td><td>
Creates a redirect result (302 Found) with the specified value.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn479126" target="_blank">Redirect(Uri)</a></td><td>
Creates a redirect result (302 Found) with the specified value.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn479129" target="_blank">RedirectToRoute(String, Object)</a></td><td>
Creates a redirect to route result (302 Found) with the specified values.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn479127" target="_blank">RedirectToRoute(String, IDictionary(String, Object))</a></td><td>
Creates a redirect to route result (302 Found) with the specified values.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn314593" target="_blank">ResponseMessage</a></td><td>
Creates a <a href="http://msdn2.microsoft.com/en-us/library/dn308867" target="_blank">ResponseMessageResult</a> with the specified response.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn154057" target="_blank">StatusCode</a></td><td>
Creates a StatusCodeResult with the specified status code.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn338031" target="_blank">Unauthorized(AuthenticationHeaderValue[])</a></td><td>
Creates an <a href="http://msdn2.microsoft.com/en-us/library/dn338046" target="_blank">UnauthorizedResult</a> (401 Unauthorized) with the specified values.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn338032" target="_blank">Unauthorized(IEnumerable(AuthenticationHeaderValue))</a></td><td>
Creates an <a href="http://msdn2.microsoft.com/en-us/library/dn338046" target="_blank">UnauthorizedResult</a> (401 Unauthorized) with the specified values.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn573258" target="_blank">Validate``1(UMP)</a></td><td>
Validates the given entity and adds the validation errors to the model state under the empty prefix, if any.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dn573259" target="_blank">Validate``1(UMP, String)</a></td><td>
Validates the given entity and adds the validation errors to the model state, if any.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh834453" target="_blank">ApiController</a>.)</td></tr></table>&nbsp;
<a href="#webpagecontroller-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#webpagecontroller-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br />