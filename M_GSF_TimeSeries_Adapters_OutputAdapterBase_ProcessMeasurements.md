# OutputAdapterBase.ProcessMeasurements Method 
 

Serializes measurements to data output stream.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected abstract void ProcessMeasurements(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>[] measurements
)
```

**VB**<br />
``` VB
Protected MustOverride Sub ProcessMeasurements ( 
	measurements As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>()
)
```

**C++**<br />
``` C++
protected:
virtual void ProcessMeasurements(
	array<<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^>^ measurements
) abstract
```

**F#**<br />
``` F#
abstract ProcessMeasurements : 
        measurements : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>[] -> unit 

```

**JavaScript**<br />
``` JavaScript
function ProcessMeasurements(measurements);
```


#### Parameters
&nbsp;<dl><dt>measurements</dt><dd>Type: <a href="T_GSF_TimeSeries_IMeasurement">GSF.TimeSeries.IMeasurement</a>[]<br />\[Missing <param name="measurements"/> documentation for "M:GSF.TimeSeries.Adapters.OutputAdapterBase.ProcessMeasurements(GSF.TimeSeries.IMeasurement[])"\]</dd></dl>

## Remarks

Derived classes must implement this function to process queued measurements. For example, this function would "archive" measurements if output adapter is for a historian.

It is important that consumers "resume" connection cycle if processing fails (e.g., connection to archive is lost). Here is an example: 

## Examples

```
protected virtual void ProcessMeasurements(IMeasurement[] measurements)
{
    try
    {
        // Process measurements...
        foreach (IMeasurement measurement in measurement)
        {
            ArchiveMeasurement(measurement);
        }
    }
    catch (Exception)
    {                
        // So long as user hasn't requested to stop, restart connection cycle
        if (Enabled)
            Start();
    }
}
```



## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_OutputAdapterBase">OutputAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />