# EmbeddedResourcePathProvider Class
 

A <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a> that allows serving pages from embedded resources.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">System.Web.Hosting.VirtualPathProvider</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Web.Hosting.EmbeddedResourcePathProvider<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class EmbeddedResourcePathProvider : <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>
```

**VB**<br />
``` VB
Public Class EmbeddedResourcePathProvider
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>
```

**C++**<br />
``` C++
public ref class EmbeddedResourcePathProvider : public <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>
```

**F#**<br />
``` F#
type EmbeddedResourcePathProvider =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hosting.EmbeddedResourcePathProvider = function();

Type.createClass(
	'GSF.Web.Hosting.EmbeddedResourcePathProvider',
	<a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>);
```

The EmbeddedResourcePathProvider type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_EmbeddedResourcePathProvider__ctor">EmbeddedResourcePathProvider</a></td><td>
Initializes a new instance of the EmbeddedResourcePathProvider class</td></tr></table>&nbsp;
<a href="#embeddedresourcepathprovider-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hosting_EmbeddedResourcePathProvider_AllowOverrides">AllowOverrides</a></td><td>
Gets a value indicating if embedded files can be overridden.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hosting_EmbeddedResourcePathProvider_Files">Files</a></td><td>
Gets the collection of files served by this provider.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/186dw58a" target="_blank">Previous</a></td><td>
Gets a reference to a previously registered <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a> object in the compilation system.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>.)</td></tr></table>&nbsp;
<a href="#embeddedresourcepathprovider-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms151596" target="_blank">CombineVirtualPaths</a></td><td>
Combines a base path with a relative path to return a complete path to a virtual resource.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w5xy7a63" target="_blank">DirectoryExists</a></td><td>
Gets a value that indicates whether a directory exists in the virtual file system.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_EmbeddedResourcePathProvider_FileExists">FileExists</a></td><td>
Gets a value that indicates whether a file exists in the virtual file system.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/04z75be0" target="_blank">VirtualPathProvider.FileExists(String)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_EmbeddedResourcePathProvider_GetCacheDependency">GetCacheDependency</a></td><td>
Creates a cache dependency based on the specified virtual paths.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y37x5yeh" target="_blank">VirtualPathProvider.GetCacheDependency(String, IEnumerable, DateTime)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/d0fwah4e" target="_blank">GetCacheKey</a></td><td>
Returns a cache key to use for the specified virtual path.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_Hosting_EmbeddedResourcePathProvider_GetConfiguredAssemblyNames">GetConfiguredAssemblyNames</a></td><td>
Gets the names of the configured assemblies from configuration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/72c8dk21" target="_blank">GetDirectory</a></td><td>
Gets a virtual directory from the virtual file system.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_EmbeddedResourcePathProvider_GetFile">GetFile</a></td><td>
Gets a virtual file from the virtual file system.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/22d7fc00" target="_blank">VirtualPathProvider.GetFile(String)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3kx4za3f" target="_blank">GetFileHash</a></td><td>
Returns a hash of the specified virtual paths.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hosting_EmbeddedResourcePathProvider_Initialize">Initialize</a></td><td>
Initializes the <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a> instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ms151597" target="_blank">VirtualPathProvider.Initialize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/sas3s32e" target="_blank">InitializeLifetimeService</a></td><td>
Gives the <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a> object an infinite lifetime by preventing a lease from being created.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_GSF_Web_Hosting_EmbeddedResourcePathProvider_MapResourceToWebApplication">MapResourceToWebApplication</a></td><td>
Maps an embedded resource ID into a web application relative path (~/path).</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hosting_EmbeddedResourcePathProvider_ProcessEmbeddedFiles">ProcessEmbeddedFiles</a></td><td>
Reads in the embedded files from an assembly an processes them into the virtual file system.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#embeddedresourcepathprovider-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Web_Hosting_EmbeddedResourcePathProvider_ConfigKeyAllowOverrides">ConfigKeyAllowOverrides</a></td><td>
Appsettings key that indicates if filesystem files should override embedded files.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Web_Hosting_EmbeddedResourcePathProvider_ConfigSectionName">ConfigSectionName</a></td><td>
The name of the configuration section containing the list of assemblies that should participate in the virtual filesystem.</td></tr></table>&nbsp;
<a href="#embeddedresourcepathprovider-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#embeddedresourcepathprovider-class">Back to Top</a>

## Remarks

ASP.NET retrieves files to serve via the <a href="http://msdn2.microsoft.com/en-us/library/1677yx1a" target="_blank">HostingEnvironment</a>. Rather than opening a file via <a href="http://msdn2.microsoft.com/en-us/library/3saad2h5" target="_blank">File</a>, you ask the <a href="http://msdn2.microsoft.com/en-us/library/1677yx1a" target="_blank">HostingEnvironment</a> for its <a href="http://msdn2.microsoft.com/en-us/library/2k8a33fw" target="_blank">VirtualPathProvider</a> and ask that provider for the file. The provider will return a <a href="http://msdn2.microsoft.com/en-us/library/45f3x148" target="_blank">VirtualFile</a> reference that will allow you to open a stream on the file and use the contents.

This implementation of <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a> allows you to serve files to ASP.NET through embedded resources. Rather than deploying your web forms, user controls, etc., to the file system, you can embed the files as resources right in your assembly and deploy just your assembly. The <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a> mechanism will take care of the rest.
&nbsp;<table><tr><th>![Caution](media/AlertCaution.png) Caution</th></tr><tr><td>Most <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a> implementations handle both directories and files. This implementation handles only files. As such, if the <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a> is used to enumerate available files (as in directory browsing), files provided via embedded resource will not be included.</td></tr></table>&nbsp;
To use this <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>, you need to do four things to your web application.

First, you need to set all of the files you want to serve from your assembly as embedded resources. By default, web forms and so forth are set as "content" files; setting them as embedded resources will package them into your assembly.

Second, in your `AssemblyInfo.cs` file (or whichever file you are declaring your assembly attributes in) you need to add one <a href="T_GSF_Web_Hosting_EmbeddedResourceFileAttribute">EmbeddedResourceFileAttribute</a> for every file you plan on serving. This lets the provider know which embedded resources are available and which are actually resources for other purposes. Your assembly attributes will look something like this:

**C#**<br />
``` C#
[assembly: EmbeddedResourceFileAttribute("MyNamespace.WebForm1.aspx", "MyNamespace")]
[assembly: EmbeddedResourceFileAttribute("MyNamespace.UserControl1.ascx", "MyNamespace")]
```

Third, you need to register this provider at application startup so ASP.NET knows to use it. In your `Global.asax`, during `Application_OnStart`, put the following:

**C#**<br />
``` C#
System.Web.Hosting.HostingEnvironment.RegisterVirtualPathProvider(new EmbeddedResourcePathProvider());
```

Fourth, in your `web.config` file, you need to set up a configuration section called `embeddedFileAssemblies` that lets the provider know which assemblies should be queried for embedded files. A sample configuration section looks like this:

```
<configuration>
  <configSections>
    <section name="embeddedFileAssemblies" type="GSF.Configuration.StringCollectionSectionHandler, GSF.Web.Hosting.EmbeddedResourcePathProvider"/>
  </configSections>
  <embeddedFileAssemblies>
    <add value="My.Web.Assembly"/>
  </embeddedFileAssemblies>
  <!-- ... other web.config items ... -->
</configuration>
```

Once you have that set up, you're ready to serve files from embedded resources. Simply deploy your application without putting the embedded resource files into the filesystem. When you visit the embedded locations, the provider will automatically retrieve the proper embedded resource.

File paths are mapped into the application using the <a href="T_GSF_Web_Hosting_EmbeddedResourceFileAttribute">EmbeddedResourceFileAttribute</a> declarations and the <a href="M_GSF_Web_Hosting_EmbeddedResourcePathProvider_MapResourceToWebApplication">MapResourceToWebApplication(String, String)</a> method. This allows you to set up your web application as normal in Visual Studio and the folder structure, which automatically generates namespaces for your embedded resources, will translate into virtual folders in the embedded resource "filesystem."

By default, files that are embedded as resources will take precedence over files in the filesystem. If you would like the files in the filesystem to take precedence (that is, if you would like to allow the filesystem to "override" embedded files), you can set a key in the `appSettings` section of your `web.config` file that enables overrides:

```
<configuration>
  <!-- ... other web.config items ... -->
  <appSettings>
    <add key="GSF.Web.Hosting.EmbeddedResourcePathProvider.AllowOverrides" value="true"/>
  </appSettings>
</configuration>
```

For more information on virtual filesystems in ASP.NET, check out <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a>.


## See Also


#### Reference
<a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br /><a href="T_GSF_Web_Hosting_EmbeddedResourceFileAttribute">GSF.Web.Hosting.EmbeddedResourceFileAttribute</a><br /><a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">System.Web.Hosting.VirtualPathProvider</a><br />