# FileProcessor.Error Event
 

Event triggered when an unexpected error occurs during normal operation of the <a href="T_GSF_IO_FileProcessor">FileProcessor</a>.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/f48y2e7s" target="_blank">ErrorEventArgs</a>> Error
```

**VB**<br />
``` VB
Public Event Error As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/f48y2e7s" target="_blank">ErrorEventArgs</a>)
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/f48y2e7s" target="_blank">ErrorEventArgs</a>^>^ Error {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/f48y2e7s" target="_blank">ErrorEventArgs</a>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/f48y2e7s" target="_blank">ErrorEventArgs</a>^>^ value);
}
```

**F#**<br />
``` F#
member Error : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/f48y2e7s" target="_blank">ErrorEventArgs</a>>,
    <a href="http://msdn2.microsoft.com/en-us/library/f48y2e7s" target="_blank">ErrorEventArgs</a>>

```

**JavaScript**<br />
``` JavaScript
function add_Error(value);
function remove_Error(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="http://msdn2.microsoft.com/en-us/library/f48y2e7s" target="_blank">ErrorEventArgs</a>)

## See Also


#### Reference
<a href="T_GSF_IO_FileProcessor">FileProcessor Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />