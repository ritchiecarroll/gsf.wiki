# EmbeddedResourceProvider.DirectoryExists Method 
 

Gets a value that indicates whether a directory exists in the virtual file system.

**Namespace:**&nbsp;<a href="N_GSF_Web_Embedded">GSF.Web.Embedded</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> DirectoryExists(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> virtualDir
)
```

**VB**<br />
``` VB
Public Overrides Function DirectoryExists ( 
	virtualDir As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> DirectoryExists(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ virtualDir
) override
```

**F#**<br />
``` F#
abstract DirectoryExists : 
        virtualDir : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override DirectoryExists : 
        virtualDir : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function DirectoryExists(virtualDir);
```


#### Parameters
&nbsp;<dl><dt>virtualDir</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path to the virtual directory.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the directory exists in the virtual file system; otherwise, false.

## See Also


#### Reference
<a href="T_GSF_Web_Embedded_EmbeddedResourceProvider">EmbeddedResourceProvider Class</a><br /><a href="N_GSF_Web_Embedded">GSF.Web.Embedded Namespace</a><br />