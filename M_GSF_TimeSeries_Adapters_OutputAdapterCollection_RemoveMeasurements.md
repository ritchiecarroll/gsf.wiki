# OutputAdapterCollection.RemoveMeasurements Method 
 

This function removes a range of measurements from the internal measurement queues. Note that the requested *total* will be removed from each <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a> implementation in this <a href="T_GSF_TimeSeries_Adapters_OutputAdapterCollection">OutputAdapterCollection</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void RemoveMeasurements(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> total
)
```

**VB**<br />
``` VB
Public Overridable Sub RemoveMeasurements ( 
	total As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
virtual void RemoveMeasurements(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> total
)
```

**F#**<br />
``` F#
abstract RemoveMeasurements : 
        total : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
override RemoveMeasurements : 
        total : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function RemoveMeasurements(total);
```


#### Parameters
&nbsp;<dl><dt>total</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Total measurements to remove from the each <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a> queue.</dd></dl>

#### Implements
<a href="M_GSF_TimeSeries_Adapters_IOutputAdapter_RemoveMeasurements">IOutputAdapter.RemoveMeasurements(Int32)</a><br />

## Remarks
This method is typically only used to curtail size of measurement queue if it's getting too large. If more points are requested than there are points available - all points in the queue will be removed.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_OutputAdapterCollection">OutputAdapterCollection Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />