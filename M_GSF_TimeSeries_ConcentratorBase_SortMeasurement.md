# ConcentratorBase.SortMeasurement Method 
 

Sorts the <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> placing the data point in its proper <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void SortMeasurement(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> measurement
)
```

**VB**<br />
``` VB
Public Overridable Sub SortMeasurement ( 
	measurement As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>
)
```

**C++**<br />
``` C++
public:
virtual void SortMeasurement(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ measurement
)
```

**F#**<br />
``` F#
abstract SortMeasurement : 
        measurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> -> unit 
override SortMeasurement : 
        measurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function SortMeasurement(measurement);
```


#### Parameters
&nbsp;<dl><dt>measurement</dt><dd>Type: <a href="T_GSF_TimeSeries_IMeasurement">GSF.TimeSeries.IMeasurement</a><br /><a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> to sort.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />