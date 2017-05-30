# TimeSeriesDataService.WriteTimeSeriesDataAsJson Method 
 

Writes *data* received in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format to the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void WriteTimeSeriesDataAsJson(
	<a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> data
)
```

**VB**<br />
``` VB
Public Sub WriteTimeSeriesDataAsJson ( 
	data As <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a>
)
```

**C++**<br />
``` C++
public:
virtual void WriteTimeSeriesDataAsJson(
	<a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a>^ data
) sealed
```

**F#**<br />
``` F#
abstract WriteTimeSeriesDataAsJson : 
        data : <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> -> unit 
override WriteTimeSeriesDataAsJson : 
        data : <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function WriteTimeSeriesDataAsJson(data);
```


#### Parameters
&nbsp;<dl><dt>data</dt><dd>Type: <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">GSF.Historian.DataServices.SerializableTimeSeriesData</a><br />An <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> object.</dd></dl>

#### Implements
<a href="M_GSF_Historian_DataServices_ITimeSeriesDataService_WriteTimeSeriesDataAsJson">ITimeSeriesDataService.WriteTimeSeriesDataAsJson(SerializableTimeSeriesData)</a><br />

## See Also


#### Reference
<a href="T_GSF_Historian_DataServices_TimeSeriesDataService">TimeSeriesDataService Class</a><br /><a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br />