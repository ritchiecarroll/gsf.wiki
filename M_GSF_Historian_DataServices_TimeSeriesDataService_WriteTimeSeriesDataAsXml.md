# TimeSeriesDataService.WriteTimeSeriesDataAsXml Method 
 

Writes *data* received in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Xml</a> format to the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void WriteTimeSeriesDataAsXml(
	<a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> data
)
```

**VB**<br />
``` VB
Public Sub WriteTimeSeriesDataAsXml ( 
	data As <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a>
)
```

**C++**<br />
``` C++
public:
virtual void WriteTimeSeriesDataAsXml(
	<a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a>^ data
) sealed
```

**F#**<br />
``` F#
abstract WriteTimeSeriesDataAsXml : 
        data : <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> -> unit 
override WriteTimeSeriesDataAsXml : 
        data : <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function WriteTimeSeriesDataAsXml(data);
```


#### Parameters
&nbsp;<dl><dt>data</dt><dd>Type: <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">GSF.Historian.DataServices.SerializableTimeSeriesData</a><br />An <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> object.</dd></dl>

#### Implements
<a href="M_GSF_Historian_DataServices_ITimeSeriesDataService_WriteTimeSeriesDataAsXml">ITimeSeriesDataService.WriteTimeSeriesDataAsXml(SerializableTimeSeriesData)</a><br />

## See Also


#### Reference
<a href="T_GSF_Historian_DataServices_TimeSeriesDataService">TimeSeriesDataService Class</a><br /><a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br />