# SerializableTimeSeriesData Constructor (IEnumerable(IDataPoint))
 

Initializes a new instance of the <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public SerializableTimeSeriesData(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> dataPoints
)
```

**VB**<br />
``` VB
Public Sub New ( 
	dataPoints As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)
)
```

**C++**<br />
``` C++
public:
SerializableTimeSeriesData(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^>^ dataPoints
)
```

**F#**<br />
``` F#
new : 
        dataPoints : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>> -> SerializableTimeSeriesData
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.DataServices.SerializableTimeSeriesData = function(dataPoints);
```


#### Parameters
&nbsp;<dl><dt>dataPoints</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>)<br />List of <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> from which <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData</a> is to be initialized.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*dataPoints* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">SerializableTimeSeriesData Class</a><br /><a href="Overload_GSF_Historian_DataServices_SerializableTimeSeriesData__ctor">SerializableTimeSeriesData Overload</a><br /><a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br />