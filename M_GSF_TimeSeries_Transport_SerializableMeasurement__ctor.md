# SerializableMeasurement Constructor (IMeasurement, Encoding)
 

Creates a new <a href="T_GSF_TimeSeries_Transport_SerializableMeasurement">SerializableMeasurement</a> from an existing <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public SerializableMeasurement(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> measurement,
	<a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a> encoding
)
```

**VB**<br />
``` VB
Public Sub New ( 
	measurement As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>,
	encoding As <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a>
)
```

**C++**<br />
``` C++
public:
SerializableMeasurement(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ measurement, 
	<a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a>^ encoding
)
```

**F#**<br />
``` F#
new : 
        measurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> * 
        encoding : <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a> -> SerializableMeasurement
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.SerializableMeasurement = function(measurement, encoding);
```


#### Parameters
&nbsp;<dl><dt>measurement</dt><dd>Type: <a href="T_GSF_TimeSeries_IMeasurement">GSF.TimeSeries.IMeasurement</a><br />Source <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.</dd><dt>encoding</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">System.Text.Encoding</a><br />Character encoding used to convert strings to binary.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_SerializableMeasurement">SerializableMeasurement Class</a><br /><a href="Overload_GSF_TimeSeries_Transport_SerializableMeasurement__ctor">SerializableMeasurement Overload</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />