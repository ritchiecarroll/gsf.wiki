# OutageLog.Add Method (DateTimeOffset, DateTimeOffset)
 

Adds an outage to the <a href="T_GSF_IO_OutageLog">OutageLog</a>.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Add(
	<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> startTime,
	<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> endTime
)
```

**VB**<br />
``` VB
Public Sub Add ( 
	startTime As <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a>,
	endTime As <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a>
)
```

**C++**<br />
``` C++
public:
void Add(
	<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> startTime, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> endTime
)
```

**F#**<br />
``` F#
member Add : 
        startTime : <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> * 
        endTime : <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Add(startTime, endTime);
```


#### Parameters
&nbsp;<dl><dt>startTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">System.DateTimeOffset</a><br />Start time of outage.</dd><dt>endTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">System.DateTimeOffset</a><br />End time of outage.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_IO_OutageLog">OutageLog Class</a><br /><a href="Overload_GSF_IO_OutageLog_Add">Add Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />