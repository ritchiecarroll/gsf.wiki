# FilePath.DisconnectFromNetworkShare Method (String, Boolean)
 

Disconnects the specified network share.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void DisconnectFromNetworkShare(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sharename,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> force
)
```

**VB**<br />
``` VB
Public Shared Sub DisconnectFromNetworkShare ( 
	sharename As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	force As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
static void DisconnectFromNetworkShare(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ sharename, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> force
)
```

**F#**<br />
``` F#
static member DisconnectFromNetworkShare : 
        sharename : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        force : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.IO.FilePath.DisconnectFromNetworkShare = function(sharename, force);
```


#### Parameters
&nbsp;<dl><dt>sharename</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />UNC share name to disconnect from.</dd><dt>force</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` to force a disconnect; otherwise `false`.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_IO_FilePath">FilePath Class</a><br /><a href="Overload_GSF_IO_FilePath_DisconnectFromNetworkShare">DisconnectFromNetworkShare Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />