# EmbeddedResourcePathProvider.GetFile Method 
 

Gets a virtual file from the virtual file system.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/45f3x148" target="_blank">VirtualFile</a> GetFile(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> virtualPath
)
```

**VB**<br />
``` VB
Public Overrides Function GetFile ( 
	virtualPath As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/45f3x148" target="_blank">VirtualFile</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/45f3x148" target="_blank">VirtualFile</a>^ GetFile(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ virtualPath
) override
```

**F#**<br />
``` F#
abstract GetFile : 
        virtualPath : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/45f3x148" target="_blank">VirtualFile</a> 
override GetFile : 
        virtualPath : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/45f3x148" target="_blank">VirtualFile</a> 
```

**JavaScript**<br />
``` JavaScript
function GetFile(virtualPath);
```


#### Parameters
&nbsp;<dl><dt>virtualPath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path to the virtual file.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/45f3x148" target="_blank">VirtualFile</a><br />A descendent of the <a href="http://msdn2.microsoft.com/en-us/library/45f3x148" target="_blank">VirtualFile</a> class that represents a file in the virtual file system.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>Thrown if *virtualPath* is a null reference (`Nothing` in Visual Basic).</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Thrown if *virtualPath* is <a href="http://msdn2.microsoft.com/en-us/library/74wsya52" target="_blank">Empty</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Web_Hosting_EmbeddedResourcePathProvider">EmbeddedResourcePathProvider Class</a><br /><a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br /><a href="T_GSF_Web_Hosting_EmbeddedResourcePathProvider">GSF.Web.Hosting.EmbeddedResourcePathProvider</a><br /><a href="http://msdn2.microsoft.com/en-us/library/22d7fc00" target="_blank">VirtualPathProvider.GetFile(String)</a><br />