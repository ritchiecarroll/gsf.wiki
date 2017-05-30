# EmbeddedResourceFileAttribute Constructor 
 

Initializes a new instance of the <a href="T_GSF_Web_Hosting_EmbeddedResourceFileAttribute">EmbeddedResourceFileAttribute</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public EmbeddedResourceFileAttribute(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> resourcePath,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> resourceNamespace
)
```

**VB**<br />
``` VB
Public Sub New ( 
	resourcePath As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	resourceNamespace As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
EmbeddedResourceFileAttribute(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ resourcePath, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ resourceNamespace
)
```

**F#**<br />
``` F#
new : 
        resourcePath : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        resourceNamespace : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> EmbeddedResourceFileAttribute
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hosting.EmbeddedResourceFileAttribute = function(resourcePath, resourceNamespace);
```


#### Parameters
&nbsp;<dl><dt>resourcePath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path to the embedded resource. Used to get the resource as a stream from the assembly.</dd><dt>resourceNamespace</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The namespace the resource is in. This will generally be removed from the full resource path to calculate the "application path" for the embedded resource.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>Thrown if *resourcePath* or *resourceNamespace* is a null reference (`Nothing` in Visual Basic).</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Thrown if *resourcePath* is <a href="http://msdn2.microsoft.com/en-us/library/74wsya52" target="_blank">Empty</a> or if it only consists of periods and/or spaces.</td></tr></table>

## Remarks

Both *resourcePath* and *resourceNamespace* will be processed to have leading and trailing periods and spaces removed. If *resourcePath* ends up being empty, an <a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a> is thrown. No exception is thrown if *resourceNamespace* turns out empty.


## Examples

If the *resourcePath* is `RootNS.SubNS.AppRoot.Folder.File.aspx` and the *resourceNamespace* is `RootNS.SubNS.AppRoot`, the virtual "path" to the embedded file will be `Folder.File.aspx` (which will be converted by the <a href="T_GSF_Web_Hosting_EmbeddedResourcePathProvider">EmbeddedResourcePathProvider</a> to `~/Folder/File.aspx`).


## See Also


#### Reference
<a href="T_GSF_Web_Hosting_EmbeddedResourceFileAttribute">EmbeddedResourceFileAttribute Class</a><br /><a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br /><a href="T_GSF_Web_Hosting_EmbeddedResourceFileAttribute">GSF.Web.Hosting.EmbeddedResourceFileAttribute</a><br />