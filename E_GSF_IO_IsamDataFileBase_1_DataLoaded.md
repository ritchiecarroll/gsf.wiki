# IsamDataFileBase(*T*).DataLoaded Event
 

Occurs when data has been read from disk into memory.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a> DataLoaded
```

**VB**<br />
``` VB
Public Event DataLoaded As <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>^ DataLoaded {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>^ value);
}
```

**F#**<br />
``` F#
member DataLoaded : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>,
    <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>>

```

**JavaScript**<br />
``` JavaScript
function add_DataLoaded(value);
function remove_DataLoaded(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">System.EventHandler</a>

## See Also


#### Reference
<a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T) Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />