# AllAdaptersCollection.TryGetAnyAdapterByName Method 
 

Attempts to get any adapter in all collections with the specified *name*.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetAnyAdapterByName(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> name,
	out <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> adapter,
	out <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a> adapterCollection
)
```

**VB**<br />
``` VB
Public Function TryGetAnyAdapterByName ( 
	name As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef adapter As <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef adapterCollection As <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetAnyAdapterByName(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>^% adapter, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a>^% adapterCollection
)
```

**F#**<br />
``` F#
member TryGetAnyAdapterByName : 
        name : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        adapter : <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> byref * 
        adapterCollection : <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function TryGetAnyAdapterByName(name, adapter, adapterCollection);
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of adapter to get.</dd><dt>adapter</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_IAdapter">GSF.TimeSeries.Adapters.IAdapter</a><br />Adapter reference if found; otherwise null.</dd><dt>adapterCollection</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">GSF.TimeSeries.Adapters.IAdapterCollection</a><br />Adapter collection reference if *adapter* is found; otherwise null.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if adapter with the specified *name* was found; otherwise `false`.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AllAdaptersCollection">AllAdaptersCollection Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />