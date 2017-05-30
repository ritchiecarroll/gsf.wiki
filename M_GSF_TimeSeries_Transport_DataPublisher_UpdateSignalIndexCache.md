# DataPublisher.UpdateSignalIndexCache Method 
 

Updates signal index cache based on input measurement keys.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void UpdateSignalIndexCache(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID,
	<a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache</a> signalIndexCache,
	<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] inputMeasurementKeys
)
```

**VB**<br />
``` VB
Public Sub UpdateSignalIndexCache ( 
	clientID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>,
	signalIndexCache As <a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache</a>,
	inputMeasurementKeys As <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>()
)
```

**C++**<br />
``` C++
public:
void UpdateSignalIndexCache(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID, 
	<a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache</a>^ signalIndexCache, 
	array<<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ inputMeasurementKeys
)
```

**F#**<br />
``` F#
member UpdateSignalIndexCache : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        signalIndexCache : <a href="T_GSF_TimeSeries_Transport_SignalIndexCache">SignalIndexCache</a> * 
        inputMeasurementKeys : <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>[] -> unit 

```

**JavaScript**<br />
``` JavaScript
function UpdateSignalIndexCache(clientID, signalIndexCache, inputMeasurementKeys);
```


#### Parameters
&nbsp;<dl><dt>clientID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Client ID of connection over which to update signal index cache.</dd><dt>signalIndexCache</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_SignalIndexCache">GSF.TimeSeries.Transport.SignalIndexCache</a><br />New signal index cache.</dd><dt>inputMeasurementKeys</dt><dd>Type: <a href="T_GSF_TimeSeries_MeasurementKey">GSF.TimeSeries.MeasurementKey</a>[]<br />Subscribed measurement keys.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />