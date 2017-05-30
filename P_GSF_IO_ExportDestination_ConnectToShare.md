# ExportDestination.ConnectToShare Property 
 

Determines whether or not to attempt network connection to share specified in <a href="P_GSF_IO_ExportDestination_DestinationFile">DestinationFile</a>.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ConnectToShare { get; set; }
```

**VB**<br />
``` VB
Public Property ConnectToShare As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ConnectToShare {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
member ConnectToShare : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ConnectToShare();
function set_ConnectToShare(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
This option is ignored under Mono deployments.

## See Also


#### Reference
<a href="T_GSF_IO_ExportDestination">ExportDestination Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />