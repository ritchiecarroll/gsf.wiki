# EmbeddedResourceProvider.GetDirectory Method 
 

Gets a virtual directory from the virtual file system.

**Namespace:**&nbsp;<a href="N_GSF_Web_Embedded">GSF.Web.Embedded</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/e0h688s7" target="_blank">VirtualDirectory</a> GetDirectory(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> virtualDir
)
```

**VB**<br />
``` VB
Public Overrides Function GetDirectory ( 
	virtualDir As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/e0h688s7" target="_blank">VirtualDirectory</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/e0h688s7" target="_blank">VirtualDirectory</a>^ GetDirectory(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ virtualDir
) override
```

**F#**<br />
``` F#
abstract GetDirectory : 
        virtualDir : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/e0h688s7" target="_blank">VirtualDirectory</a> 
override GetDirectory : 
        virtualDir : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/e0h688s7" target="_blank">VirtualDirectory</a> 
```

**JavaScript**<br />
``` JavaScript
function GetDirectory(virtualDir);
```


#### Parameters
&nbsp;<dl><dt>virtualDir</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path to the virtual directory.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e0h688s7" target="_blank">VirtualDirectory</a><br />A descendant of the <a href="http://msdn2.microsoft.com/en-us/library/e0h688s7" target="_blank">VirtualDirectory</a> class that represents a directory in the virtual file system.

## See Also


#### Reference
<a href="T_GSF_Web_Embedded_EmbeddedResourceProvider">EmbeddedResourceProvider Class</a><br /><a href="N_GSF_Web_Embedded">GSF.Web.Embedded Namespace</a><br />