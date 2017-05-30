# RoutingTables.TraverseDependencyChain Method (ISet(MeasurementKey), IInputAdapter[], IActionAdapter[], IOutputAdapter[])
 

Determines the set of adapters in the dependency chain that produces the set of signals in the *inputMeasurementKeysRestriction* and returns the set of input signals required by the adapters in the chain and the set of output signals produced by the adapters in the chain.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/dd412081" target="_blank">ISet</a><<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>> TraverseDependencyChain(
	<a href="http://msdn2.microsoft.com/en-us/library/dd412081" target="_blank">ISet</a><<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>> inputMeasurementKeysRestriction,
	<a href="T_GSF_TimeSeries_Adapters_IInputAdapter">IInputAdapter</a>[] inputAdapterCollection,
	<a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>[] actionAdapterCollection,
	<a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a>[] outputAdapterCollection
)
```

**VB**<br />
``` VB
Protected Overridable Function TraverseDependencyChain ( 
	inputMeasurementKeysRestriction As <a href="http://msdn2.microsoft.com/en-us/library/dd412081" target="_blank">ISet</a>(Of <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>),
	inputAdapterCollection As <a href="T_GSF_TimeSeries_Adapters_IInputAdapter">IInputAdapter</a>(),
	actionAdapterCollection As <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>(),
	outputAdapterCollection As <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a>()
) As <a href="http://msdn2.microsoft.com/en-us/library/dd412081" target="_blank">ISet</a>(Of <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>)
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/dd412081" target="_blank">ISet</a><<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>^>^ TraverseDependencyChain(
	<a href="http://msdn2.microsoft.com/en-us/library/dd412081" target="_blank">ISet</a><<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>^>^ inputMeasurementKeysRestriction, 
	array<<a href="T_GSF_TimeSeries_Adapters_IInputAdapter">IInputAdapter</a>^>^ inputAdapterCollection, 
	array<<a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>^>^ actionAdapterCollection, 
	array<<a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a>^>^ outputAdapterCollection
)
```

**F#**<br />
``` F#
abstract TraverseDependencyChain : 
        inputMeasurementKeysRestriction : <a href="http://msdn2.microsoft.com/en-us/library/dd412081" target="_blank">ISet</a><<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>> * 
        inputAdapterCollection : <a href="T_GSF_TimeSeries_Adapters_IInputAdapter">IInputAdapter</a>[] * 
        actionAdapterCollection : <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>[] * 
        outputAdapterCollection : <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/dd412081" target="_blank">ISet</a><<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>> 
override TraverseDependencyChain : 
        inputMeasurementKeysRestriction : <a href="http://msdn2.microsoft.com/en-us/library/dd412081" target="_blank">ISet</a><<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>> * 
        inputAdapterCollection : <a href="T_GSF_TimeSeries_Adapters_IInputAdapter">IInputAdapter</a>[] * 
        actionAdapterCollection : <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>[] * 
        outputAdapterCollection : <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/dd412081" target="_blank">ISet</a><<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>> 
```

**JavaScript**<br />
``` JavaScript
function TraverseDependencyChain(inputMeasurementKeysRestriction, inputAdapterCollection, actionAdapterCollection, outputAdapterCollection);
```


#### Parameters
&nbsp;<dl><dt>inputMeasurementKeysRestriction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd412081" target="_blank">System.Collections.Generic.ISet</a>(<a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a>)<br />The set of signals that must be produced by the dependency chain.</dd><dt>inputAdapterCollection</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_IInputAdapter">GSF.TimeSeries.Adapters.IInputAdapter</a>[]<br />Collection of input adapters at start of routing table calculation.</dd><dt>actionAdapterCollection</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">GSF.TimeSeries.Adapters.IActionAdapter</a>[]<br />Collection of action adapters at start of routing table calculation.</dd><dt>outputAdapterCollection</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">GSF.TimeSeries.Adapters.IOutputAdapter</a>[]<br />Collection of output adapters at start of routing table calculation.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd412081" target="_blank">ISet</a>(<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>)<br />\[Missing <returns> documentation for "M:GSF.TimeSeries.Adapters.RoutingTables.TraverseDependencyChain(System.Collections.Generic.ISet{GSF.TimeSeries.MeasurementKey},GSF.TimeSeries.Adapters.IInputAdapter[],GSF.TimeSeries.Adapters.IActionAdapter[],GSF.TimeSeries.Adapters.IOutputAdapter[])"\]

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_RoutingTables">RoutingTables Class</a><br /><a href="Overload_GSF_TimeSeries_Adapters_RoutingTables_TraverseDependencyChain">TraverseDependencyChain Overload</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />