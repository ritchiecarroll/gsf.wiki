# ConcentratorBase.AssignMeasurementToFrame Method 
 

Assigns <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> to its associated <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void AssignMeasurementToFrame(
	<a href="T_GSF_TimeSeries_IFrame">IFrame</a> frame,
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> measurement
)
```

**VB**<br />
``` VB
Protected Overridable Sub AssignMeasurementToFrame ( 
	frame As <a href="T_GSF_TimeSeries_IFrame">IFrame</a>,
	measurement As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>
)
```

**C++**<br />
``` C++
protected:
virtual void AssignMeasurementToFrame(
	<a href="T_GSF_TimeSeries_IFrame">IFrame</a>^ frame, 
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ measurement
)
```

**F#**<br />
``` F#
abstract AssignMeasurementToFrame : 
        frame : <a href="T_GSF_TimeSeries_IFrame">IFrame</a> * 
        measurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> -> unit 
override AssignMeasurementToFrame : 
        frame : <a href="T_GSF_TimeSeries_IFrame">IFrame</a> * 
        measurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function AssignMeasurementToFrame(frame, measurement);
```


#### Parameters
&nbsp;<dl><dt>frame</dt><dd>Type: <a href="T_GSF_TimeSeries_IFrame">GSF.TimeSeries.IFrame</a><br />The <a href="T_GSF_TimeSeries_IFrame">IFrame</a> that is used.</dd><dt>measurement</dt><dd>Type: <a href="T_GSF_TimeSeries_IMeasurement">GSF.TimeSeries.IMeasurement</a><br />The type of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> to use."/></dd></dl>

## Remarks
Derived classes can choose to override this method to handle custom assignment of a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> to its <a href="T_GSF_TimeSeries_IFrame">IFrame</a>. Default behavior simply assigns measurement to frame's keyed measurement dictionary: 
```
frame.Measurements[measurement.Key] = measurement;
```


## See Also


#### Reference
<a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />