# FilePath.GetAvailableFreeSpace Method 
 

Tries to get the free space values for a given path. This path can be a network share or a mount point.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> GetAvailableFreeSpace(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> pathName,
	out <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> freeSpace,
	out <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> totalSize
)
```

**VB**<br />
``` VB
Public Shared Function GetAvailableFreeSpace ( 
	pathName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef freeSpace As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef totalSize As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> GetAvailableFreeSpace(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ pathName, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a>% freeSpace, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a>% totalSize
)
```

**F#**<br />
``` F#
static member GetAvailableFreeSpace : 
        pathName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        freeSpace : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> byref * 
        totalSize : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.IO.FilePath.GetAvailableFreeSpace = function(pathName, freeSpace, totalSize);
```


#### Parameters
&nbsp;<dl><dt>pathName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path to the location</dd><dt>freeSpace</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The number of user space bytes</dd><dt>totalSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The total number of bytes on the drive.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if successful; otherwise `false` if there was an error.

## See Also


#### Reference
<a href="T_GSF_IO_FilePath">FilePath Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />