# TimeSeriesDataService.ReadSelectHistoricTimeSeriesDataAsJson Method 
 

Reads historic time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format.

**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> ReadSelectHistoricTimeSeriesDataAsJson(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> idList,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> startTime,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> endTime
)
```

**VB**<br />
``` VB
Public Function ReadSelectHistoricTimeSeriesDataAsJson ( 
	idList As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	startTime As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	endTime As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a>
```

**C++**<br />
``` C++
public:
virtual <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a>^ ReadSelectHistoricTimeSeriesDataAsJson(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ idList, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ startTime, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ endTime
) sealed
```

**F#**<br />
``` F#
abstract ReadSelectHistoricTimeSeriesDataAsJson : 
        idList : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        startTime : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        endTime : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> 
override ReadSelectHistoricTimeSeriesDataAsJson : 
        idList : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        startTime : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        endTime : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> 
```

**JavaScript**<br />
``` JavaScript
function ReadSelectHistoricTimeSeriesDataAsJson(idList, startTime, endTime);
```


#### Parameters
&nbsp;<dl><dt>idList</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A comma or semi-colon delimited list of IDs for which historic time-series data is to be read.</dd><dt>startTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Start time in <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> format of the timespan for which historic time-series data is to be read.</dd><dt>endTime</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />End time in <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> format of the timespan for which historic time-series data is to be read.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a><br />An <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> object.

#### Implements
<a href="M_GSF_Historian_DataServices_ITimeSeriesDataService_ReadSelectHistoricTimeSeriesDataAsJson">ITimeSeriesDataService.ReadSelectHistoricTimeSeriesDataAsJson(String, String, String)</a><br />

## See Also


#### Reference
<a href="T_GSF_Historian_DataServices_TimeSeriesDataService">TimeSeriesDataService Class</a><br /><a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br />