# SafeFileWatcher.Deleted Event
 

Occurs when a file or directory in the specified <a href="P_GSF_IO_SafeFileWatcher_Path">Path</a> is deleted.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/8bxfbd7s" target="_blank">FileSystemEventHandler</a> Deleted
```

**VB**<br />
``` VB
Public Event Deleted As <a href="http://msdn2.microsoft.com/en-us/library/8bxfbd7s" target="_blank">FileSystemEventHandler</a>
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/8bxfbd7s" target="_blank">FileSystemEventHandler</a>^ Deleted {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/8bxfbd7s" target="_blank">FileSystemEventHandler</a>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/8bxfbd7s" target="_blank">FileSystemEventHandler</a>^ value);
}
```

**F#**<br />
``` F#
member Deleted : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/8bxfbd7s" target="_blank">FileSystemEventHandler</a>,
    <a href="http://msdn2.microsoft.com/en-us/library/40yayd7f" target="_blank">FileSystemEventArgs</a>>

```

**JavaScript**<br />
``` JavaScript
function add_Deleted(value);
function remove_Deleted(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8bxfbd7s" target="_blank">System.IO.FileSystemEventHandler</a>

## See Also


#### Reference
<a href="T_GSF_IO_SafeFileWatcher">SafeFileWatcher Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />