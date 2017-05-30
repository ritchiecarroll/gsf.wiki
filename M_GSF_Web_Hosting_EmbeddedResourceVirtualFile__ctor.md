# EmbeddedResourceVirtualFile Constructor 
 

Initializes a new instance of the <a href="T_GSF_Web_Hosting_EmbeddedResourceVirtualFile">EmbeddedResourceVirtualFile</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public EmbeddedResourceVirtualFile(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> virtualPath,
	<a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">Assembly</a> containingAssembly,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> resourcePath
)
```

**VB**<br />
``` VB
Public Sub New ( 
	virtualPath As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	containingAssembly As <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">Assembly</a>,
	resourcePath As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
EmbeddedResourceVirtualFile(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ virtualPath, 
	<a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">Assembly</a>^ containingAssembly, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ resourcePath
)
```

**F#**<br />
``` F#
new : 
        virtualPath : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        containingAssembly : <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">Assembly</a> * 
        resourcePath : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> EmbeddedResourceVirtualFile
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hosting.EmbeddedResourceVirtualFile = function(virtualPath, containingAssembly, resourcePath);
```


#### Parameters
&nbsp;<dl><dt>virtualPath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The virtual path to the resource represented by this instance.</dd><dt>containingAssembly</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">System.Reflection.Assembly</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">Assembly</a> containing the resource represented by this instance.</dd><dt>resourcePath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path to the embedded resource in the *containingAssembly*.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>Thrown if *containingAssembly* or *resourcePath* is a null reference (`Nothing` in Visual Basic).</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Thrown if *resourcePath* is <a href="http://msdn2.microsoft.com/en-us/library/74wsya52" target="_blank">Empty</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Web_Hosting_EmbeddedResourceVirtualFile">EmbeddedResourceVirtualFile Class</a><br /><a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br /><a href="T_GSF_Web_Hosting_EmbeddedResourceVirtualFile">GSF.Web.Hosting.EmbeddedResourceVirtualFile</a><br />