# IaonSession.OnUnprocessedMeasurements Method 
 

Raises the <a href="E_GSF_TimeSeries_Adapters_IaonSession_UnprocessedMeasurements">UnprocessedMeasurements</a> event.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnUnprocessedMeasurements(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> sender,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> unprocessedMeasurements
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnUnprocessedMeasurements ( 
	sender As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	unprocessedMeasurements As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnUnprocessedMeasurements(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ sender, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> unprocessedMeasurements
)
```

**F#**<br />
``` F#
abstract OnUnprocessedMeasurements : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        unprocessedMeasurements : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
override OnUnprocessedMeasurements : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        unprocessedMeasurements : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnUnprocessedMeasurements(sender, unprocessedMeasurements);
```


#### Parameters
&nbsp;<dl><dt>sender</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Object source raising the event.</dd><dt>unprocessedMeasurements</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Total measurements in the queue that have not been processed.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />