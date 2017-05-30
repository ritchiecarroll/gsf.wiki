# SerializableTimeSeriesDataPoint Constructor (IDataPoint)
 

Initializes a new instance of the <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint">SerializableTimeSeriesDataPoint</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public SerializableTimeSeriesDataPoint(
	<a href="T_GSF_Historian_IDataPoint">IDataPoint</a> dataPoint
)
```

**VB**<br />
``` VB
Public Sub New ( 
	dataPoint As <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>
)
```

**C++**<br />
``` C++
public:
SerializableTimeSeriesDataPoint(
	<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^ dataPoint
)
```

**F#**<br />
``` F#
new : 
        dataPoint : <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> -> SerializableTimeSeriesDataPoint
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.DataServices.SerializableTimeSeriesDataPoint = function(dataPoint);
```


#### Parameters
&nbsp;<dl><dt>dataPoint</dt><dd>Type: <a href="T_GSF_Historian_IDataPoint">GSF.Historian.IDataPoint</a><br /><a href="T_GSF_Historian_IDataPoint">IDataPoint</a> from which <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint">SerializableTimeSeriesDataPoint</a> is to be initialized.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*dataPoint* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint">SerializableTimeSeriesDataPoint Class</a><br /><a href="Overload_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint__ctor">SerializableTimeSeriesDataPoint Overload</a><br /><a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br />