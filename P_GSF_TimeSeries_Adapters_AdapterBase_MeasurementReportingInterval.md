# AdapterBase.MeasurementReportingInterval Property 
 

Gets or sets the measurement reporting interval.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> MeasurementReportingInterval { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property MeasurementReportingInterval As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> MeasurementReportingInterval {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
abstract MeasurementReportingInterval : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
override MeasurementReportingInterval : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_MeasurementReportingInterval();
function set_MeasurementReportingInterval(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Remarks
This is used to determined how many measurements should be processed before reporting status.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />