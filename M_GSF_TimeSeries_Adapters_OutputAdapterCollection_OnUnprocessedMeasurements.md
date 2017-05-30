# OutputAdapterCollection.OnUnprocessedMeasurements Method 
 

Raises the <a href="E_GSF_TimeSeries_Adapters_OutputAdapterCollection_UnprocessedMeasurements">UnprocessedMeasurements</a> event.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnUnprocessedMeasurements(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> unprocessedMeasurements
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnUnprocessedMeasurements ( 
	unprocessedMeasurements As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnUnprocessedMeasurements(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> unprocessedMeasurements
)
```

**F#**<br />
``` F#
abstract OnUnprocessedMeasurements : 
        unprocessedMeasurements : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
override OnUnprocessedMeasurements : 
        unprocessedMeasurements : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnUnprocessedMeasurements(unprocessedMeasurements);
```


#### Parameters
&nbsp;<dl><dt>unprocessedMeasurements</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Total measurements in the queue that have not been processed.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_OutputAdapterCollection">OutputAdapterCollection Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />