# EmbeddedResourceVirtualFile Class
 

Represents a file object in embedded resource space.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">System.Web.Hosting.VirtualFileBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/45f3x148" target="_blank">System.Web.Hosting.VirtualFile</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Web.Hosting.EmbeddedResourceVirtualFile<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class EmbeddedResourceVirtualFile : <a href="http://msdn2.microsoft.com/en-us/library/45f3x148" target="_blank">VirtualFile</a>
```

**VB**<br />
``` VB
Public Class EmbeddedResourceVirtualFile
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/45f3x148" target="_blank">VirtualFile</a>
```

**C++**<br />
``` C++
public ref class EmbeddedResourceVirtualFile : public <a href="http://msdn2.microsoft.com/en-us/library/45f3x148" target="_blank">VirtualFile</a>
```

**F#**<br />
``` F#
type EmbeddedResourceVirtualFile =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/45f3x148" target="_blank">VirtualFile</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hosting.EmbeddedResourceVirtualFile = function();

Type.createClass(
	'GSF.Web.Hosting.EmbeddedResourceVirtualFile',
	<a href="http://msdn2.microsoft.com/en-us/library/45f3x148" target="_blank">VirtualFile</a>);
```

The EmbeddedResourceVirtualFile type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_EmbeddedResourceVirtualFile__ctor">EmbeddedResourceVirtualFile</a></td><td>
Initializes a new instance of the EmbeddedResourceVirtualFile class.</td></tr></table>&nbsp;
<a href="#embeddedresourcevirtualfile-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hosting_EmbeddedResourceVirtualFile_ContainingAssembly">ContainingAssembly</a></td><td>
Gets a reference to the assembly containing the virtual file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/332c48ws" target="_blank">IsDirectory</a></td><td>
Gets a value that indicates that this is a virtual resource that should be treated as a file.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/45f3x148" target="_blank">VirtualFile</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/eh2h083z" target="_blank">Name</a></td><td>
Gets the display name of the virtual resource.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hosting_EmbeddedResourceVirtualFile_ResourcePath">ResourcePath</a></td><td>
Gets the path to the embedded resource in the containing assembly.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c997a0bw" target="_blank">VirtualPath</a></td><td>
Gets the virtual file path.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>.)</td></tr></table>&nbsp;
<a href="#embeddedresourcevirtualfile-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3h6de012" target="_blank">InitializeLifetimeService</a></td><td>
Gives a <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a> instance an infinite lifetime by preventing a lease from being created.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_EmbeddedResourceVirtualFile_Open">Open</a></td><td>
Returns a read-only stream to the virtual resource.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/tw5t25xf" target="_blank">VirtualFile.Open()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#embeddedresourcevirtualfile-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#embeddedresourcevirtualfile-class">Back to Top</a>

## Remarks

This type is used by the <a href="T_GSF_Web_Hosting_EmbeddedResourcePathProvider">EmbeddedResourcePathProvider</a> to serve embedded resources as virtual files. The properties on the file can be used to retrieve an embedded resource stream from the <a href="P_GSF_Web_Hosting_EmbeddedResourceVirtualFile_ContainingAssembly">ContainingAssembly</a> at the appropriate <a href="P_GSF_Web_Hosting_EmbeddedResourceVirtualFile_ResourcePath">ResourcePath</a> using reflection. As part of the <a href="http://msdn2.microsoft.com/en-us/library/45f3x148" target="_blank">VirtualFile</a> interface, you can do this easily via <a href="M_GSF_Web_Hosting_EmbeddedResourceVirtualFile_Open">Open()</a>.

For more information on embedded resource virtual filesystem usage, see <a href="T_GSF_Web_Hosting_EmbeddedResourcePathProvider">EmbeddedResourcePathProvider</a>


## See Also


#### Reference
<a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br /><a href="T_GSF_Web_Hosting_EmbeddedResourcePathProvider">GSF.Web.Hosting.EmbeddedResourcePathProvider</a><br />