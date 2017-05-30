# ActionAdapterBase.TryGetMinimumNeededMeasurements Method 
 

Attempts to retrieve the minimum needed number of measurements from the frame (as specified by MinimumMeasurementsToUse)

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetMinimumNeededMeasurements(
	<a href="T_GSF_TimeSeries_IFrame">IFrame</a> frame,
	ref <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>[] measurements
)
```

**VB**<br />
``` VB
Protected Overridable Function TryGetMinimumNeededMeasurements ( 
	frame As <a href="T_GSF_TimeSeries_IFrame">IFrame</a>,
	ByRef measurements As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>()
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetMinimumNeededMeasurements(
	<a href="T_GSF_TimeSeries_IFrame">IFrame</a>^ frame, 
	array<<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^% measurements
)
```

**F#**<br />
``` F#
abstract TryGetMinimumNeededMeasurements : 
        frame : <a href="T_GSF_TimeSeries_IFrame">IFrame</a> * 
        measurements : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>[] byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override TryGetMinimumNeededMeasurements : 
        frame : <a href="T_GSF_TimeSeries_IFrame">IFrame</a> * 
        measurements : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>[] byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function TryGetMinimumNeededMeasurements(frame, measurements);
```


#### Parameters
&nbsp;<dl><dt>frame</dt><dd>Type: <a href="T_GSF_TimeSeries_IFrame">GSF.TimeSeries.IFrame</a><br />Source frame for the measurements</dd><dt>measurements</dt><dd>Type: <a href="T_GSF_TimeSeries_IMeasurement">GSF.TimeSeries.IMeasurement</a>[]<br />Return array of measurements</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if minimum needed number of measurements were returned in measurement array

## Remarks

Remember this function will *only* return the minimum needed number of measurements, no more. If you want to use all available measurements in your adapter you should just use Frame.Measurements.Values directly.

Note that the measurements array parameter will be created if the reference is null, otherwise if caller creates array it must be sized to MinimumMeasurementsToUse


## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_ActionAdapterBase">ActionAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />