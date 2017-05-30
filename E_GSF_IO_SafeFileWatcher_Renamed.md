# SafeFileWatcher.Renamed Event
 

Occurs when a file or directory in the specified <a href="P_GSF_IO_SafeFileWatcher_Path">Path</a> is renamed.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/8da829t8" target="_blank">RenamedEventHandler</a> Renamed
```

**VB**<br />
``` VB
Public Event Renamed As <a href="http://msdn2.microsoft.com/en-us/library/8da829t8" target="_blank">RenamedEventHandler</a>
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/8da829t8" target="_blank">RenamedEventHandler</a>^ Renamed {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/8da829t8" target="_blank">RenamedEventHandler</a>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/8da829t8" target="_blank">RenamedEventHandler</a>^ value);
}
```

**F#**<br />
``` F#
member Renamed : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/8da829t8" target="_blank">RenamedEventHandler</a>,
    <a href="http://msdn2.microsoft.com/en-us/library/hkx0zbk1" target="_blank">RenamedEventArgs</a>>

```

**JavaScript**<br />
``` JavaScript
function add_Renamed(value);
function remove_Renamed(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8da829t8" target="_blank">System.IO.RenamedEventHandler</a>

## See Also


#### Reference
<a href="T_GSF_IO_SafeFileWatcher">SafeFileWatcher Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />