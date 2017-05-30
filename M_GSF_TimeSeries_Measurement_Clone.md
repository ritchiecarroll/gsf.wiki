# Measurement.Clone Method (IMeasurement)
 

Creates a copy of the specified measurement.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_TimeSeries_Measurement">Measurement</a> Clone(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> measurementToClone
)
```

**VB**<br />
``` VB
Public Shared Function Clone ( 
	measurementToClone As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>
) As <a href="T_GSF_TimeSeries_Measurement">Measurement</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_TimeSeries_Measurement">Measurement</a>^ Clone(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ measurementToClone
)
```

**F#**<br />
``` F#
static member Clone : 
        measurementToClone : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> -> <a href="T_GSF_TimeSeries_Measurement">Measurement</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Measurement.Clone = function(measurementToClone);
```


#### Parameters
&nbsp;<dl><dt>measurementToClone</dt><dd>Type: <a href="T_GSF_TimeSeries_IMeasurement">GSF.TimeSeries.IMeasurement</a><br />Specified measurement to clone.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_Measurement">Measurement</a><br />A copy of the <a href="T_GSF_TimeSeries_Measurement">Measurement</a> object.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Measurement">Measurement Class</a><br /><a href="Overload_GSF_TimeSeries_Measurement_Clone">Clone Overload</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />