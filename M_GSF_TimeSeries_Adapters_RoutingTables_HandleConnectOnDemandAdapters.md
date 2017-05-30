# RoutingTables.HandleConnectOnDemandAdapters Method 
 

Starts or stops connect on demand adapters based on current state of demanded input or output signals.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void HandleConnectOnDemandAdapters(
	<a href="http://msdn2.microsoft.com/en-us/library/dd412081" target="_blank">ISet</a><<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>> inputMeasurementKeysRestriction,
	<a href="T_GSF_TimeSeries_Adapters_IInputAdapter">IInputAdapter</a>[] inputAdapterCollection,
	<a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>[] actionAdapterCollection,
	<a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a>[] outputAdapterCollection
)
```

**VB**<br />
``` VB
Protected Overridable Sub HandleConnectOnDemandAdapters ( 
	inputMeasurementKeysRestriction As <a href="http://msdn2.microsoft.com/en-us/library/dd412081" target="_blank">ISet</a>(Of <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>),
	inputAdapterCollection As <a href="T_GSF_TimeSeries_Adapters_IInputAdapter">IInputAdapter</a>(),
	actionAdapterCollection As <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>(),
	outputAdapterCollection As <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a>()
)
```

**C++**<br />
``` C++
protected:
virtual void HandleConnectOnDemandAdapters(
	<a href="http://msdn2.microsoft.com/en-us/library/dd412081" target="_blank">ISet</a><<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ inputMeasurementKeysRestriction, 
	array<<a href="T_GSF_TimeSeries_Adapters_IInputAdapter">IInputAdapter</a>^>^ inputAdapterCollection, 
	array<<a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>^>^ actionAdapterCollection, 
	array<<a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a>^>^ outputAdapterCollection
)
```

**F#**<br />
``` F#
abstract HandleConnectOnDemandAdapters : 
        inputMeasurementKeysRestriction : <a href="http://msdn2.microsoft.com/en-us/library/dd412081" target="_blank">ISet</a><<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>> * 
        inputAdapterCollection : <a href="T_GSF_TimeSeries_Adapters_IInputAdapter">IInputAdapter</a>[] * 
        actionAdapterCollection : <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>[] * 
        outputAdapterCollection : <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a>[] -> unit 
override HandleConnectOnDemandAdapters : 
        inputMeasurementKeysRestriction : <a href="http://msdn2.microsoft.com/en-us/library/dd412081" target="_blank">ISet</a><<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>> * 
        inputAdapterCollection : <a href="T_GSF_TimeSeries_Adapters_IInputAdapter">IInputAdapter</a>[] * 
        actionAdapterCollection : <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>[] * 
        outputAdapterCollection : <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a>[] -> unit 
```

**JavaScript**<br />
``` JavaScript
function HandleConnectOnDemandAdapters(inputMeasurementKeysRestriction, inputAdapterCollection, actionAdapterCollection, outputAdapterCollection);
```


#### Parameters
&nbsp;<dl><dt>inputMeasurementKeysRestriction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd412081" target="_blank">System.Collections.Generic.ISet</a>(<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>)<br />The set of signals to be produced by the chain of adapters to be handled.</dd><dt>inputAdapterCollection</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_IInputAdapter">GSF.TimeSeries.Adapters.IInputAdapter</a>[]<br />Collection of input adapters at start of routing table calculation.</dd><dt>actionAdapterCollection</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">GSF.TimeSeries.Adapters.IActionAdapter</a>[]<br />Collection of action adapters at start of routing table calculation.</dd><dt>outputAdapterCollection</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">GSF.TimeSeries.Adapters.IOutputAdapter</a>[]<br />Collection of output adapters at start of routing table calculation.</dd></dl>

## Remarks
Set the *inputMeasurementKeysRestriction* to null to use full adapter routing demands.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_RoutingTables">RoutingTables Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />