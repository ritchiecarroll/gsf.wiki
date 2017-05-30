# SafeFileWatcher.IncludeSubdirectories Property 
 

Gets or sets a value indicating whether subdirectories within the specified path should be monitored.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IncludeSubdirectories { get; set; }
```

**VB**<br />
``` VB
Public Property IncludeSubdirectories As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IncludeSubdirectories {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
member IncludeSubdirectories : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_IncludeSubdirectories();
function set_IncludeSubdirectories(value);
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if you want to monitor subdirectories; otherwise, false. The default is false.

## See Also


#### Reference
<a href="T_GSF_IO_SafeFileWatcher">SafeFileWatcher Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />