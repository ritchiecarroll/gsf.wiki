# RoutingTablesAdaptersList Constructor 
 

Creates a <a href="T_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList">RoutingTablesAdaptersList</a>

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public RoutingTablesAdaptersList(
	<a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet</a><<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>> previousAdapterList,
	<a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet</a><<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>> currentAdapterList
)
```

**VB**<br />
``` VB
Public Sub New ( 
	previousAdapterList As <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet</a>(Of <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>),
	currentAdapterList As <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet</a>(Of <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>)
)
```

**C++**<br />
``` C++
public:
RoutingTablesAdaptersList(
	<a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet</a><<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>^>^ previousAdapterList, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet</a><<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>^>^ currentAdapterList
)
```

**F#**<br />
``` F#
new : 
        previousAdapterList : <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet</a><<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>> * 
        currentAdapterList : <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">HashSet</a><<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>> -> RoutingTablesAdaptersList
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Adapters.RoutingTablesAdaptersList = function(previousAdapterList, currentAdapterList);
```


#### Parameters
&nbsp;<dl><dt>previousAdapterList</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">System.Collections.Generic.HashSet</a>(<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>)<br />A complete list of all the adapters that existed before.</dd><dt>currentAdapterList</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb359438" target="_blank">System.Collections.Generic.HashSet</a>(<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>)<br />A complete list of all the adapters that exist now</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList">RoutingTablesAdaptersList Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />