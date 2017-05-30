# EmbeddedResourceProvider Class
 

Represents a <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a> that allows access to embedded resources.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">System.Web.Hosting.VirtualPathProvider</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Web.Embedded.EmbeddedResourceProvider<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Embedded">GSF.Web.Embedded</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class EmbeddedResourceProvider : <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>
```

**VB**<br />
``` VB
Public Class EmbeddedResourceProvider
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>
```

**C++**<br />
``` C++
public ref class EmbeddedResourceProvider : public <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>
```

**F#**<br />
``` F#
type EmbeddedResourceProvider =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Embedded.EmbeddedResourceProvider = function();

Type.createClass(
	'GSF.Web.Embedded.EmbeddedResourceProvider',
	<a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>);
```

The EmbeddedResourceProvider type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Embedded_EmbeddedResourceProvider__ctor">EmbeddedResourceProvider</a></td><td>
Initializes a new instance of the EmbeddedResourceProvider class</td></tr></table>&nbsp;
<a href="#embeddedresourceprovider-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/186dw58a" target="_blank">Previous</a></td><td>
Gets a reference to a previously registered <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a> object in the compilation system.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>.)</td></tr></table>&nbsp;
<a href="#embeddedresourceprovider-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms151596" target="_blank">CombineVirtualPaths</a></td><td>
Combines a base path with a relative path to return a complete path to a virtual resource.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Embedded_EmbeddedResourceProvider_DirectoryExists">DirectoryExists</a></td><td>
Gets a value that indicates whether a directory exists in the virtual file system.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/w5xy7a63" target="_blank">VirtualPathProvider.DirectoryExists(String)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Embedded_EmbeddedResourceProvider_FileExists">FileExists</a></td><td>
Gets a value that indicates whether a file exists in the virtual file system.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/04z75be0" target="_blank">VirtualPathProvider.FileExists(String)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Embedded_EmbeddedResourceProvider_GetCacheDependency">GetCacheDependency</a></td><td>
Creates a cache dependency based on the specified virtual paths.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y37x5yeh" target="_blank">VirtualPathProvider.GetCacheDependency(String, IEnumerable, DateTime)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/d0fwah4e" target="_blank">GetCacheKey</a></td><td>
Returns a cache key to use for the specified virtual path.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Embedded_EmbeddedResourceProvider_GetDirectory">GetDirectory</a></td><td>
Gets a virtual directory from the virtual file system.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/72c8dk21" target="_blank">VirtualPathProvider.GetDirectory(String)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Embedded_EmbeddedResourceProvider_GetFile">GetFile</a></td><td>
Gets a file from the virtual file system.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/22d7fc00" target="_blank">VirtualPathProvider.GetFile(String)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3kx4za3f" target="_blank">GetFileHash</a></td><td>
Returns a hash of the specified virtual paths.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms151597" target="_blank">Initialize</a></td><td>
Initializes the <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a> instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/sas3s32e" target="_blank">InitializeLifetimeService</a></td><td>
Gives the <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a> object an infinite lifetime by preventing a lease from being created.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_Embedded_EmbeddedResourceProvider_Register">Register</a></td><td>
Registers the EmbeddedResourceProvider within a <a href="http://msdn2.microsoft.com/en-us/library/1677yx1a" target="_blank">HostingEnvironment</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#embeddedresourceprovider-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#embeddedresourceprovider-class">Back to Top</a>

## Remarks

This provider responds to requests for embedded resources when the virtual path begins with an "@", e.g., http://localhost/@GSF.Web.Model.Scripts.gsf.web.client.js

To use, add the following to the Global.asax.cs Application_Start function: 
```
// Add additional virtual path provider to allow access to embedded resources
EmbeddedResourceProvider.Register();
```
 Then add the namespace paths to the embedded resources for which you need access to the Web.config <system.webServer> section: 
```
<system.webServer>
  <handlers>
    <!-- Add embedded resource handler for GSF script resources using slash delimiters -->
    <add name="EmbeddedResourceHandler-GSFScripts" path="@GSF/Web/Model/Scripts/*" verb="*" type="System.Web.StaticFileHandler" allowPathInfo="true" />
    <!-- Add embedded resource handler for GSF view resources using slash delimiters -->
    <add name="EmbeddedResourceHandler-GSFViews" path="@GSF/Web/Model/Views/*" verb="*" type="System.Web.StaticFileHandler" allowPathInfo="true" />
    <!-- Add embedded resource handler for GSF handler resources using slash delimiters -->
    <add name="EmbeddedResourceHandler-GSFHandlers" path="@GSF/Web/Model/Handlers/*" verb="*" type="System.Web.UI.SimpleHandlerFactory" allowPathInfo="true" />
    <!-- Add embedded resource handler for fully qualified type names using dot delimiters (this should be defined last) -->
    <add name="EmbeddedResourceHandler-FQName" path="@*" verb="*" type="System.Web.StaticFileHandler" allowPathInfo="true" />
  </handlers>
</system.webServer>
```



## See Also


#### Reference
<a href="N_GSF_Web_Embedded">GSF.Web.Embedded Namespace</a><br />