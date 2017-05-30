# IPacket.ExtractTimeSeriesData Method 
 

Extracts time-series data from the packet.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Packets">GSF.Historian.Packets</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> ExtractTimeSeriesData()
```

**VB**<br />
``` VB
Function ExtractTimeSeriesData As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)
```

**C++**<br />
``` C++
<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^ ExtractTimeSeriesData()
```

**F#**<br />
``` F#
abstract ExtractTimeSeriesData : unit -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> 

```

**JavaScript**<br />
``` JavaScript
function ExtractTimeSeriesData();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)<br />An <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> object of <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>s if the packet contains time-series data; otherwise null.

## See Also


#### Reference
<a href="T_GSF_Historian_Packets_IPacket">IPacket Interface</a><br /><a href="N_GSF_Historian_Packets">GSF.Historian.Packets Namespace</a><br />