# FileProcessor.Processing Event
 

Event triggered when a file is to be processed.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_IO_FileProcessorEventArgs">FileProcessorEventArgs</a>> Processing
```

**VB**<br />
``` VB
Public Event Processing As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_IO_FileProcessorEventArgs">FileProcessorEventArgs</a>)
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_IO_FileProcessorEventArgs">FileProcessorEventArgs</a>^>^ Processing {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_IO_FileProcessorEventArgs">FileProcessorEventArgs</a>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_IO_FileProcessorEventArgs">FileProcessorEventArgs</a>^>^ value);
}
```

**F#**<br />
``` F#
member Processing : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_IO_FileProcessorEventArgs">FileProcessorEventArgs</a>>,
    <a href="T_GSF_IO_FileProcessorEventArgs">FileProcessorEventArgs</a>>

```

**JavaScript**<br />
``` JavaScript
function add_Processing(value);
function remove_Processing(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_IO_FileProcessorEventArgs">FileProcessorEventArgs</a>)

## See Also


#### Reference
<a href="T_GSF_IO_FileProcessor">FileProcessor Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />