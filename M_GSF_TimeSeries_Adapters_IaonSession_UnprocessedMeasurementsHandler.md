# IaonSession.UnprocessedMeasurementsHandler Method 
 

Event handler for monitoring unprocessed measurements.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void UnprocessedMeasurementsHandler(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> sender,
	<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> e
)
```

**VB**<br />
``` VB
Public Overridable Sub UnprocessedMeasurementsHandler ( 
	sender As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	e As <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>)
)
```

**C++**<br />
``` C++
public:
virtual void UnprocessedMeasurementsHandler(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ sender, 
	<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^ e
)
```

**F#**<br />
``` F#
abstract UnprocessedMeasurementsHandler : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        e : <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> -> unit 
override UnprocessedMeasurementsHandler : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        e : <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function UnprocessedMeasurementsHandler(sender, e);
```


#### Parameters
&nbsp;<dl><dt>sender</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Event source reference to adapter, typically an output adapter, that is reporting the number of unprocessed measurements.</dd><dt>e</dt><dd>Type: <a href="T_GSF_EventArgs_1">GSF.EventArgs</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />Event arguments containing number of queued (i.e., unprocessed) measurements in the source adapter.</dd></dl>

## Remarks
Time-series framework uses this handler to monitor the number of unprocessed measurements in output adapters.<br /> This method is typically called once every five seconds.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />