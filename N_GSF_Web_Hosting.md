# GSF.Web.Hosting Namespace
 

Contains classes that make-up the framework for serving content embedded in .NET assemblies over the web.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Web_Hosting_EmbeddedResourceFileAttribute">EmbeddedResourceFileAttribute</a></td><td>
Attribute indicating the location of an embedded resource that should be served by the <a href="T_GSF_Web_Hosting_EmbeddedResourcePathProvider">EmbeddedResourcePathProvider</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Web_Hosting_EmbeddedResourcePathProvider">EmbeddedResourcePathProvider</a></td><td>
A <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a> that allows serving pages from embedded resources.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Web_Hosting_EmbeddedResourceVirtualFile">EmbeddedResourceVirtualFile</a></td><td>
Represents a file object in embedded resource space.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Web_Hosting_VirtualFileBaseCollection">VirtualFileBaseCollection</a></td><td>
A strongly typed <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection(TKey, TItem)</a> where each element is a <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a> and is keyed off of the <a href="http://msdn2.microsoft.com/en-us/library/c997a0bw" target="_blank">VirtualPath</a> property.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Web_Hosting_WebPageController">WebPageController</a></td><td>
Defines a mini-web server with Razor support using the self-hosted API controller.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Web_Hosting_WebServer">WebServer</a></td><td>
Represents the web server engine for <a href="T_GSF_Web_Hosting_WebPageController">WebPageController</a> instances.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Web_Hosting_IHostedHttpHandler">IHostedHttpHandler</a></td><td>
Defines an HTTP handler for self-hosted <a href="T_GSF_Web_Hosting_WebServer">WebServer</a> instances.</td></tr></table>&nbsp;
