# TimeSeriesDataService.ReadSelectHistoricTimeSeriesDataAsJsonPost Method 
 

Reads historic time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format.

**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> ReadSelectHistoricTimeSeriesDataAsJsonPost(
	<a href="T_GSF_Historian_DataServices_SerializableReadRequestData">SerializableReadRequestData</a> data
)
```

**VB**<br />
``` VB
Public Function ReadSelectHistoricTimeSeriesDataAsJsonPost ( 
	data As <a href="T_GSF_Historian_DataServices_SerializableReadRequestData">SerializableReadRequestData</a>
) As <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a>
```

**C++**<br />
``` C++
public:
virtual <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a>^ ReadSelectHistoricTimeSeriesDataAsJsonPost(
	<a href="T_GSF_Historian_DataServices_SerializableReadRequestData">SerializableReadRequestData</a>^ data
) sealed
```

**F#**<br />
``` F#
abstract ReadSelectHistoricTimeSeriesDataAsJsonPost : 
        data : <a href="T_GSF_Historian_DataServices_SerializableReadRequestData">SerializableReadRequestData</a> -> <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> 
override ReadSelectHistoricTimeSeriesDataAsJsonPost : 
        data : <a href="T_GSF_Historian_DataServices_SerializableReadRequestData">SerializableReadRequestData</a> -> <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> 
```

**JavaScript**<br />
``` JavaScript
function ReadSelectHistoricTimeSeriesDataAsJsonPost(data);
```


#### Parameters
&nbsp;<dl><dt>data</dt><dd>Type: <a href="T_GSF_Historian_DataServices_SerializableReadRequestData">GSF.Historian.DataServices.SerializableReadRequestData</a><br />JSON serialized post request.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a><br />An <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> object.

#### Implements
<a href="M_GSF_Historian_DataServices_ITimeSeriesDataService_ReadSelectHistoricTimeSeriesDataAsJsonPost">ITimeSeriesDataService.ReadSelectHistoricTimeSeriesDataAsJsonPost(SerializableReadRequestData)</a><br />

## See Also


#### Reference
<a href="T_GSF_Historian_DataServices_TimeSeriesDataService">TimeSeriesDataService Class</a><br /><a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br />