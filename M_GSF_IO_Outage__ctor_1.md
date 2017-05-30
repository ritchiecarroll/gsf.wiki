# Outage Constructor (DateTimeOffset, DateTimeOffset)
 

Creates a new <a href="T_GSF_IO_Outage">Outage</a> with the specified start and end time.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public Outage(
	<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> startTime,
	<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> endTime
)
```

**VB**<br />
``` VB
Public Sub New ( 
	startTime As <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a>,
	endTime As <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a>
)
```

**C++**<br />
``` C++
public:
Outage(
	<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> startTime, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> endTime
)
```

**F#**<br />
``` F#
new : 
        startTime : <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> * 
        endTime : <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> -> Outage
```

**JavaScript**<br />
``` JavaScript
GSF.IO.Outage = function(startTime, endTime);
```


#### Parameters
&nbsp;<dl><dt>startTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">System.DateTimeOffset</a><br />Start time for outage.</dd><dt>endTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">System.DateTimeOffset</a><br />End time for outage.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_IO_Outage">Outage Class</a><br /><a href="Overload_GSF_IO_Outage__ctor">Outage Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />