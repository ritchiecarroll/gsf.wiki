# PacketType101.ExtractTimeSeriesData Method 
 

Extracts time-series data from <a href="T_GSF_Historian_Packets_PacketType101">PacketType101</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Packets">GSF.Historian.Packets</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> ExtractTimeSeriesData()
```

**VB**<br />
``` VB
Public Overrides Function ExtractTimeSeriesData As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^ ExtractTimeSeriesData() override
```

**F#**<br />
``` F#
abstract ExtractTimeSeriesData : unit -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> 
override ExtractTimeSeriesData : unit -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> 
```

**JavaScript**<br />
``` JavaScript
function ExtractTimeSeriesData();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)<br />An <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> object of <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>s.

#### Implements
<a href="M_GSF_Historian_Packets_IPacket_ExtractTimeSeriesData">IPacket.ExtractTimeSeriesData()</a><br />

## See Also


#### Reference
<a href="T_GSF_Historian_Packets_PacketType101">PacketType101 Class</a><br /><a href="N_GSF_Historian_Packets">GSF.Historian.Packets Namespace</a><br />