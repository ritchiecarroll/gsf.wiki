# IOutputAdapter.RemoveMeasurements Method 
 

Implementations of this function should remove a range of measurements from the internal measurement queue.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
void RemoveMeasurements(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> total
)
```

**VB**<br />
``` VB
Sub RemoveMeasurements ( 
	total As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
void RemoveMeasurements(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> total
)
```

**F#**<br />
``` F#
abstract RemoveMeasurements : 
        total : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function RemoveMeasurements(total);
```


#### Parameters
&nbsp;<dl><dt>total</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="total"/> documentation for "M:GSF.TimeSeries.Adapters.IOutputAdapter.RemoveMeasurements(System.Int32)"\]</dd></dl>

## Remarks
This method is typically only used to curtail size of measurement queue if it's getting too large. If more points are requested than there are points available - all points in the queue should be removed.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter Interface</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />