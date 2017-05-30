# SafeFileWatcher.Error Event
 

Occurs when the internal buffer overflows.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/zf45yzfe" target="_blank">ErrorEventHandler</a> Error
```

**VB**<br />
``` VB
Public Event Error As <a href="http://msdn2.microsoft.com/en-us/library/zf45yzfe" target="_blank">ErrorEventHandler</a>
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/zf45yzfe" target="_blank">ErrorEventHandler</a>^ Error {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/zf45yzfe" target="_blank">ErrorEventHandler</a>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/zf45yzfe" target="_blank">ErrorEventHandler</a>^ value);
}
```

**F#**<br />
``` F#
member Error : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/zf45yzfe" target="_blank">ErrorEventHandler</a>,
    <a href="http://msdn2.microsoft.com/en-us/library/f48y2e7s" target="_blank">ErrorEventArgs</a>>

```

**JavaScript**<br />
``` JavaScript
function add_Error(value);
function remove_Error(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/zf45yzfe" target="_blank">System.IO.ErrorEventHandler</a>

## See Also


#### Reference
<a href="T_GSF_IO_SafeFileWatcher">SafeFileWatcher Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />